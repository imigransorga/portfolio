<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import PhotoCard from './components/PhotoCard.vue'
import InteractiveCard from './components/InteractiveCard.vue'

const photos = [
  { id: 1, src: '/photos/1.jpeg', title: 'No. 01', caption: 'Rizkya Yahya', year: '2024' },
]

const skills = [
  { cat: 'Frontend',  items: ['Vue.js', 'React.js', 'TypeScript', 'JavaScript'] },
  { cat: 'Backend',   items: ['Laravel', 'PHP', 'Golang', 'Python'] },
  { cat: 'Database',  items: ['MySQL', 'PostgreSQL'] },
  { cat: 'DevOps',    items: ['Docker', 'CI/CD', 'Render.com', 'Sentry'] },
  { cat: 'Other',     items: ['Dart', 'C++', 'IoT', 'RESTful API'] },
]

const experiences = [
  {
    company: 'PT Bandung Eco Sinergi Teknologi',
    role: 'Full Stack Developer',
    period: 'Mar 2025 – Jan 2026',
    highlights: [
      'Revamp & optimasi website: security, performance, scalability',
      'End-to-end dev — frontend, backend, database, server, CI/CD',
      'Lead IT projects, translate kebutuhan bisnis ke solusi teknis',
      'Digitalisasi keuangan, administrasi, arsip, dan warehouse',
    ],
  },
  {
    company: 'PT Allin Karya Nusantara',
    role: 'Full Stack Developer / Project Manager',
    period: 'Feb 2020 – Feb 2025',
    highlights: [
      'Manage & lead digital projects termasuk pengembangan website UMKM',
      'Koordinasi tim, assign task, dan delivery project tepat waktu',
      'Support rekrutmen, onboarding, dan staffing tim teknis',
      'Branding, promosi, dan representasi perusahaan',
    ],
  },
  {
    company: 'DLH Cimahi — Internship',
    role: 'Full Stack Developer',
    period: 'Sep 2024 – Feb 2025',
    highlights: [
      'Build & deploy website PATALI untuk manajemen lingkungan Kota Cimahi',
      'Frontend Vue.js · Backend Laravel · Database PostgreSQL',
      'Deployment Docker + Render.com, monitoring Sentry',
      'Kolaborasi stakeholder untuk kebutuhan data lingkungan',
    ],
  },
]

// Scroll + mouse
const scrollY    = ref(0)
const mouseX     = ref(0)
const mouseY     = ref(0)

// Cursor ring (smooth trail)
const cursorX    = ref(-300)
const cursorY    = ref(-300)
const cursorBig  = ref(false)
let tcx = -300, tcy = -300
let cursorRaf = null

function animateCursor() {
  cursorX.value += (tcx - cursorX.value) * 0.14
  cursorY.value += (tcy - cursorY.value) * 0.14
  cursorRaf = requestAnimationFrame(animateCursor)
}

const onScroll = () => { scrollY.value = window.scrollY }

const onMouseMove = (e) => {
  mouseX.value = (e.clientX / window.innerWidth  - 0.5) * 2
  mouseY.value = (e.clientY / window.innerHeight - 0.5) * 2
  tcx = e.clientX
  tcy = e.clientY
  cursorBig.value = !!e.target.closest('a, button, .ic-card, .skill-tag')
}

// Reveal on scroll
let revealObserver = null
function initReveal() {
  revealObserver = new IntersectionObserver((entries) => {
    entries.forEach(el => {
      if (el.isIntersecting) {
        el.target.classList.add('in')
        revealObserver.unobserve(el.target)
      }
    })
  }, { threshold: 0.12 })

  document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el))
}

onMounted(() => {
  window.addEventListener('scroll',    onScroll,    { passive: true })
  window.addEventListener('mousemove', onMouseMove, { passive: true })
  animateCursor()
  setTimeout(initReveal, 100)
})
onUnmounted(() => {
  window.removeEventListener('scroll',    onScroll)
  window.removeEventListener('mousemove', onMouseMove)
  cancelAnimationFrame(cursorRaf)
  revealObserver?.disconnect()
})
</script>

