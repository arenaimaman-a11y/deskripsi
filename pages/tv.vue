<script setup>
import { useRoute, useRouter } from 'vue-router'
import { ref, computed, watch, onMounted } from 'vue'
/* =====================
   ROUTE & CONFIG
===================== */
const route = useRoute()
const router = useRouter()
const config = useRuntimeConfig()
const tvId = route.query.id || '60989' // Default fallback ID

/* =====================
   STATE
===================== */
const tv = ref(null)
const seasonList = ref([])
const seasonData = ref(null)
const landscapeImages = ref([])
const trailerUrl = ref('')

// Mode gambar: 'with-text' | 'no-text' | 'light-edit'
const imageMode = ref('with-text')
const imageModes = [
  { id: 'with-text', label: 'Dengan Tulisan' },
  { id: 'no-text', label: 'Tanpa Tulisan' },
  { id: 'light-edit', label: 'Sedikit Edit' }
]

// Cache gambar yang sudah ter-load agar tidak re-fetch saat ganti mode / download
const imageCache = new Map()

const selectedSeason = ref(null)
const selectedEpisode = ref(null)

// Mode & input manual Season / Episode
const isManualMode = ref(false)
const manualSeason = ref(1)
const manualEpisode = ref(1)
const skipNextSeasonReset = ref(false)

const youtubeTitle = ref('')
const youtubeDescription = ref('')
const isGeneratingGemini = ref(false)

/* =====================
   FETCH TV DETAIL
===================== */
if (tvId) {
  const { data } = await useFetch(
    `https://api.themoviedb.org/3/tv/${tvId}`,
    {
      query: {
        api_key: config.public.tmdbApiKey,
        language: 'en-US'
      }
    }
  )

  tv.value = data.value
  seasonList.value = data.value?.seasons || []
}

/* =====================
   FETCH IMAGES, VIDEOS (TRAILER) & FORMAT
===================== */
function formatFullDate(date) {
  if (!date) return ''
  return new Date(date).toLocaleDateString('en-US', {
    month: 'short',
    day: '2-digit',
    year: 'numeric'
  })
}

if (tvId) {
  const images = await $fetch(
    `https://api.themoviedb.org/3/tv/${tvId}/images`,
    {
      query: { api_key: config.public.tmdbApiKey }
    }
  )

  landscapeImages.value = (images.backdrops || []).map(img => {
    const original = 'https://image.tmdb.org/t/p/original' + img.file_path
    return (
      'https://wsrv.nl/?url=' +
      encodeURIComponent(original) +
      '&format=jpg&n=-1&q=90'
    )
  })

  // Fetch Trailer Link
  const videos = await $fetch(
    `https://api.themoviedb.org/3/tv/${tvId}/videos`,
    {
      query: { api_key: config.public.tmdbApiKey, language: 'en-US' }
    }
  )

  const trailer = (videos.results || []).find(
    v => v.site === 'YouTube' && (v.type === 'Trailer' || v.type === 'Teaser')
  )

  if (trailer) {
    trailerUrl.value = `https://www.youtube.com/watch?v=${trailer.key}`
  }
}

/* =====================
   RESTORE STATE & AUTO-SELECT BY DATE
===================== */
onMounted(() => {
  if (route.query.season) {
    selectedSeason.value = Number(route.query.season)
  } else if (seasonList.value.length > 0) {
    const today = new Date()

    const releasedSeasons = seasonList.value.filter(s => {
      if (s.season_number === 0) return false
      if (!s.air_date) return false
      return new Date(s.air_date) <= today
    })

    if (releasedSeasons.length > 0) {
      const latestSeason = releasedSeasons.reduce((max, s) =>
        s.season_number > max.season_number ? s : max, releasedSeasons[0]
      )
      selectedSeason.value = latestSeason.season_number
    } else {
      selectedSeason.value = seasonList.value.at(-1)?.season_number || 1
    }
  }

  if (route.query.episode) {
    selectedEpisode.value = Number(route.query.episode)
  }
})

