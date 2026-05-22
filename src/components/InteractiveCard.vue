<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

defineProps({
  src:     { type: String, required: true },
  caption: { type: String, default: '' },
  year:    { type: String, default: '' },
})

const CHAIN_LEN = 130   // px from bolt to card top at rest

// --- Reactive (bound to template) ---
const cardX  = ref(0)   // horizontal offset from rest
const cardY  = ref(0)   // vertical offset from rest
const rx     = ref(0)   // pitch tilt
const ry     = ref(0)   // yaw tilt
const rz     = ref(0)   // roll / hang angle
const shineX = ref(50)
const shineY = ref(50)
const isGrab = ref(false)
const strPath = ref('')

// --- Internal physics (non-reactive, updated in RAF) ---
let cx = 0, cy = 0          // card world offset
let vcx = 0, vcy = 0        // card velocity
let vx = 0, vy = 0, vz = 0  // tilt velocities
let normMx = 0, normMy = 0  // mouse -1..1
let dragging = false
let dragOffX = 0, dragOffY = 0
let mVx = 0, mVy = 0        // last frame mouse velocity
let prevMx = 0, prevMy = 0
let floatT = 0
let rafId = null

const sceneEl = ref(null)

// Bolt center in page coords (scene top-center + half bolt height)
function boltPos() {
  const r = sceneEl.value?.getBoundingClientRect()
  if (!r) return { x: 0, y: 0 }
  return { x: r.left + r.width / 2, y: r.top + 8 }
}

// Rebuild the SVG bezier string from bolt to card attachment point
function updatePath() {
  // bolt in SVG viewBox coords (200, 10)
  const bvx = 200, bvy = 10
  const ex  = bvx + cx
  const ey  = bvy + CHAIN_LEN + cy

  // Quadratic bezier control point — natural droop
  const dx = ex - bvx, dy = ey - bvy
  const len = Math.sqrt(dx * dx + dy * dy) || 1
  const droop = Math.min(len * 0.14, 28)
  const cpX = (bvx + ex) / 2 + (-dy / len) * droop
  const cpY = (bvy + ey) / 2 + ( dx / len) * droop

  strPath.value = `M ${bvx} ${bvy} Q ${cpX.toFixed(2)} ${cpY.toFixed(2)} ${ex.toFixed(2)} ${ey.toFixed(2)}`
}

// --- Event handlers ---
function onMouseMove(e) {
  mVx = e.clientX - prevMx
  mVy = e.clientY - prevMy
  prevMx = e.clientX
  prevMy = e.clientY
  normMx = (e.clientX / window.innerWidth  - 0.5) * 2
  normMy = (e.clientY / window.innerHeight - 0.5) * 2
  shineX.value = (e.clientX / window.innerWidth)  * 100
  shineY.value = (e.clientY / window.innerHeight) * 100

  if (dragging) {
    const bp = boltPos()
    cx = e.clientX - bp.x - dragOffX
    cy = e.clientY - bp.y - CHAIN_LEN - dragOffY
    cardX.value = cx
    cardY.value = cy
  }
}

function onMouseDown(e) {
  dragging = true
  isGrab.value = true
  mVx = mVy = 0
  prevMx = e.clientX
  prevMy = e.clientY
  const bp = boltPos()
  // Record offset from card-attachment-point to cursor
  dragOffX = e.clientX - bp.x - cx
  dragOffY = e.clientY - bp.y - CHAIN_LEN - cy
}

function onMouseUp() {
  if (!dragging) return
  dragging = false
  isGrab.value = false
  vcx = mVx * 0.55   // transfer throw momentum
  vcy = mVy * 0.55
}

function onTouchStart(e) {
  const t = e.touches[0]
  mVx = mVy = 0
  prevMx = t.clientX
  prevMy = t.clientY
  const bp = boltPos()
  dragOffX = t.clientX - bp.x - cx
  dragOffY = t.clientY - bp.y - CHAIN_LEN - cy
  dragging = true
  isGrab.value = true
}

function onTouchMove(e) {
  const t = e.touches[0]
  mVx = t.clientX - prevMx
  mVy = t.clientY - prevMy
  prevMx = t.clientX
  prevMy = t.clientY
  const bp = boltPos()
  cx = t.clientX - bp.x - dragOffX
  cy = t.clientY - bp.y - CHAIN_LEN - dragOffY
  cardX.value = cx
  cardY.value = cy
}

function onTouchEnd() {
  dragging = false
  isGrab.value = false
  vcx = mVx * 0.55
  vcy = mVy * 0.55
}