<template>
  <!-- ── Atmosphere ── -->
  <div class="orb orb-1" />
  <div class="orb orb-2" />
  <div class="orb orb-3" />
  <div class="orb orb-4" />

  <!-- Custom cursor ring -->
  <div
    class="cursor-ring"
    :class="{ big: cursorBig }"
    :style="{ transform: `translate(${cursorX}px, ${cursorY}px)` }"
  />

  <!-- Mouse glow (existing) -->
  <div class="bg-glow" :style="{ transform: `translate(${mouseX * 30}px, ${mouseY * 30}px)` }" />

  <!-- ── Header ── -->
  <header class="header">
    <div class="logo">RYW<span>°</span></div>
    <nav class="nav">
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#experience">Work</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- ── HERO ── -->
  <section class="hero">

    <!-- Face animation — right side background -->
    <div class="hero-face" :style="{ transform: `translateY(${scrollY * 0.18}px)` }">
      <div class="hero-face-inner">
        <img src="/photos/1.jpeg" alt="Rizkya Wildani" class="hero-face-img" />
        <!-- Moving light sweep -->
        <div class="hero-face-light" />
        <!-- Scanlines overlay -->
        <div class="hero-face-scan" />
      </div>
      <!-- Gradient fade to black on left & edges -->
      <div class="hero-face-fade" />
    </div>

    <!-- Text content -->
    <div class="hero-content">
      <span class="hero-label">— Full Stack Developer &amp; Project Manager</span>
      <h1 class="hero-title" :style="{ transform: `translateY(${scrollY * -0.25}px)` }">
        Rizkya<br/>
        <em>Wildani.</em>
      </h1>
      <p class="hero-sub" :style="{ transform: `translateY(${scrollY * -0.12}px)`, opacity: 1 - scrollY / 500 }">
        Building scalable systems &amp; leading teams —<br/>
        Bandung, Indonesia · Open to opportunities.
      </p>
      <div class="hero-links" :style="{ opacity: 1 - scrollY / 350 }">
        <a href="https://github.com/rizkyayahyaa" target="_blank" rel="noopener" class="hero-link">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"/></svg>
          GitHub
        </a>
        <a href="https://www.linkedin.com/in/rizkya-yahya-874000277/" target="_blank" rel="noopener" class="hero-link">
          <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
          LinkedIn
        </a>
      </div>
    </div>

    <div class="scroll-hint">
      <span>SCROLL</span>
      <div class="scroll-line" />
    </div>
  </section>

  <!-- ── INTERACTIVE CARD ── -->
  <section id="work" class="featured">
    <span class="section-label reveal">— DRAG · TILT · PLAY</span>
    <InteractiveCard
      :src="photos[0].src"
      :caption="photos[0].caption"
      :year="photos[0].year"
    />
  </section>

  <!-- ── ABOUT ── -->
  <section id="about" class="about">
    <span class="section-label reveal">— About Me</span>
    <div class="about-grid">
      <div class="about-text">
        <h2 class="section-title reveal">Project Manager<br/><em>&amp; Full Stack Dev</em></h2>
        <p class="about-body reveal reveal-d1">
          Saya seorang Project Manager dan Full Stack Developer dengan pengalaman
          mengelola pengembangan web application dari awal hingga deployment.
          Spesialisasi di koordinasi tim, mendefinisikan scope project, dan memastikan
          delivery tepat waktu — sambil aktif berkontribusi di sisi backend dan frontend.
        </p>
        <p class="about-body reveal reveal-d2">
          Dengan fondasi kuat di ilmu komputer, saya fokus membangun sistem yang
          scalable, efisien, dan well-integrated. Saat ini menempuh S1 Informatika
          di Institut Teknologi Nasional Bandung (GPA 3.55/4.00).
        </p>
        <div class="about-stats reveal reveal-d3">
          <div class="stat">
            <span class="stat-num">5+</span>
            <span class="stat-label">Years Experience</span>
          </div>
          <div class="stat">
            <span class="stat-num">3</span>
            <span class="stat-label">Companies</span>
          </div>
          <div class="stat">
            <span class="stat-num">3.55</span>
            <span class="stat-label">GPA / 4.00</span>
          </div>
        </div>
      </div>
      <div class="about-contact reveal reveal-d2">
        <h3 class="contact-head">Contact</h3>
        <ul class="contact-list">
          <li>
            <span class="contact-icon">✉</span>
            <a href="mailto:rizkyayahya13@gmail.com">rizkyayahya13@gmail.com</a>
          </li>
          <li>
            <span class="contact-icon">☎</span>
            <a href="tel:+6285978001217">085978001217</a>
          </li>
          <li>
            <span class="contact-icon">◈</span>
            <a href="https://github.com/rizkyayahyaa" target="_blank" rel="noopener">github.com/rizkyayahyaa</a>
          </li>
          <li>
            <span class="contact-icon">◉</span>
            <a href="https://www.linkedin.com/in/rizkya-yahya-874000277/" target="_blank" rel="noopener">linkedin.com/in/rizkya-yahya</a>
          </li>
          <li>
            <span class="contact-icon">◎</span>
            <span>Bandung, Jawa Barat</span>
          </li>
        </ul>
      </div>
    </div>
  </section>

  <!-- ── SKILLS ── -->
  <section id="skills" class="skills-section">
    <span class="section-label reveal">— Tech Stack</span>
    <h2 class="section-title reveal">Skills &amp;<br/><em>Tools</em></h2>
    <div class="skills-grid">
      <div
        v-for="(group, gi) in skills"
        :key="group.cat"
        class="skill-group reveal"
        :class="`reveal-d${gi % 4}`"
      >
        <span class="skill-cat">{{ group.cat }}</span>
        <div class="skill-tags">
          <span v-for="item in group.items" :key="item" class="skill-tag">{{ item }}</span>
        </div>
      </div>
    </div>
  </section>

  <!-- ── EXPERIENCE ── -->
  <section id="experience" class="exp-section">
    <span class="section-label reveal">— Work Experience</span>
    <h2 class="section-title reveal">Where I've<br/><em>Worked</em></h2>
    <div class="exp-list">
      <div
        v-for="(exp, i) in experiences"
        :key="i"
        class="exp-item reveal"
        :class="`reveal-d${i % 3}`"
      >
        <div class="exp-meta">
          <span class="exp-period">{{ exp.period }}</span>
          <div class="exp-line" />
        </div>
        <div class="exp-body">
          <h3 class="exp-role">{{ exp.role }}</h3>
          <span class="exp-company">{{ exp.company }}</span>
          <ul class="exp-highlights">
            <li v-for="h in exp.highlights" :key="h">{{ h }}</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- ── GALLERY (kalau foto > 1) ── -->
  <section class="gallery" v-if="photos.length > 1">
    <PhotoCard
      v-for="(photo, i) in photos"
      :key="photo.id"
      :photo="photo"
      :index="i"
      :scroll-y="scrollY"
      :mouse-x="mouseX"
      :mouse-y="mouseY"
    />
  </section>

  <!-- ── FOOTER ── -->
  <footer id="contact" class="footer">
    <div class="footer-big reveal">LET'S<br/>TALK.</div>
    <div class="footer-links reveal reveal-d1">
      <a href="https://github.com/rizkyayahyaa" target="_blank" rel="noopener" class="footer-link">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z"/></svg>
        GitHub
      </a>
      <a href="https://www.linkedin.com/in/rizkya-yahya-874000277/" target="_blank" rel="noopener" class="footer-link">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
        LinkedIn
      </a>
      <a href="mailto:rizkyayahya13@gmail.com" class="footer-link">
        <svg viewBox="0 0 24 24" fill="currentColor"><path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/></svg>
        Email
      </a>
    </div>
    <div class="footer-meta reveal reveal-d2">
      <span>rizkyayahya13@gmail.com</span>
      <span>© 2026 — Rizkya Wildani Yahya</span>
    </div>
  </footer>