/* =====================
   LOAD SEASON DATA
===================== */
watch(selectedSeason, async (s) => {
  if (s === null || s === undefined || s === '') return

  if (!skipNextSeasonReset.value && !route.query.episode && !isManualMode.value) {
    selectedEpisode.value = null
  }
  skipNextSeasonReset.value = false

  try {
    const data = await $fetch(
      `https://api.themoviedb.org/3/tv/${tvId}/season/${s}`,
      {
        query: {
          api_key: config.public.tmdbApiKey,
          language: 'en-US'
        }
      }
    )

    seasonData.value = data

    if (!selectedEpisode.value && !isManualMode.value) {
      const today = new Date()

      const releasedEpisodes = (data.episodes || []).filter(e => {
        if (!e.air_date) return false
        return new Date(e.air_date) <= today
      })

      if (releasedEpisodes.length > 0) {
        selectedEpisode.value = releasedEpisodes.at(-1).episode_number
      } else {
        selectedEpisode.value = data.episodes?.at(0)?.episode_number || 1
      }
    }
  } catch {
    // Jika season belum ada di TMDB saat input manual, tetap biarkan state jalan
    seasonData.value = null
  }
})

// Sinkronkan nilai input manual saat dropdown berubah (jika tidak sedang mengetik manual)
watch([selectedSeason, selectedEpisode], ([s, e]) => {
  if (s) manualSeason.value = Number(s)
  if (e) manualEpisode.value = Number(e)
})

// Terapkan edit manual Season & Episode secara langsung
function applyManualEpisode() {
  const s = Math.max(0, Number(manualSeason.value) || 1)
  const e = Math.max(1, Number(manualEpisode.value) || 1)

  manualSeason.value = s
  manualEpisode.value = e
  isManualMode.value = true

  const seasonChanged = Number(selectedSeason.value) !== s
  if (seasonChanged) {
    skipNextSeasonReset.value = true
    selectedSeason.value = s
  }
  selectedEpisode.value = e

  generateWithGemini()
}

function resetToAutoTMDB() {
  isManualMode.value = false
  selectedEpisode.value = null
  if (selectedSeason.value) {
    const currentS = selectedSeason.value
    selectedSeason.value = null
    setTimeout(() => {
      selectedSeason.value = currentS
    }, 0)
  }
}

/* =====================
   EPISODE DATA & LINKS
===================== */
const episodeData = computed(() => {
  if (!seasonData.value?.episodes) return null
  return seasonData.value.episodes.find(
    e => Number(e.episode_number) === Number(selectedEpisode.value)
  )
})

const slug = computed(() =>
  tv.value
    ? tv.value.name
        .toLowerCase()
        .replace(/[^a-z0-9]+/g, '-')
        .replace(/^-|-$/g, '')
    : ''
)

/* =====================
   URL AWAL (TANPA SHORTLINK)
===================== */
const targetUrl = computed(() => {
  if (!tv.value || !selectedSeason.value || !selectedEpisode.value) return ''

  const id = tvId || tv.value.id || ''
  const formattedSlug = tv.value.name
    .toLowerCase()
    .replace(/[^a-z0-9\s-]/g, '')
    .trim()
    .replace(/\s+/g, '-')

  return `https://usflix.online/tv/${id}/${formattedSlug}-${selectedSeason.value}-${selectedEpisode.value}`
})

/* =====================
   HELPER NAMA FILE THUMBNAIL
===================== */
function getThumbnailFilename(index) {
  const baseName = (tv.value?.name || 'show').toLowerCase().replace(/[^a-z0-9]/g, '')
  const s = selectedSeason.value || 1
  const e = selectedEpisode.value || 1
  return `${baseName}_s${s}e${e}_${index + 1}.jpg`
}

