<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  photo: { type: Object, required: true },
  index: { type: Number, required: true },
  scrollY: { type: Number, default: 0 },
  mouseX: { type: Number, default: 0 },
  mouseY: { type: Number, default: 0 },
})

const cardEl = ref(null)
const cardRect = ref({ top: 0, height: 0 })
const isHover = ref(false)
const isVisible = ref(false)

const isLeft = computed(() => props.index % 2 === 0)

// Seberapa "terpusat" kartu di viewport (0=tepi, 1=tengah persis)
const centered = computed(() => {
  if (!cardRect.value.height) return 0
  const vh = window.innerHeight
  const cardCenter = cardRect.value.top + cardRect.value.height / 2 - props.scrollY
  const dist = Math.abs(cardCenter - vh / 2) / (vh * 0.65)
  return Math.max(0, 1 - dist)
})

// Progress untuk parallax (0=bawah viewport, 1=atas viewport)
const progress = computed(() => {
  if (!cardRect.value.height) return 0
  const vh = window.innerHeight
  const cardCenter = cardRect.value.top + cardRect.value.height / 2 - props.scrollY
  return 1 - (cardCenter / vh)
})

// Parallax wrapper card naik/turun
const parallaxY = computed(() => (progress.value - 0.5) * 80)

// Rotasi Z halus zig-zag
const tiltZ = computed(() => {
  const base = isLeft.value ? -2 : 2
  return base + (progress.value - 0.5) * 4
})

// Hover scale wrapper
const hoverScale = computed(() => isHover.value ? 1.03 : 1)

// Mouse tilt 3D saat hover
const tiltX = computed(() => isHover.value ? -props.mouseY * 6 : 0)
const tiltY = computed(() => isHover.value ? props.mouseX * 6 : 0)

// === EFEK CLOSEUP SAAT SCROLL ===
// Saat kartu mendekati tengah viewport, foto zoom in (closeup)
// baseline 1.04 biar foto sedikit lebih besar dari frame (ruang untuk drift)
const photoScale = computed(() => {
  const base = isHover.value ? 1.12 : 1.04
  const zoomBoost = centered.value * 0.20   // tambah 0..0.20 saat di tengah
  return base + zoomBoost
})

// Foto juga geser sedikit berdasarkan mouse saat hover (paralaks dalam frame)
const photoTranslateX = computed(() => isHover.value ? props.mouseX * 14 : 0)
const photoTranslateY = computed(() => isHover.value ? props.mouseY * 14 : 0)

// Brightness naik sedikit saat centered (spotlight effect)
const photoBrightness = computed(() => 0.80 + centered.value * 0.18)

const updateRect = () => {
  if (!cardEl.value) return
  const r = cardEl.value.getBoundingClientRect()
  cardRect.value = { top: r.top + window.scrollY, height: r.height }
}

let observer = null
onMounted(() => {
  updateRect()
  window.addEventListener('resize', updateRect)
  observer = new IntersectionObserver(
    ([entry]) => { isVisible.value = entry.isIntersecting },
    { threshold: 0.1 }
  )
  observer.observe(cardEl.value)
})
onUnmounted(() => {
  window.removeEventListener('resize', updateRect)
  observer?.disconnect()
})
</script>

<template>
  <article
    ref="cardEl"
    class="photo-card"
    :class="{ left: isLeft, right: !isLeft, visible: isVisible }"
    @mouseenter="isHover = true"
    @mouseleave="isHover = false"
  >
    <!-- Meta info di samping -->
    <div class="meta">
      <span class="meta-num">{{ photo.title }}</span>
      <h2 class="meta-caption">{{ photo.caption }}</h2>
      <span class="meta-year">{{ photo.year }}</span>
      <div class="meta-line" />
    </div>

    <!-- Wrapper foto: parallax + tilt 3D -->
    <div
      class="photo-wrap"
      :style="{
        transform: `
          translateY(${parallaxY}px)
          rotateX(${tiltX}deg)
          rotateY(${tiltY}deg)
          rotateZ(${tiltZ}deg)
          scale(${hoverScale})
        `
      }"
    >
      <div class="photo-frame">
        <!-- Foto: zoom closeup scroll-driven + drift animation + mouse parallax -->
        <img
          :src="photo.src"
          :alt="photo.caption"
          class="photo-img"
          :class="{ alive: isVisible, hovering: isHover }"
          :style="{
            '--scale': photoScale,
            '--tx': photoTranslateX + 'px',
            '--ty': photoTranslateY + 'px',
            filter: `grayscale(1) contrast(1.15) brightness(${photoBrightness})`
          }"
          loading="lazy"
        />
        <div class="photo-grain" />
        <div class="photo-vignette" />
        <div class="photo-border" />

        <!-- Spotlight overlay yang intensitasnya naik saat centered -->
        <div
          class="photo-spotlight"
          :style="{ opacity: centered * 0.25 }"
        />
      </div>

      <span class="photo-tag">{{ String(index + 1).padStart(2, '0') }}</span>
    </div>
  </article>
