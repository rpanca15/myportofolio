<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const scrollTo = (href) => {
  document.querySelector(href)?.scrollIntoView({ behavior: 'smooth' })
}

// Typewriter effect
const roles = ['Full-Stack Developer', 'Back-End Engineer', 'Vue.js Enthusiast', 'Laravel Craftsman']
const displayedRole = ref('')
const roleIndex = ref(0)
const charIndex = ref(0)
const isDeleting = ref(false)
const showCursor = ref(true)

let typeTimer = null
let cursorTimer = null

const typeWriter = () => {
  const current = roles[roleIndex.value]
  if (!isDeleting.value) {
    displayedRole.value = current.slice(0, charIndex.value + 1)
    charIndex.value++
    if (charIndex.value === current.length) {
      isDeleting.value = true
      typeTimer = setTimeout(typeWriter, 1800)
      return
    }
  } else {
    displayedRole.value = current.slice(0, charIndex.value - 1)
    charIndex.value--
    if (charIndex.value === 0) {
      isDeleting.value = false
      roleIndex.value = (roleIndex.value + 1) % roles.length
    }
  }
  typeTimer = setTimeout(typeWriter, isDeleting.value ? 50 : 90)
}

// Stats counter
const stats = ref([
  { label: 'Projects Built', target: 10, current: 0, suffix: '+' },
  { label: 'Internships', target: 2, current: 0, suffix: '' },
  { label: 'Tech Stack', target: 20, current: 0, suffix: '+' },
])

const animateCounter = (stat) => {
  const step = stat.target / 40
  const timer = setInterval(() => {
    stat.current = Math.min(stat.current + Math.ceil(step), stat.target)
    if (stat.current >= stat.target) clearInterval(timer)
  }, 30)
}

// CTA ripple
const primaryRipples = ref([])
const secondaryRipples = ref([])

const triggerRipple = (e, type) => {
  const btn = e.currentTarget
  const rect = btn.getBoundingClientRect()
  const x = ((e.clientX - rect.left) / rect.width) * 100
  const y = ((e.clientY - rect.top) / rect.height) * 100
  const id = Date.now()
  const rippleList = type === 'primary' ? primaryRipples : secondaryRipples
  rippleList.value.push({ id, x, y })
  setTimeout(() => {
    const idx = rippleList.value.findIndex(r => r.id === id)
    if (idx !== -1) rippleList.value.splice(idx, 1)
  }, 600)
}

// Cursor particle effect — disabled on touch devices
const canvasRef = ref(null)
let animFrame = null
let particles = []
let mouse = { x: -999, y: -999 }
let isTouchDevice = false

const initParticles = () => {
  isTouchDevice = window.matchMedia('(pointer: coarse)').matches
  if (isTouchDevice) return

  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')

  const resize = () => {
    canvas.width = window.innerWidth
    canvas.height = window.innerHeight
  }
  resize()
  window.addEventListener('resize', resize)

  const onMove = (e) => {
    mouse.x = e.clientX
    mouse.y = e.clientY
    const count = Math.random() < 0.5 ? 1 : 2
    for (let i = 0; i < count; i++) {
      const angle = Math.random() * Math.PI * 2
      const speed = 0.3 + Math.random() * 0.7
      particles.push({
        x: mouse.x + (Math.random() - 0.5) * 6,
        y: mouse.y + (Math.random() - 0.5) * 6,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed - 0.4,
        life: 1,
        decay: 0.018 + Math.random() * 0.014,
        size: 1.2 + Math.random() * 1.4,
        hue: Math.random() < 0.7 ? 160 : 230,
        sat: 70 + Math.random() * 30,
        light: 55 + Math.random() * 20,
      })
    }
  }
  window.addEventListener('mousemove', onMove)

  const idleSpawn = setInterval(() => {
    if (mouse.x < 0) return
    particles.push({
      x: mouse.x + (Math.random() - 0.5) * 10,
      y: mouse.y + (Math.random() - 0.5) * 10,
      vx: (Math.random() - 0.5) * 0.4,
      vy: -0.2 - Math.random() * 0.3,
      life: 0.6 + Math.random() * 0.3,
      decay: 0.010 + Math.random() * 0.008,
      size: 0.8 + Math.random() * 1.0,
      hue: 160,
      sat: 60,
      light: 60,
    })
  }, 120)

  const render = () => {
    ctx.clearRect(0, 0, canvas.width, canvas.height)
    particles = particles.filter(p => p.life > 0)
    for (const p of particles) {
      p.x += p.vx
      p.y += p.vy
      p.vy += 0.012
      p.vx *= 0.98
      p.life -= p.decay

      const alpha = Math.max(0, p.life)
      ctx.globalAlpha = alpha * 0.7
      ctx.fillStyle = `hsl(${p.hue}, ${p.sat}%, ${p.light}%)`
      ctx.beginPath()
      ctx.arc(p.x, p.y, p.size * alpha, 0, Math.PI * 2)
      ctx.fill()
    }
    ctx.globalAlpha = 1
    animFrame = requestAnimationFrame(render)
  }
  render()

  return () => {
    window.removeEventListener('resize', resize)
    window.removeEventListener('mousemove', onMove)
    clearInterval(idleSpawn)
  }
}