/* =====================
   GENERATE GEMINI AI (ENGLISH & RANDOM)
===================== */
async function generateWithGemini() {
  if (!tv.value || !selectedSeason.value || !selectedEpisode.value) return
  isGeneratingGemini.value = true

  const name = tv.value.name
  const s = selectedSeason.value
  const e = selectedEpisode.value
  const cleanName = name.replace(/[^a-zA-Z0-9]/g, '').toLowerCase()

  try {
    const response = await $fetch('/api/gemini-generate', {
      method: 'POST',
      body: {
        showName: name,
        season: s,
        episode: e,
        overview: episodeData.value?.overview || tv.value.overview || ''
      }
    })

    if (response?.success && response?.data) {
      youtubeTitle.value = response.data.title
      youtubeDescription.value = response.data.description
      return
    }
  } catch (err) {
    console.error('Gemini Generation Error:', err)
  } finally {
    isGeneratingGemini.value = false
  }

  // Fallback otomatis mengikuti Season & Episode aktif
  youtubeTitle.value = `${name} Season ${s} Episode ${e} [F.u.l.l E.p.i.s.o.d.e]`
  youtubeDescription.value = `Watch ${name} - Season ${s} Episode ${e} Full Episode\n\n${name} S${s}E${e} HD\n${name} S${s} E${e} Full HD\n${name} S${s}XE${e} Full Episode\n${name} S${s} X E${e} Full Episode HD\n${name} Season ${s} Episode ${e} HD\n${name} Season ${s} Episode ${e} Full HD\n${name} Season ${s} Episode ${e} Full Episode\n\nThis video contains commentary, reactions, analysis, and discussion about ${name} Season ${s} Episode ${e}.\n\nI hope you enjoy watching the series ${name} Season ${s} Episode ${e} on My Channel.\nSubscribe to my channel and get notifications for the latest Episodes.\nThanks for visiting & watching.\n\n#${cleanName}\n#${cleanName}season${s}\n#${cleanName}episode${e}\n#${cleanName}s${s}e${e}\n#tvseries #episodereview #seriesrecap #showbreakdown`
}

// Auto-trigger saat Season atau Episode berubah
watch([selectedSeason, selectedEpisode], ([s, e]) => {
  if (s && e) {
    generateWithGemini()
  }
})

/* =====================
   CSV EXPORT GENERATOR
===================== */
// Opsional: naikkan nilainya (misal randomSeed.value++) jika ingin mengacak ulang judul & deskripsi
const randomSeed = ref(0)