</template>

<style scoped>
/* ===== Atmosphere ===== */
.bg-glow {
  position: fixed;
  top: 50%; left: 50%;
  width: 80vw; height: 80vw;
  max-width: 900px; max-height: 900px;
  margin-left: -40vw; margin-top: -40vw;
  background: radial-gradient(circle, rgba(255,255,255,0.05) 0%, transparent 60%);
  pointer-events: none;
  z-index: 0;
  transition: transform 0.7s cubic-bezier(0.16, 1, 0.3, 1);
}

/* Floating color orbs */
.orb {
  position: fixed;
  border-radius: 50%;
  pointer-events: none;
  z-index: 0;
  filter: blur(90px);
}
.orb-1 {
  width: 600px; height: 600px;
  background: radial-gradient(circle, rgba(80,60,255,0.18), transparent 70%);
  top: -10%; left: -5%;
  animation: orbDrift1 22s ease-in-out infinite;
}
.orb-2 {
  width: 500px; height: 500px;
  background: radial-gradient(circle, rgba(255,60,120,0.14), transparent 70%);
  bottom: 10%; right: -5%;
  animation: orbDrift2 28s ease-in-out infinite;
}
.orb-3 {
  width: 400px; height: 400px;
  background: radial-gradient(circle, rgba(0,200,180,0.12), transparent 70%);
  top: 50%; left: 40%;
  animation: orbDrift3 18s ease-in-out infinite;
}
.orb-4 {
  width: 350px; height: 350px;
  background: radial-gradient(circle, rgba(255,160,60,0.10), transparent 70%);
  top: 20%; right: 20%;
  animation: orbDrift1 32s ease-in-out infinite reverse;
}
@keyframes orbDrift1 {
  0%,100% { transform: translate(0,   0)  scale(1);   }
  33%      { transform: translate(60px,-50px) scale(1.15); }
  66%      { transform: translate(-30px,40px) scale(0.9);  }
}
@keyframes orbDrift2 {
  0%,100% { transform: translate(0,0)      scale(1);   }
  40%      { transform: translate(-70px,30px) scale(1.1);  }
  70%      { transform: translate(50px,-60px) scale(0.85); }
}
@keyframes orbDrift3 {
  0%,100% { transform: translate(0,0)  scale(1);   }
  50%      { transform: translate(-40px,50px) scale(1.2); }
}