let cleanupParticles = null

onMounted(() => {
  typeTimer = setTimeout(typeWriter, 600)
  cursorTimer = setInterval(() => { showCursor.value = !showCursor.value }, 530)
  stats.value.forEach((s, i) => setTimeout(() => animateCounter(s), 800 + i * 200))
  cleanupParticles = initParticles()
})

onUnmounted(() => {
  clearTimeout(typeTimer)
  clearInterval(cursorTimer)
  if (animFrame) cancelAnimationFrame(animFrame)
  if (cleanupParticles) cleanupParticles()
})
</script>

<template>
  <section id="hero" class="min-h-screen flex items-center bg-zinc-950 relative overflow-hidden">
    <!-- Cursor particle canvas -->
    <canvas
      ref="canvasRef"
      class="fixed inset-0 pointer-events-none z-[9999] hidden md:block"
      style="mix-blend-mode: screen;"
    ></canvas>

    <!-- Grid background -->
    <div class="absolute inset-0 bg-[linear-gradient(to_right,#1f1f1f_1px,transparent_1px),linear-gradient(to_bottom,#1f1f1f_1px,transparent_1px)] bg-[size:4rem_4rem] opacity-40"></div>

    <!-- Animated gradient aurora — 3 layers rotating slowly -->
    <div class="absolute -top-24 -left-24 w-[700px] h-[700px] bg-emerald-500/10 rounded-full blur-3xl animate-aurora-a"></div>
    <div class="absolute top-1/3 right-[-10%] w-[500px] h-[500px] bg-indigo-500/[0.06] rounded-full blur-3xl animate-aurora-b"></div>
    <div class="absolute bottom-0 right-[10%] w-96 h-96 bg-emerald-500/5 rounded-full blur-3xl animate-aurora-c"></div>

    <!-- Floating orbs -->
    <div class="absolute top-1/3 right-[15%] w-3 h-3 rounded-full bg-emerald-400/60 blur-sm animate-float-orb" style="animation-duration:3.2s"></div>
    <div class="absolute top-2/3 right-[30%] w-2 h-2 rounded-full bg-indigo-400/40 blur-sm animate-float-orb" style="animation-duration:4.5s;animation-delay:1.2s"></div>
    <div class="absolute top-1/2 left-[8%] w-1.5 h-1.5 rounded-full bg-emerald-300/30 blur-sm animate-float-orb" style="animation-duration:5.5s;animation-delay:2s"></div>

    <div class="max-w-5xl mx-auto px-6 pt-24 pb-16 relative z-10 w-full">
      <!-- Eyebrow with typewriter -->
      <div class="inline-flex items-center gap-2 bg-emerald-500/10 border border-emerald-500/30 rounded-full px-3.5 py-1.5 mb-8 hero-eyebrow">
        <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
        <span class="text-emerald-400 text-xs font-medium font-mono">
          {{ displayedRole }}<span :class="showCursor ? 'opacity-100' : 'opacity-0'" class="transition-opacity duration-100">|</span>
        </span>
      </div>

      <h1 class="text-5xl md:text-7xl font-bold text-white leading-tight tracking-tight mb-2 hero-name">
        Ridwan Panca
      </h1>
      <h1 class="text-5xl md:text-7xl font-bold leading-tight tracking-tight mb-8 bg-gradient-to-r from-emerald-400 via-emerald-300 to-indigo-400 bg-clip-text text-transparent hero-name-2">
        Putra Pamungkas
      </h1>

      <p class="text-zinc-400 text-lg max-w-xl leading-relaxed mb-10 hero-desc">
        Mahasiswa D3 Teknik Informatika UNS yang membangun sistem web yang bersih,
        fungsional, dan scalable — dari back-end hingga antarmuka.
      </p>

      <!-- CTA Buttons -->
      <div class="flex flex-wrap gap-4 mb-16 hero-cta">
        <button
          @click="(e) => { triggerRipple(e, 'primary'); scrollTo('#projects') }"
          class="group px-6 py-3 bg-emerald-400 text-zinc-950 text-sm font-semibold rounded-lg hover:bg-emerald-300 transition-all duration-200 flex items-center gap-2 relative overflow-hidden hover:shadow-[0_0_24px_rgba(52,211,153,0.4)] hover:-translate-y-0.5"
        >
          <span
            v-for="r in primaryRipples"
            :key="r.id"
            class="absolute rounded-full bg-white/30 animate-ripple pointer-events-none"
            :style="{ left: r.x + '%', top: r.y + '%' }"
          ></span>
          Lihat Project
          <svg class="w-4 h-4 group-hover:translate-x-1 transition-transform duration-200" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
          </svg>
        </button>
        <button
          @click="(e) => { triggerRipple(e, 'secondary'); scrollTo('#contact') }"
          class="px-6 py-3 border border-zinc-700 text-white text-sm font-semibold rounded-lg hover:border-emerald-400 hover:text-emerald-400 transition-all duration-200 relative overflow-hidden group hover:-translate-y-0.5"
        >
          <span
            v-for="r in secondaryRipples"
            :key="r.id"
            class="absolute rounded-full bg-emerald-400/10 animate-ripple pointer-events-none"
            :style="{ left: r.x + '%', top: r.y + '%' }"
          ></span>
          Hubungi Saya
        </button>
      </div>

      <!-- Stats row -->
      <div class="flex flex-wrap gap-8 pt-8 border-t border-zinc-800/60 hero-stats">
        <div
          v-for="stat in stats"
          :key="stat.label"
          class="text-left group cursor-default"
        >
          <p class="text-2xl font-bold text-white tabular-nums transition-colors duration-200 group-hover:text-emerald-400">
            {{ stat.current }}{{ stat.suffix }}
          </p>
          <p class="text-xs text-zinc-500 mt-0.5 transition-colors duration-200 group-hover:text-zinc-400">{{ stat.label }}</p>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 text-zinc-600 text-xs select-none">
      <span class="tracking-widest text-[10px] font-mono">SCROLL</span>
      <div class="w-5 h-8 border border-zinc-700 rounded-full flex justify-center pt-1.5">
        <div class="w-0.5 h-2 bg-emerald-400/60 rounded-full animate-scroll-dot"></div>
      </div>
    </div>
  </section>