const customCSV = computed(() => {
  // Memicu evaluasi ulang saat randomSeed berubah
  void randomSeed.value

  if (!tv.value || !selectedSeason.value || !selectedEpisode.value) return ''

  const name = (tv.value.name || '').trim()
  const s = selectedSeason.value
  const e = selectedEpisode.value

  // Slug huruf & angka saja untuk hashtag dinamis dari judul TMDB
  const slug = name.toLowerCase().replace(/[^a-z0-9]/g, '')

  // 1. Cast penuh dari TMDB jika tersedia
  const castFullTags = Array.isArray(tv.value.credits?.cast)
    ? tv.value.credits.cast
        .slice(0, 3)
        .map((c) => (c?.name || '').toLowerCase().replace(/[^a-z0-9]/g, ''))
        .filter(Boolean)
        .map((actor) => `#${actor}`)
    : []

  // 2. Pecahan kata nama cast (fallback ke mcdermott & monk jika kosong)
  const rawCastParts = Array.isArray(tv.value.credits?.cast)
    ? tv.value.credits.cast
        .slice(0, 2)
        .flatMap((c) =>
          (c?.name || '')
            .toLowerCase()
            .split(/\s+/)
            .map((part) => part.replace(/[^a-z0-9]/g, ''))
        )
        .filter(Boolean)
    : []

  const fallbackCastParts = ['mcdermott', 'monk']
  const castPartTags = (rawCastParts.length ? rawCastParts : fallbackCastParts).map(
    (part) => `#${part}`
  )

  // 3. Network dari TMDB jika tersedia, fallback ke #9now jika kosong
  const networkTags =
    Array.isArray(tv.value.networks) && tv.value.networks.length
      ? tv.value.networks
          .slice(0, 2)
          .map((n) => (n?.name || '').toLowerCase().replace(/[^a-z0-9]/g, ''))
          .filter(Boolean)
          .map((net) => `#${net}`)
      : ['#9now']

  // Variasi judul random (tetap mempertahankan gaya `; Season ... Episode ...`)
  const titleTemplates = [
    `${name} ; Season ${s} Episode ${e} HD`,
    `${name} ; Season ${s} Episode ${e} Full HD`,
    `${name} ; Season ${s} Episode ${e} Full Episode`,
    `${name} ; Season ${s} Episode ${e} - Full Episode`,
    `${name} ; Season ${s} Episode ${e} - Full HD`
  ]

  const randomTitle =
    titleTemplates[Math.floor(Math.random() * titleTemplates.length)]

  const dynamicTags = [
    ...castFullTags,
    '#datingshow',
    slug ? `#${slug}${s}x${e}` : '',
    slug ? `#${slug}season${s}` : '',
    ...castPartTags,
    ...networkTags
  ].filter(Boolean)

  const uniqueTags = [...new Set(dynamicTags)].join(' ')

  // Variasi deskripsi random saat reload / evaluasi ulang
  const descriptionTemplates = [
    [
      `${name} ; Season ${s} Episode ${e} - Full Episode`,
      `${name} S${s} E${e}`,
      `${name} S${s}xE${e}`,
      `${name} ${s}x${e}`,
      '',
      `Enjoy the latest episode review, highlights, and breakdown of ${name} S${s}E${e}. Don't forget to like, comment, and subscribe for more updates!`,
      '',
      uniqueTags
    ].join('\n'),
    [
      `${name} S${s} E${e}`,
      `${name} S${s}xE${e}`,
      `${name} ${s}x${e}`,
      `${name} ; Season ${s} Episode ${e} - Full Episode`,
      '',
      `Watch the full recap, key moments, and episode breakdown for ${name} S${s}E${e}. Hit like, drop a comment, and subscribe so you don't miss the next episode!`,
      '',
      uniqueTags
    ].join('\n'),
    [
      `${name} ; Season ${s} Episode ${e} - Full Episode`,
      `${name} ${s}x${e}`,
      `${name} S${s}xE${e}`,
      `${name} S${s} E${e}`,
      '',
      `Catch up on all the drama, highlights, and commentary from ${name} S${s}E${e}. Like, comment, and subscribe for more episodes and updates!`,
      '',
      uniqueTags
    ].join('\n'),
    [
      `${name} S${s}xE${e}`,
      `${name} S${s} E${e}`,
      `${name} ; Season ${s} Episode ${e} - Full Episode`,
      `${name} ${s}x${e}`,
      '',
      `Here is our full review, top highlights, and breakdown of ${name} S${s}E${e}. Don't forget to like, comment, and subscribe for more!`,
      '',
      uniqueTags
    ].join('\n')
  ]

  const fullDescription =
    descriptionTemplates[Math.floor(Math.random() * descriptionTemplates.length)]

  const thumbs = Array.from({ length: 5 }, (_, i) =>
    `C:\\Users\\Administrator\\Desktop\\thumb\\${getThumbnailFilename(i)}`
  )

  const commentText = `Watch ${name} S${s} E${e} Full Ep: ${targetUrl.value}`

  return [
    `"${randomTitle.replace(/"/g, '""')}"`,
    `"${fullDescription.replace(/"/g, '""')}"`,
    ...thumbs,
    `"${commentText.replace(/"/g, '""')}"`
  ].join(',')
})

/* =====================
   HELPER LOAD & RENDER CANVAS (3 MODE, CEPAT & CACHE)
===================== */
function loadImageCached(src) {
  if (imageCache.has(src)) {
    return Promise.resolve(imageCache.get(src))
  }

  return new Promise((resolve, reject) => {
    const img = new Image()
    img.crossOrigin = 'anonymous'
    img.onload = () => {
      imageCache.set(src, img)
      resolve(img)
    }
    img.onerror = reject
    img.src = src
  })
}