/* ===== Cursor ring ===== */
.cursor-ring {
  position: fixed;
  top: -14px; left: -14px;
  width: 28px; height: 28px;
  border: 1.5px solid rgba(255,255,255,0.55);
  border-radius: 50%;
  pointer-events: none;
  z-index: 9998;
  mix-blend-mode: difference;
  transition: width 0.35s cubic-bezier(0.16,1,0.3,1),
              height 0.35s cubic-bezier(0.16,1,0.3,1),
              top 0.35s cubic-bezier(0.16,1,0.3,1),
              left 0.35s cubic-bezier(0.16,1,0.3,1),
              border-color 0.3s;
  will-change: transform;
}
.cursor-ring.big {
  top: -30px; left: -30px;
  width: 60px; height: 60px;
  border-color: rgba(255,255,255,0.3);
}

/* ===== Header ===== */
.header {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 50;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.8rem 3rem;
  mix-blend-mode: difference;
}
.logo {
  font-size: 0.95rem;
  font-weight: 700;
  letter-spacing: 0.25em;
  color: #fff;
}
.logo span { opacity: 0.5; }
.nav { display: flex; gap: 2rem; }
.nav a {
  color: #fff;
  text-decoration: none;
  font-size: 0.8rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  position: relative;
}
.nav a::after {
  content: '';
  position: absolute;
  bottom: -4px; left: 0;
  width: 0; height: 1px;
  background: currentColor;
  transition: width 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}
.nav a:hover::after { width: 100%; }

/* ===== Hero ===== */
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  overflow: hidden;
  z-index: 2;
}