</template>

<style scoped>
.photo-card {
  position: relative;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 4rem;
  max-width: 1200px;
  margin: 0 auto;
  opacity: 0;
  transform: translateY(50px);
  transition: opacity 1.4s cubic-bezier(0.16, 1, 0.3, 1),
              transform 1.4s cubic-bezier(0.16, 1, 0.3, 1);
}

.photo-card.visible {
  opacity: 1;
  transform: translateY(0);
}

.photo-card.right .meta  { order: 2; text-align: right; }
.photo-card.right .meta-line { margin-left: auto; }
.photo-card.right .photo-wrap { order: 1; }

/* === Meta === */
.meta { position: relative; padding: 1rem 0; }
.meta-num {
  display: block;
  font-size: 0.75rem;
  letter-spacing: 0.3em;
  color: rgba(255,255,255,0.4);
  margin-bottom: 1rem;
  text-transform: uppercase;
}
.meta-caption {
  font-size: clamp(1.8rem, 4vw, 3.2rem);
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1.05;
  margin-bottom: 1.5rem;
  background: linear-gradient(180deg, #fff 0%, rgba(255,255,255,0.4) 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
.meta-year {
  font-size: 0.85rem;
  color: rgba(255,255,255,0.4);
  letter-spacing: 0.15em;
}
.meta-line {
  width: 60px;
  height: 1px;
  background: rgba(255,255,255,0.2);
  margin-top: 1.5rem;
}

/* === Photo wrapper === */
.photo-wrap {
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.9s cubic-bezier(0.16, 1, 0.3, 1);
  will-change: transform;
}

.photo-frame {
  position: relative;
  aspect-ratio: 3 / 4;
  overflow: hidden;
  border-radius: 4px;
  box-shadow:
    0 40px 100px rgba(0, 0, 0, 0.7),
    0 10px 30px rgba(0, 0, 0, 0.4);
  background: #0a0a0a;
}

/* === Foto: closeup scroll-driven + breathing drift === */
.photo-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  filter: grayscale(1) contrast(1.15) brightness(0.80);
  transition: filter 0.8s ease;
  will-change: transform, filter;
  transform-origin: center center;
  /* default CSS vars — ditimpa oleh inline style */
  --scale: 1.04;
  --tx: 0px;
  --ty: 0px;
  transform: scale(var(--scale)) translate(var(--tx), var(--ty));
}

/* Drift animation: bergerak lambat di atas scale yang sudah di-set CSS var */
.photo-img.alive:not(.hovering) {
  animation: photoDrift 14s ease-in-out infinite;
}

@keyframes photoDrift {
  0%   { transform: scale(var(--scale)) translate(0px,   0px); }
  20%  { transform: scale(var(--scale)) translate(5px,  -4px); }
  40%  { transform: scale(var(--scale)) translate(-4px,  5px); }
  60%  { transform: scale(var(--scale)) translate(3px,   3px); }
  80%  { transform: scale(var(--scale)) translate(-2px, -3px); }
  100% { transform: scale(var(--scale)) translate(0px,   0px); }
}

/* Grain bergerak */
.photo-grain {
  position: absolute;
  inset: -20%;
  pointer-events: none;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='1.2' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  opacity: 0.15;
  mix-blend-mode: overlay;
  animation: grainShift 0.8s steps(6) infinite;
}
@keyframes grainShift {
  0%   { transform: translate(0, 0); }
  20%  { transform: translate(-3%, 2%); }
  40%  { transform: translate(2%, -1%); }
  60%  { transform: translate(-1%, -3%); }
  80%  { transform: translate(3%, 1%); }
  100% { transform: translate(0, 0); }
}

.photo-vignette {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: radial-gradient(ellipse at center, transparent 45%, rgba(0,0,0,0.6) 100%);
}

.photo-border {
  position: absolute;
  inset: 0;
  pointer-events: none;
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 4px;
}

/* Spotlight muncul saat foto centered di viewport */
.photo-spotlight {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: radial-gradient(ellipse at 50% 40%, rgba(255,255,255,0.18) 0%, transparent 65%);
  transition: opacity 0.6s ease;
}

.photo-tag {
  position: absolute;
  bottom: -2rem;
  right: 0;
  font-size: 0.7rem;
  letter-spacing: 0.3em;
  color: rgba(255,255,255,0.35);
}

@media (max-width: 768px) {
  .photo-card {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  .photo-card.right .meta { order: 1; text-align: left; }
  .photo-card.right .meta-line { margin-left: 0; }
  .photo-card.right .photo-wrap { order: 2; }
  .meta-caption { margin-bottom: 0.5rem; }
}
</style>