function renderImageToCanvas(img, index, mode) {
  const canvas = document.createElement('canvas')
  canvas.width = 1280
  canvas.height = 720

  const ctx = canvas.getContext('2d')
  if (!ctx) return null

  const w = canvas.width
  const h = canvas.height

  if (mode === 'with-text') {
    ctx.filter = 'contrast(1.08) saturate(1.12)'
    ctx.drawImage(img, 0, 0, w, h)
  } else if (mode === 'no-text') {
    ctx.filter = 'contrast(1.05) saturate(1.08)'
    ctx.drawImage(img, 0, 0, w, h)
  } else if (mode === 'light-edit') {
    const zoom = 1.06
    const cropW = w / zoom
    const cropH = h / zoom
    const offsetX = ((index % 3) - 1) * 28
    const offsetY = (index % 2 === 0 ? -1 : 1) * 14
    const sx = Math.max(0, Math.min(img.width - cropW, (img.width - cropW) / 2 + offsetX))
    const sy = Math.max(0, Math.min(img.height - cropH, (img.height - cropH) / 2 + offsetY))

    ctx.filter = 'brightness(1.03) contrast(1.1) saturate(1.15)'
    ctx.save()
    if (index % 2 === 1) {
      ctx.translate(w, 0)
      ctx.scale(-1, 1)
    }
    ctx.drawImage(img, sx, sy, cropW, cropH, 0, 0, w, h)
    ctx.restore()
  }

  ctx.filter = 'none'

  if (mode === 'with-text') {
    const gradient = ctx.createLinearGradient(0, 420, 0, 720)
    gradient.addColorStop(0, 'rgba(0, 0, 0, 0)')
    gradient.addColorStop(1, 'rgba(0, 0, 0, 0.75)')
    ctx.fillStyle = gradient
    ctx.fillRect(0, 420, w, 300)

    const showNameUpper = (tv.value?.name || 'SHOW').toUpperCase()
    const seasonEpText = `S${selectedSeason.value}E${selectedEpisode.value}`

    ctx.textAlign = 'center'
    ctx.shadowColor = 'rgba(0, 0, 0, 0.9)'
    ctx.shadowBlur = 12
    ctx.shadowOffsetX = 3
    ctx.shadowOffsetY = 4

    ctx.font = '800 72px "Inter", "Segoe UI", sans-serif'
    ctx.fillStyle = '#FFFFFF'
    ctx.fillText(showNameUpper, 640, 580)

    ctx.font = '900 56px "Inter", "Segoe UI", sans-serif'
    ctx.fillStyle = '#FFD700'
    ctx.fillText(seasonEpText, 640, 645)

    ctx.shadowColor = 'transparent'
  } else if (mode === 'light-edit') {
    const vignette = ctx.createRadialGradient(w / 2, h / 2, w * 0.3, w / 2, h / 2, w * 0.72)
    vignette.addColorStop(0, 'rgba(0, 0, 0, 0)')
    vignette.addColorStop(1, 'rgba(0, 0, 0, 0.28)')
    ctx.fillStyle = vignette
    ctx.fillRect(0, 0, w, h)
  }

  ctx.lineWidth = 2
  ctx.strokeStyle = 'rgba(255, 255, 255, 0.15)'
  ctx.strokeRect(4, 4, w - 8, h - 8)

  return canvas
}

/* =====================
   DOWNLOAD IMAGE WITH CANVAS & WATERMARK
===================== */
async function downloadImage(index) {
  const src = landscapeImages.value[index]
  if (!src) return

  try {
    const img = await loadImageCached(src)
    const canvas = renderImageToCanvas(img, index, imageMode.value)
    if (!canvas) return

    canvas.toBlob(blob => {
      if (!blob) return
      const url = URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = getThumbnailFilename(index)
      a.click()
      URL.revokeObjectURL(url)
    }, 'image/jpeg', 0.92)
  } catch (err) {
    console.error('Download image failed:', err)
  }
}

function downloadAllImages() {
  for (let i = 0; i < 5; i++) {
    setTimeout(() => downloadImage(i), i * 300)
  }
}

function copy(text) {
  if (!text) return
  navigator.clipboard.writeText(text)
}
</script>