// --- Physics loop ---
function tick() {
  // Spring back to rest when not grabbed
  if (!dragging) {
    floatT += 0.012
    const restY = Math.sin(floatT) * 9   // gentle float

    vcx += (0     - cx) * 0.040
    vcy += (restY - cy) * 0.040
    vcx *= 0.90
    vcy *= 0.90
    cx  += vcx
    cy  += vcy
    cardX.value = cx
    cardY.value = cy
  }

  // rz: card hangs perpendicular to string (pendulum)
  const safeLen = Math.max(CHAIN_LEN + cy, 15)
  const hangAngle = Math.atan2(cx, safeLen) * (180 / Math.PI)
  vz += (hangAngle * 0.68 - rz.value) * 0.12
  vz *= 0.86
  rz.value += vz

  // rx / ry: mouse tilt (or velocity-feel while dragging)
  const tRx = dragging ? Math.max(-22, Math.min(22, -vcy * 1.8)) : -normMy * 18
  const tRy = dragging ? Math.max(-22, Math.min(22,  vcx * 1.8)) :  normMx * 26
  vx += (tRx - rx.value) * 0.075
  vy += (tRy - ry.value) * 0.075
  vx *= 0.82
  vy *= 0.82
  rx.value += vx
  ry.value += vy

  updatePath()
  rafId = requestAnimationFrame(tick)
}

onMounted(() => {
  window.addEventListener('mousemove',  onMouseMove,  { passive: true })
  window.addEventListener('mouseup',    onMouseUp)
  window.addEventListener('touchstart', onTouchStart, { passive: true })
  window.addEventListener('touchmove',  onTouchMove,  { passive: true })
  window.addEventListener('touchend',   onTouchEnd)
  tick()
})

onUnmounted(() => {
  cancelAnimationFrame(rafId)
  window.removeEventListener('mousemove',  onMouseMove)
  window.removeEventListener('mouseup',    onMouseUp)
  window.removeEventListener('touchstart', onTouchStart)
  window.removeEventListener('touchmove',  onTouchMove)
  window.removeEventListener('touchend',   onTouchEnd)
})
</script>

<template>
  <div class="ic-scene" ref="sceneEl" :class="{ grabbing: isGrab }">

    <!-- Fixed bolt/anchor -->
    <div class="ic-bolt" />

    <!-- Dynamic chain SVG — centered on bolt, overflows freely -->
    <svg class="ic-str" viewBox="0 0 400 600" preserveAspectRatio="xMidYMin meet">
      <defs>
        <filter id="chain-blur">
          <feGaussianBlur stdDeviation="2.5" />
        </filter>
      </defs>
      <!-- Shadow under chain -->
      <path :d="strPath" class="str-shadow" />
      <!-- Main chain links (dashed = link simulation) -->
      <path :d="strPath" class="str-main" />
      <!-- Highlight on top of links -->
      <path :d="strPath" class="str-hi" />
    </svg>

    <!-- Card container: translate (position) + rotateZ (hang angle) -->
    <div
      class="ic-hang-wrap"
      :style="{ transform: `translate(calc(-50% + ${cardX}px), ${cardY}px) rotateZ(${rz}deg)` }"
    >
      <!-- Card inner: rotateX + rotateY (mouse tilt, origin center) -->
      <div
        class="ic-card"
        :style="{ transform: `rotateX(${rx}deg) rotateY(${ry}deg)` }"
        @mousedown="onMouseDown"
        @touchstart.prevent="onTouchStart"
      >
        <!-- Photo -->
        <div class="ic-photo-wrap">
          <img :src="src" :alt="caption" class="ic-img" />

          <!-- Holographic shine -->
          <div
            class="ic-shine"
            :style="{
              background: `radial-gradient(circle at ${shineX}% ${shineY}%,
                rgba(255,255,255,0.24) 0%,
                rgba(180,210,255,0.07) 35%,
                transparent 65%)`
            }"
          />
          <!-- Rainbow iridescent -->
          <div class="ic-rainbow" />
        </div>

        <!-- Label strip -->
        <div class="ic-footer">
          <span class="ic-caption">{{ caption }}</span>
          <span class="ic-year">{{ year }}</span>
        </div>
      </div>
    </div>

    <!-- Hint text -->
    <p class="ic-hint" :class="{ fade: isGrab }">drag anywhere &middot; tilt &middot; throw</p>
  </div>
</template>

<style scoped>
/* ===== Scene ===== */
.ic-scene {
  position: relative;
  width: 100%;
  min-height: 700px;
  perspective: 1100px;
  perspective-origin: 50% 0%;
  cursor: grab;
  user-select: none;
  overflow: visible;
}
.ic-scene.grabbing { cursor: grabbing; }