/* Face animation — right background */
.hero-face {
  position: absolute;
  right: 0;
  top: 0;
  width: 55%;
  height: 100%;
  z-index: 1;
  will-change: transform;
}
.hero-face-inner {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: hidden;
}
.hero-face-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top center;
  filter: contrast(1.1) brightness(0.65) saturate(0.7);
  animation: faceTurn 14s ease-in-out infinite;
  transform-origin: center center;
  will-change: transform;
}
@keyframes faceTurn {
  0%   { transform: perspective(1000px) rotateY(-22deg) scale(1.10) translateX(20px); }
  42%  { transform: perspective(1000px) rotateY( 12deg) scale(1.04) translateX(-15px); }
  58%  { transform: perspective(1000px) rotateY( 12deg) scale(1.04) translateX(-15px); }
  100% { transform: perspective(1000px) rotateY(-22deg) scale(1.10) translateX(20px); }
}

/* Moving light sweep — simulates directional lighting on turning face */
.hero-face-light {
  position: absolute;
  inset: 0;
  pointer-events: none;
  animation: lightSweep 14s ease-in-out infinite;
}
@keyframes lightSweep {
  0%,100% { background: linear-gradient(105deg, rgba(0,0,0,0.55) 0%, transparent 55%, rgba(255,255,255,0.04) 100%); }
  42%,58% { background: linear-gradient(255deg, rgba(0,0,0,0.5) 0%,  transparent 55%, rgba(255,255,255,0.04) 100%); }
}

/* Scanlines film effect */
.hero-face-scan {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: repeating-linear-gradient(
    0deg,
    rgba(0,0,0,0.04) 0px, rgba(0,0,0,0.04) 1px,
    transparent 1px, transparent 4px
  );
}