<template>
  <div v-if="tv" class="page">
    <div class="container">

      <!-- HEADER + EPISODE SELECTOR -->
      <header class="header">
        <div>
          <span class="badge">Studio Mode + Gemini AI (English)</span>
          <h1 class="title">{{ tv.name }}</h1>
        </div>

        <div class="selector-group">
          <div class="select-wrapper">
            <select v-model="selectedSeason">
              <option v-for="s in seasonList" :key="s.id" :value="s.season_number">
                Season {{ s.season_number }}
              </option>
            </select>
          </div>

          <div class="select-wrapper">
            <select v-model="selectedEpisode">
              <option
                v-for="e in seasonData?.episodes"
                :key="e.id"
                :value="e.episode_number"
              >
                Eps {{ e.episode_number }} {{ e.air_date ? `(${formatFullDate(e.air_date).split(',')[0]})` : '' }}
              </option>
            </select>
          </div>
        </div>
      </header>

      <!-- MANUAL EPISODE BAR -->
      <section class="manual-bar">
        <span class="manual-tag" :class="{ 'is-active': isManualMode }">
          {{ isManualMode ? 'MANUAL OVERRIDE AKTIF' : 'MODE OTOMATIS (TMDB)' }}
        </span>

        <form class="manual-controls" @submit.prevent="applyManualEpisode">
          <div class="manual-field">
            <label for="manual-season">Season</label>
            <input
              id="manual-season"
              v-model.number="manualSeason"
              type="number"
              min="0"
              step="1"
              class="manual-num-input"
              @change="applyManualEpisode"
            />
          </div>

          <div class="manual-field">
            <label for="manual-episode">Episode</label>
            <input
              id="manual-episode"
              v-model.number="manualEpisode"
              type="number"
              min="1"
              step="1"
              class="manual-num-input"
              @change="applyManualEpisode"
            />
          </div>

          <button type="submit" class="btn btn-primary btn-sm">
            Terapkan & Generate
          </button>

          <button
            v-if="isManualMode"
            type="button"
            class="btn btn-secondary btn-sm"
            @click="resetToAutoTMDB"
          >
            Reset Auto
          </button>
        </form>
      </section>

      <!-- THUMBNAILS -->
      <section class="section">
        <div class="section-header">
          <div class="section-title-group">
            <h2 class="section-title">Generated Thumbnails</h2>
            <div class="mode-switch" role="group" aria-label="Mode Gambar">
              <button
                v-for="m in imageModes"
                :key="m.id"
                type="button"
                class="mode-btn"
                :class="{ active: imageMode === m.id }"
                @click="imageMode = m.id"
              >
                {{ m.label }}
              </button>
            </div>
          </div>

          <button class="btn btn-primary" @click="downloadAllImages">
            Download 5 Images
          </button>
        </div>

        <div class="thumb-grid">
          <div
            v-for="(img, i) in landscapeImages.slice(0,5)"
            :key="i"
            class="thumb-card"
            :class="[`mode-${imageMode}`, { 'flip-x': imageMode === 'light-edit' && i % 2 === 1 }]"
          >
            <img
              :src="img || 'https://via.placeholder.com/1280x720?text=No+Thumbnail'"
              class="poster"
              alt="Thumbnail Preview"
              loading="eager"
              decoding="async"
            />
            <span class="thumb-index">#{{ i + 1 }}</span>
            <button
              type="button"
              class="btn-thumb-download"
              @click="downloadImage(i)"
              :title="getThumbnailFilename(i)"
            >
              Download #{{ i + 1 }}
            </button>
            <div v-if="imageMode === 'with-text'" class="watermark-preview">
              <div class="wm-title">{{ tv.name }}</div>
              <div class="wm-ep">S{{ selectedSeason }}E{{ selectedEpisode }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- YOUTUBE METADATA & CSV -->
      <section class="section">
        <div class="section-header">
          <h2 class="section-title">YouTube Metadata & CSV</h2>
          <button class="btn btn-secondary" @click="generateWithGemini" :disabled="isGeneratingGemini">
            {{ isGeneratingGemini ? 'Generating AI...' : 'Re-generate Random AI' }}
          </button>
        </div>

        <div class="grid-inputs">
          <div class="input-card">
            <div class="input-header">
              <label>Video Title (Bypass Safe)</label>
              <button class="btn-copy" @click="copy(youtubeTitle)">Copy</button>
            </div>
            <input type="text" :value="youtubeTitle" readonly class="styled-input" />
          </div>

          <div class="input-card">
            <div class="input-header">
              <label>Target Direct Link</label>
              <button class="btn-copy" @click="copy(targetUrl)">Copy Link</button>
            </div>
            <input type="text" :value="targetUrl" readonly class="styled-input link-style" />
          </div>

          <div class="input-card">
            <div class="input-header">
              <label>Trailer Link</label>
              <button class="btn-copy" @click="copy(trailerUrl)">Copy Link</button>
            </div>
            <input type="text" :value="trailerUrl" readonly class="styled-input link-style" placeholder="No trailer available" />
          </div>
        </div>

        <div class="input-card huge-box">
          <div class="input-header">
            <label>Video Description (English - No Links)</label>
            <button class="btn-copy" @click="copy(youtubeDescription)">Copy Description</button>
          </div>
          <textarea :value="youtubeDescription" readonly class="styled-textarea"></textarea>
        </div>

        <div class="input-card csv-box">
          <div class="input-header">
            <label>CSV Bulk Row Data</label>
            <button class="btn-copy" @click="copy(customCSV)">Copy CSV String</button>
          </div>
          <textarea :value="customCSV" readonly class="styled-textarea code-font"></textarea>
        </div>
      </section>

    </div>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;900&family=JetBrains+Mono:wght@400;500&display=swap');

.page {
  font-family: 'Inter', sans-serif;
  background-color: #0b0f19;
  color: #f3f4f6;
  min-height: 100vh;
  padding: 18px 12px;
  box-sizing: border-box;
  font-size: 13px;
}

.container {
  max-width: 860px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  border-bottom: 1px solid #1f2937;
  padding-bottom: 12px;
}

.badge {
  background: rgba(37, 99, 235, 0.15);
  color: #3b82f6;
  padding: 2px 7px;
  border-radius: 99px;
  font-size: 0.65rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  display: inline-block;
  margin-bottom: 4px;
}

.title {
  font-size: 1.25rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0;
  color: #ffffff;
}

.selector-group {
  display: flex;
  gap: 8px;
}

.select-wrapper {
  position: relative;
}

.select-wrapper select {
  appearance: none;
  background-color: #111827;
  border: 1px solid #374151;
  color: #f3f4f6;
  padding: 6px 26px 6px 10px;
  border-radius: 7px;
  font-size: 0.78rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.select-wrapper select:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.2);
}