/* ===== Bolt ===== */
.ic-bolt {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: radial-gradient(circle at 38% 32%, #e0e0e0, #888 60%, #555);
  box-shadow: 0 3px 10px rgba(0,0,0,0.8), inset 0 1px 2px rgba(255,255,255,0.35);
  z-index: 10;
}

/* ===== Chain SVG ===== */
.ic-str {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 400px;
  height: 600px;
  pointer-events: none;
  overflow: visible;
  z-index: 2;
}
.str-shadow {
  fill: none;
  stroke: rgba(0,0,0,0.65);
  stroke-width: 7;
  stroke-linecap: round;
  stroke-dasharray: 12 7;
  filter: url(#chain-blur);
}
.str-main {
  fill: none;
  stroke: #b0b0b0;
  stroke-width: 2.8;
  stroke-linecap: round;
  stroke-dasharray: 11 6;
}
.str-hi {
  fill: none;
  stroke: rgba(255,255,255,0.38);
  stroke-width: 1;
  stroke-linecap: round;
  stroke-dasharray: 11 6;
  stroke-dashoffset: 4;
}

/* ===== Card positioner ===== */
/* Sits at bolt + CHAIN_LEN below, then offset by cardX/Y transform */
.ic-hang-wrap {
  position: absolute;
  top: 130px;   /* = CHAIN_LEN */
  left: 50%;
  transform-origin: top center;
  transform-style: preserve-3d;
  z-index: 5;
}

/* ===== Card ===== */
.ic-card {
  position: relative;
  width: clamp(240px, 36vw, 360px);
  background: #fff;
  border-radius: 8px;
  transform-origin: center center;
  transform-style: preserve-3d;
  box-shadow:
    0 60px 140px rgba(0,0,0,0.75),
    0 24px 48px  rgba(0,0,0,0.50),
    0  6px 16px  rgba(0,0,0,0.30),
    inset 0 0 0 1px rgba(255,255,255,0.10);
  cursor: inherit;
  transition: box-shadow 0.3s ease;
}
.grabbing .ic-card {
  box-shadow:
    0 80px 180px rgba(0,0,0,0.85),
    0 32px 64px  rgba(0,0,0,0.60),
    inset 0 0 0 1px rgba(255,255,255,0.10);
}

/* ===== Photo ===== */
.ic-photo-wrap {
  position: relative;
  width: 100%;
  aspect-ratio: 3/4;
  overflow: hidden;
  border-radius: 8px 8px 0 0;
  background: #070707;
}

.ic-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  filter: brightness(0.93) contrast(1.08);
  /* Ellipse gradient mask — subject floats in darkness */
  -webkit-mask-image: radial-gradient(
    ellipse 90% 94% at 50% 43%,
    #000 48%,
    rgba(0,0,0,0.76) 63%,
    rgba(0,0,0,0.28) 79%,
    transparent 95%
  );
  mask-image: radial-gradient(
    ellipse 90% 94% at 50% 43%,
    #000 48%,
    rgba(0,0,0,0.76) 63%,
    rgba(0,0,0,0.28) 79%,
    transparent 95%
  );
  animation: imgDrift 11s ease-in-out infinite;
  will-change: transform;
}
@keyframes imgDrift {
  0%,100% { transform: scale(1.06) translate(0px,  0px); }
  28%     { transform: scale(1.09) translate(4px, -5px); }
  55%     { transform: scale(1.07) translate(-3px, 4px); }
  80%     { transform: scale(1.08) translate(2px,  2px); }
}

/* Holographic shine */
.ic-shine {
  position: absolute;
  inset: 0;
  pointer-events: none;
  border-radius: 8px 8px 0 0;
  mix-blend-mode: screen;
  transition: background 0.06s linear;
}

/* Rainbow iridescent edge */
.ic-rainbow {
  position: absolute;
  inset: 0;
  pointer-events: none;
  border-radius: 8px 8px 0 0;
  background: linear-gradient(135deg,
    rgba(255,100,200,0.07) 0%,
    rgba(100,200,255,0.07) 30%,
    rgba(200,255,100,0.07) 60%,
    rgba(255,180,100,0.07) 100%
  );
  mix-blend-mode: overlay;
  animation: rainbowShift 7s linear infinite;
}
@keyframes rainbowShift {
  to { filter: hue-rotate(360deg); }
}

/* ===== Label strip ===== */
.ic-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.65rem 1rem;
  background: #fff;
  border-radius: 0 0 8px 8px;
  font-family: -apple-system, BlinkMacSystemFont, 'Inter', sans-serif;
}
.ic-caption {
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: #111;
}
.ic-year {
  font-size: 0.72rem;
  color: #999;
  letter-spacing: 0.1em;
}

/* ===== Hint ===== */
.ic-hint {
  position: absolute;
  bottom: 1.5rem;
  left: 50%;
  transform: translateX(-50%);
  font-size: 0.68rem;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.25);
  white-space: nowrap;
  transition: opacity 0.5s ease;
  pointer-events: none;
}
.ic-hint.fade { opacity: 0; }
</style>