/* Gradient mask — blends face into black on left & top/bottom */
.hero-face-fade {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background:
    linear-gradient(to right, #000 0%, rgba(0,0,0,0.5) 35%, transparent 65%),
    linear-gradient(to bottom, #000 0%, transparent 12%, transparent 85%, #000 100%);
}

/* Text content — sits on left, above the face */
.hero-content {
  position: relative;
  z-index: 3;
  padding: 0 3rem 0 3rem;
  max-width: 640px;
}
.hero-label {
  display: block;
  font-size: 0.75rem;
  letter-spacing: 0.3em;
  color: rgba(255,255,255,0.4);
  margin-bottom: 1.8rem;
  text-transform: uppercase;
}
.hero-title {
  font-size: clamp(3.5rem, 9vw, 8.5rem);
  font-weight: 800;
  line-height: 0.93;
  letter-spacing: -0.04em;
  margin-bottom: 1.5rem;
  will-change: transform;
}
.hero-title em {
  font-style: italic;
  font-weight: 300;
  color: rgba(255,255,255,0.45);
}
.hero-sub {
  font-size: clamp(0.88rem, 1.4vw, 1.05rem);
  color: rgba(255,255,255,0.5);
  letter-spacing: 0.05em;
  line-height: 1.7;
  margin-bottom: 2.2rem;
  will-change: transform, opacity;
}
.hero-links {
  display: flex;
  gap: 1rem;
}
.hero-link {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.6rem 1.3rem;
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 100px;
  color: #fff;
  text-decoration: none;
  font-size: 0.76rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  transition: background 0.3s, border-color 0.3s, transform 0.3s;
}
.hero-link svg { width: 15px; height: 15px; flex-shrink: 0; }
.hero-link:hover {
  background: rgba(255,255,255,0.1);
  border-color: rgba(255,255,255,0.5);
  transform: translateY(-2px);
}

.scroll-hint {
  position: absolute;
  bottom: 3rem; left: 3rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.8rem;
  z-index: 3;
}
.scroll-hint span { font-size: 0.68rem; letter-spacing: 0.3em; color: rgba(255,255,255,0.35); }
.scroll-line {
  width: 1px; height: 50px;
  background: linear-gradient(180deg, rgba(255,255,255,0.5), transparent);
  animation: scrollPulse 2.5s ease-in-out infinite;
}
@keyframes scrollPulse {
  0%,100% { transform: scaleY(1); opacity: 1; }
  50%     { transform: scaleY(0.4); opacity: 0.3; }
}

/* ===== Section commons ===== */
.section-label {
  display: block;
  font-size: 0.72rem;
  letter-spacing: 0.35em;
  color: rgba(255,255,255,0.3);
  text-transform: uppercase;
  margin-bottom: 2rem;
}
.section-title {
  font-size: clamp(2.2rem, 5.5vw, 5rem);
  font-weight: 800;
  line-height: 1;
  letter-spacing: -0.03em;
  margin-bottom: 3rem;
}
.section-title em {
  font-style: italic;
  font-weight: 300;
  color: rgba(255,255,255,0.4);
}

/* ===== Featured ===== */
.featured {
  position: relative;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 6rem 2rem 8rem;
}

/* ===== About ===== */
.about {
  position: relative;
  z-index: 2;
  padding: 8rem 3rem 6rem;
  max-width: 1200px;
  margin: 0 auto;
}
.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6rem;
  align-items: start;
}
.about-body {
  font-size: clamp(0.92rem, 1.25vw, 1.02rem);
  color: rgba(255,255,255,0.58);
  line-height: 1.8;
  margin-bottom: 1.4rem;
}
.about-stats {
  display: flex;
  gap: 3rem;
  margin-top: 2.5rem;
  padding-top: 2rem;
  border-top: 1px solid rgba(255,255,255,0.08);
}
.stat-num {
  display: block;
  font-size: 2.4rem;
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1;
  margin-bottom: 0.3rem;
  background: linear-gradient(135deg, #fff, rgba(255,255,255,0.6));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
.stat-label {
  font-size: 0.68rem;
  letter-spacing: 0.15em;
  color: rgba(255,255,255,0.35);
  text-transform: uppercase;
}
.contact-head {
  font-size: 0.72rem;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.35);
  margin-bottom: 1.5rem;
}
.contact-list { list-style: none; display: flex; flex-direction: column; gap: 1rem; }
.contact-list li {
  display: flex;
  align-items: center;
  gap: 0.9rem;
  font-size: 0.88rem;
  color: rgba(255,255,255,0.72);
}
.contact-icon { font-size: 0.82rem; color: rgba(255,255,255,0.28); width: 20px; flex-shrink: 0; }
.contact-list a {
  color: rgba(255,255,255,0.72);
  text-decoration: none;
  border-bottom: 1px solid rgba(255,255,255,0.12);
  padding-bottom: 1px;
  transition: color 0.3s, border-color 0.3s;
}
.contact-list a:hover { color: #fff; border-color: rgba(255,255,255,0.5); }

/* ===== Skills ===== */
.skills-section {
  position: relative;
  z-index: 2;
  padding: 4rem 3rem 7rem;
  max-width: 1200px;
  margin: 0 auto;
}
.skills-grid { display: flex; flex-direction: column; gap: 2rem; }
.skill-group { display: flex; align-items: flex-start; gap: 2rem; }
.skill-cat {
  font-size: 0.68rem;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: rgba(255,255,255,0.3);
  min-width: 90px;
  padding-top: 6px;
  flex-shrink: 0;
}
.skill-tags { display: flex; flex-wrap: wrap; gap: 0.55rem; }
.skill-tag {
  padding: 0.38rem 0.95rem;
  border: 1px solid rgba(255,255,255,0.13);
  border-radius: 100px;
  font-size: 0.8rem;
  letter-spacing: 0.06em;
  color: rgba(255,255,255,0.78);
  transition: background 0.25s, border-color 0.25s, color 0.25s, transform 0.25s;
}
.skill-tag:hover {
  background: rgba(255,255,255,0.09);
  border-color: rgba(255,255,255,0.4);
  color: #fff;
  transform: translateY(-2px);
}

/* ===== Experience ===== */
.exp-section {
  position: relative;
  z-index: 2;
  padding: 4rem 3rem 8rem;
  max-width: 1200px;
  margin: 0 auto;
}
.exp-list { display: flex; flex-direction: column; }
.exp-item {
  display: grid;
  grid-template-columns: 200px 1fr;
  gap: 3rem;
  padding: 2.5rem 0;
  border-top: 1px solid rgba(255,255,255,0.07);
  transition: border-color 0.3s;
}
.exp-item:last-child { border-bottom: 1px solid rgba(255,255,255,0.07); }
.exp-item:hover { border-color: rgba(255,255,255,0.18); }
.exp-meta { display: flex; flex-direction: column; gap: 0.8rem; }
.exp-period {
  font-size: 0.7rem;
  letter-spacing: 0.15em;
  color: rgba(255,255,255,0.32);
  text-transform: uppercase;
}
.exp-line { width: 36px; height: 1px; background: rgba(255,255,255,0.13); }
.exp-role { font-size: 1.12rem; font-weight: 700; letter-spacing: -0.01em; margin-bottom: 0.3rem; }
.exp-company { display: block; font-size: 0.78rem; color: rgba(255,255,255,0.38); letter-spacing: 0.07em; margin-bottom: 1.1rem; }
.exp-highlights { list-style: none; display: flex; flex-direction: column; gap: 0.5rem; }
.exp-highlights li {
  font-size: 0.86rem;
  color: rgba(255,255,255,0.58);
  line-height: 1.55;
  padding-left: 1.2rem;
  position: relative;
}
.exp-highlights li::before { content: '—'; position: absolute; left: 0; color: rgba(255,255,255,0.22); }

/* ===== Gallery ===== */
.gallery {
  position: relative;
  padding: 8rem 2rem 12rem;
  display: flex;
  flex-direction: column;
  gap: 12rem;
  z-index: 2;
  perspective: 2000px;
}

/* ===== Footer ===== */
.footer {
  position: relative;
  padding: 8rem 3rem 3rem;
  z-index: 2;
}
.footer-big {
  font-size: clamp(4rem, 16vw, 13rem);
  font-weight: 800;
  line-height: 0.9;
  letter-spacing: -0.05em;
  color: #fff;
  margin-bottom: 3rem;
}
.footer-links { display: flex; gap: 1rem; margin-bottom: 3rem; flex-wrap: wrap; }
.footer-link {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.7rem 1.5rem;
  border: 1px solid rgba(255,255,255,0.18);
  border-radius: 100px;
  color: #fff;
  text-decoration: none;
  font-size: 0.8rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  transition: background 0.3s, border-color 0.3s, transform 0.3s;
}
.footer-link svg { width: 16px; height: 16px; flex-shrink: 0; }
.footer-link:hover {
  background: rgba(255,255,255,0.09);
  border-color: rgba(255,255,255,0.5);
  transform: translateY(-2px);
}
.footer-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 1px solid rgba(255,255,255,0.08);
  padding-top: 2rem;
  font-size: 0.8rem;
  letter-spacing: 0.05em;
  color: rgba(255,255,255,0.3);
}

/* ===== Responsive ===== */
@media (max-width: 900px) {
  .hero-face { width: 70%; opacity: 0.6; }
  .hero-content { padding: 0 1.5rem; }
}
@media (max-width: 640px) {
  .header { padding: 1.2rem 1.5rem; }
  .nav { gap: 1.2rem; }
  .nav a { font-size: 0.68rem; }
  .hero-face { width: 100%; opacity: 0.35; }
  .hero-content { padding: 0 1.5rem; max-width: 100%; }
  .hero-title { font-size: clamp(3rem, 14vw, 5rem); }
  .about { padding: 5rem 1.5rem 4rem; }
  .about-grid { grid-template-columns: 1fr; gap: 3rem; }
  .about-stats { gap: 2rem; }
  .skills-section, .exp-section { padding-left: 1.5rem; padding-right: 1.5rem; }
  .skill-group { flex-direction: column; gap: 0.8rem; }
  .exp-item { grid-template-columns: 1fr; gap: 0.8rem; }
  .footer { padding: 4rem 1.5rem 2rem; }
  .footer-meta { flex-direction: column; gap: 0.8rem; text-align: center; }
}
</style>