.select-wrapper::after {
  content: "▼";
  font-size: 0.65rem;
  color: #9ca3af;
  position: absolute;
  right: 9px;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
}

/* Manual Bar */
.manual-bar {
  background: #111827;
  border: 1px solid #1f2937;
  border-radius: 9px;
  padding: 9px 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}

.manual-tag {
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  padding: 2px 6px;
  border-radius: 5px;
  background: rgba(156, 163, 175, 0.14);
  color: #9ca3af;
  width: fit-content;
}

.manual-tag.is-active {
  background: rgba(16, 185, 129, 0.16);
  color: #34d399;
}

.manual-controls {
  display: flex;
  align-items: flex-end;
  flex-wrap: wrap;
  gap: 7px;
}

.manual-field {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.manual-field label {
  font-size: 0.62rem;
  font-weight: 600;
  color: #9ca3af;
  text-transform: uppercase;
}

.manual-num-input {
  width: 64px;
  background: #1f2937;
  border: 1px solid #374151;
  color: #f3f4f6;
  border-radius: 6px;
  padding: 5px 7px;
  font-size: 0.78rem;
  font-weight: 600;
  font-family: 'JetBrains Mono', monospace;
}

.manual-num-input:focus {
  outline: none;
  border-color: #2563eb;
}

.btn-sm {
  padding: 6px 10px;
  font-size: 0.72rem;
  border-radius: 7px;
}

.section {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}

.section-title-group {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}

.section-title {
  font-size: 0.9rem;
  font-weight: 600;
  color: #9ca3af;
  margin: 0;
  letter-spacing: 0.02em;
}

.mode-switch {
  display: inline-flex;
  background: #111827;
  border: 1px solid #1f2937;
  border-radius: 7px;
  padding: 2px;
  gap: 2px;
}

.mode-btn {
  background: transparent;
  border: none;
  color: #9ca3af;
  font-family: inherit;
  font-size: 0.68rem;
  font-weight: 600;
  padding: 4px 8px;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.15s ease;
}

.mode-btn:hover {
  color: #f3f4f6;
}

.mode-btn.active {
  background: #2563eb;
  color: #ffffff;
}

.thumb-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 8px;
}

@media (max-width: 900px) {
  .thumb-grid { grid-template-columns: repeat(3, 1fr); }
}
@media (max-width: 600px) {
  .thumb-grid { grid-template-columns: repeat(2, 1fr); }
}

.thumb-card {
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid #1f2937;
  background-color: #111827;
  aspect-ratio: 16/9;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
}

.poster {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.3s ease, filter 0.25s ease;
}