</template>

<style scoped>
@keyframes ripple {
  from { width: 0; height: 0; opacity: 1; transform: translate(-50%, -50%); }
  to   { width: 200px; height: 200px; opacity: 0; transform: translate(-50%, -50%); }
}
.animate-ripple {
  animation: ripple 0.6s ease-out forwards;
}

@keyframes scroll-dot {
  0%, 100% { transform: translateY(0); opacity: 1; }
  80% { transform: translateY(10px); opacity: 0; }
}
.animate-scroll-dot {
  animation: scroll-dot 1.8s ease-in-out infinite;
}

/* Aurora orbs */
@keyframes aurora-a {
  0%, 100% { transform: translate(0,0) scale(1); opacity: 0.8; }
  33% { transform: translate(40px,-30px) scale(1.15); opacity: 1; }
  66% { transform: translate(-20px,20px) scale(0.92); opacity: 0.7; }
}
@keyframes aurora-b {
  0%, 100% { transform: translate(0,0) scale(1); }
  50% { transform: translate(-30px,40px) scale(1.1); }
}
@keyframes aurora-c {
  0%, 100% { transform: translate(0,0); opacity: 0.5; }
  50% { transform: translate(20px,-15px); opacity: 0.8; }
}
.animate-aurora-a { animation: aurora-a 16s ease-in-out infinite; }
.animate-aurora-b { animation: aurora-b 12s ease-in-out infinite; }
.animate-aurora-c { animation: aurora-c 9s ease-in-out infinite; }

/* Floating orbs */
@keyframes float-orb {
  0%, 100% { transform: translateY(0) scale(1); opacity: 0.6; }
  50% { transform: translateY(-16px) scale(1.2); opacity: 1; }
}
.animate-float-orb { animation: float-orb ease-in-out infinite; }

/* Entrance animations */
.hero-eyebrow { animation: fade-up 0.6s 0.1s both; }
.hero-name    { animation: fade-up 0.6s 0.2s both; }
.hero-name-2  { animation: fade-up 0.6s 0.3s both; }
.hero-desc    { animation: fade-up 0.6s 0.4s both; }
.hero-cta     { animation: fade-up 0.6s 0.5s both; }
.hero-stats   { animation: fade-up 0.6s 0.65s both; }

@keyframes fade-up {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  .animate-aurora-a, .animate-aurora-b, .animate-aurora-c,
  .animate-float-orb, .hero-eyebrow, .hero-name, .hero-name-2,
  .hero-desc, .hero-cta, .hero-stats {
    animation: none;
    opacity: 1;
    transform: none;
  }
}
</style>