.thumb-card.mode-with-text .poster {
  filter: contrast(1.08) saturate(1.12);
}

.thumb-card.mode-no-text .poster {
  filter: contrast(1.05) saturate(1.08);
}

.thumb-card.mode-light-edit .poster {
  filter: brightness(1.03) contrast(1.1) saturate(1.15);
  transform: scale(1.06);
}

.thumb-card.mode-light-edit.flip-x .poster {
  transform: scale(-1.06, 1.06);
}

.thumb-card:hover .poster {
  transform: scale(1.05);
}

.thumb-card.mode-light-edit.flip-x:hover .poster {
  transform: scale(-1.05, 1.05);
}

.thumb-index {
  position: absolute;
  top: 5px;
  left: 5px;
  background: rgba(0, 0, 0, 0.75);
  backdrop-filter: blur(4px);
  color: #fff;
  font-size: 0.62rem;
  font-weight: 600;
  padding: 1px 5px;
  border-radius: 4px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  z-index: 3;
}

.btn-thumb-download {
  position: absolute;
  top: 5px;
  right: 5px;
  background: rgba(37, 99, 235, 0.9);
  color: #ffffff;
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 4px;
  padding: 2px 6px;
  font-family: inherit;
  font-size: 0.6rem;
  font-weight: 600;
  cursor: pointer;
  z-index: 3;
  transition: background 0.15s ease;
}

.btn-thumb-download:hover {
  background: #1d4ed8;
}

.watermark-preview {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  text-align: center;
  background: linear-gradient(180deg, rgba(0,0,0,0) 0%, rgba(0, 0, 0, 0.85) 100%);
  padding: 8px 4px 4px 4px;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1px;
}

.wm-title {
  font-size: 0.65rem;
  font-weight: 800;
  color: #FFFFFF;
  text-transform: uppercase;
  letter-spacing: 0.03em;
  filter: drop-shadow(0px 2px 4px rgba(0, 0, 0, 0.9));
  line-height: 1.1;
}

.wm-ep {
  font-size: 0.58rem;
  font-weight: 900;
  color: #FFD700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  filter: drop-shadow(0px 2px 3px rgba(0, 0, 0, 0.9));
}

.grid-inputs {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
}

@media (max-width: 768px) {
  .grid-inputs { grid-template-columns: 1fr; }
}

.input-card {
  background: #111827;
  border: 1px solid #1f2937;
  border-radius: 9px;
  padding: 10px 12px;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.input-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.input-header label {
  font-size: 0.68rem;
  font-weight: 600;
  color: #9ca3af;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.styled-input, .styled-textarea {
  width: 100%;
  background: #1f2937;
  border: 1px solid #374151;
  color: #f3f4f6;
  border-radius: 6px;
  padding: 8px 10px;
  font-size: 0.78rem;
  box-sizing: border-box;
  font-family: inherit;
}

.styled-input:focus, .styled-textarea:focus {
  outline: none;
  border-color: #2563eb;
  background: #1f2937;
}

.link-style {
  color: #60a5fa;
  font-weight: 500;
}

.styled-textarea {
  resize: vertical;
  min-height: 95px;
  line-height: 1.45;
}

.huge-box .styled-textarea {
  min-height: 135px;
}

.code-font {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.74rem;
  color: #34d399;
}

.btn {
  font-family: inherit;
  font-weight: 600;
  font-size: 0.75rem;
  padding: 6px 12px;
  border-radius: 7px;
  cursor: pointer;
  border: none;
  transition: all 0.2s ease;
}

.btn-primary {
  background: #2563eb;
  color: #ffffff;
  box-shadow: 0 2px 8px rgba(37, 99, 235, 0.2);
}

.btn-primary:hover {
  background: #1d4ed8;
  transform: translateY(-1px);
}

.btn-secondary {
  background: #374151;
  color: #ffffff;
}

.btn-secondary:hover {
  background: #4b5563;
}

.btn-copy {
  background: #1f2937;
  border: 1px solid #374151;
  color: #cbd5e1;
  padding: 3px 8px;
  border-radius: 5px;
  font-size: 0.68rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s ease;
}

.btn-copy:hover {
  background: #374151;
  color: #ffffff;
  border-color: #4b5563;
}
</style>
