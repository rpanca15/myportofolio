<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { GraduationCap, Zap, MapPin, Briefcase } from 'lucide-vue-next'
import { Laptop } from 'lucide-vue-next'

const meta = [
  { label: 'Pendidikan', value: 'D3 Teknik Informatika, UNS', icon: GraduationCap },
  { label: 'Fokus', value: 'Full-Stack Web Development', icon: Zap },
  { label: 'Lokasi', value: 'Surakarta, Jawa Tengah', icon: MapPin },
  { label: 'Status', value: 'Open to Opportunities', icon: Briefcase },
]

// Intersection observer for entrance animation
const sectionRef = ref(null)
const visible = ref(false)
let observer = null

onMounted(() => {
  observer = new IntersectionObserver(
    ([entry]) => { if (entry.isIntersecting) visible.value = true },
    { threshold: 0.15 }
  )
  if (sectionRef.value) observer.observe(sectionRef.value)
})
onUnmounted(() => observer?.disconnect())

// Photo card tilt effect
const cardRef = ref(null)
const tiltX = ref(0)
const tiltY = ref(0)
const isHovering = ref(false)

const onCardMouseMove = (e) => {
  const card = cardRef.value
  if (!card) return
  const rect = card.getBoundingClientRect()
  const cx = rect.left + rect.width / 2
  const cy = rect.top + rect.height / 2
  tiltX.value = ((e.clientY - cy) / (rect.height / 2)) * 5
  tiltY.value = -((e.clientX - cx) / (rect.width / 2)) * 5
}

const onCardMouseLeave = () => {
  isHovering.value = false
  tiltX.value = 0
  tiltY.value = 0
}

// Meta card hover tilt — one plain ref per card, no nested reactive array
const metaHovering = ref([false, false, false, false])
const metaRot = ref(meta.map(() => ({ x: 0, y: 0 })))

const onMetaMove = (e, i) => {
  const rect = e.currentTarget.getBoundingClientRect()
  const cx = rect.left + rect.width / 2
  const cy = rect.top + rect.height / 2
  metaRot.value[i] = {
    x: ((e.clientY - cy) / (rect.height / 2)) * 6,
    y: -((e.clientX - cx) / (rect.width / 2)) * 6,
  }
}
const onMetaEnter = (i) => { metaHovering.value[i] = true }
const onMetaLeave = (i) => {
  metaHovering.value[i] = false
  metaRot.value[i] = { x: 0, y: 0 }
}

// Returns a plain style object — no string interpolation in template
const metaStyle = (i) => {
  const base = {
    transitionDelay: `${300 + i * 80}ms`,
    transitionProperty: 'opacity, transform, border-color, background-color, box-shadow',
  }
  if (!metaHovering.value[i]) return base
  return {
    ...base,
    transform: `rotateX(${metaRot.value[i].x}deg) rotateY(${metaRot.value[i].y}deg) translateY(-2px) scale(1.02)`,
    borderColor: 'rgba(52,211,153,0.25)',
    backgroundColor: 'rgba(52,211,153,0.04)',
    boxShadow: '0 8px 20px rgba(0,0,0,0.3)',
  }
}
</script>

<template>
  <section id="about" class="py-28 relative overflow-hidden">
    <!-- Background: slightly warmer, distinct from hero's zinc-950 -->
    <div class="absolute inset-0 bg-zinc-900"></div>
    <!-- Subtle noise mesh with warm tint -->
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_60%_80%_at_0%_50%,rgba(52,211,153,0.04),transparent)]"></div>
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_40%_40%_at_100%_20%,rgba(99,102,241,0.04),transparent)]"></div>
    <!-- Faint horizontal scan lines -->
    <div class="absolute inset-0 bg-[repeating-linear-gradient(0deg,transparent,transparent_47px,rgba(255,255,255,0.012)_48px)] pointer-events-none"></div>
    <!-- Floating orb -->
    <div class="absolute top-1/2 right-[5%] w-[300px] h-[300px] bg-emerald-500/[0.035] rounded-full blur-3xl pointer-events-none animate-float-slow"></div>

    <div class="max-w-5xl mx-auto px-6 relative z-10" ref="sectionRef">
      <p class="font-mono text-emerald-400 text-xs tracking-widest mb-3">01 — About</p>
      <h2 class="text-3xl md:text-4xl font-bold text-white mb-16 relative inline-block group">
        Siapa Saya
        <span class="absolute -bottom-1 left-0 h-px bg-emerald-400/60 w-0 group-hover:w-full transition-all duration-500 ease-out"></span>
      </h2>

      <div class="grid md:grid-cols-5 gap-16 items-start">
        <!-- Photo with tilt -->
        <div
          class="md:col-span-2 transition-all duration-700"
          :class="visible ? 'opacity-100 translate-x-0' : 'opacity-0 -translate-x-8'"
        >
          <div
            ref="cardRef"
            class="relative group w-full max-w-xs mx-auto md:mx-0 cursor-pointer"
            style="perspective: 800px;"
            @mousemove="(e) => { isHovering = true; onCardMouseMove(e) }"
            @mouseleave="onCardMouseLeave"
          >
            <div
              class="transition-transform duration-200 ease-out"
              :style="isHovering ? `transform: rotateX(${tiltX}deg) rotateY(${tiltY}deg) scale(1.02)` : 'transform: rotateX(0) rotateY(0) scale(1)'"
            >
              <div class="aspect-square bg-zinc-800 rounded-xl border border-zinc-700 flex items-end justify-center overflow-hidden">
                <div class="absolute inset-0 rounded-xl bg-gradient-to-tr from-transparent via-white/0 to-emerald-400/0 group-hover:to-emerald-400/5 transition-all duration-400 pointer-events-none z-10"></div>
                <img src="/profil.jpeg" alt="Profile" class="w-full h-full object-cover object-[center_15%] z-0" />
              </div>
              <div class="absolute -bottom-3 -right-3 w-12 h-12 rounded-full bg-emerald-500/10 border border-emerald-500/30 flex items-center justify-center text-xl z-20 transition-transform duration-200 group-hover:scale-110 group-hover:rotate-12">
                <Laptop class="w-5 h-5 text-emerald-400" />
              </div>
              <div class="absolute -bottom-3 -right-3 w-full h-full border-2 border-emerald-400/20 rounded-xl -z-10 transition-transform duration-300 group-hover:translate-x-2 group-hover:translate-y-2"></div>
              <div class="absolute -top-3 -left-3 bg-zinc-900 border border-zinc-700 rounded-lg px-3 py-1.5 flex items-center gap-2 shadow-lg z-20 transition-all duration-200 group-hover:border-emerald-500/30">
                <span class="text-xs text-emerald-400 font-mono font-semibold">Available</span>
                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
              </div>
            </div>
          </div>
        </div>

        <!-- Text -->
        <div
          class="md:col-span-3 space-y-5 text-zinc-400 leading-relaxed transition-all duration-700 delay-150"
          :class="visible ? 'opacity-100 translate-x-0' : 'opacity-0 translate-x-8'"
        >
          <p>
            Saya adalah mahasiswa <span class="text-white font-semibold">D3 Teknik Informatika Universitas Sebelas Maret (UNS)</span>
            dengan fokus pada pengembangan aplikasi web sebagai <span class="text-white font-semibold">Full-Stack Developer</span>.
            Saya memiliki pengalaman dalam merancang, membangun, dan menerapkan sistem informasi berbasis web dari tahap awal hingga produksi.
          </p>
          <p>
            Pengalaman magang di dua instansi berbeda — sektor pemerintahan dan industri manufaktur-teknologi —
            membentuk kemampuan saya dalam bekerja di lingkungan profesional dengan kebutuhan yang kompleks dan beragam.
          </p>
          <p>
            Di luar akademik, saya aktif sebagai <span class="text-white font-semibold">Staff Divisi Pengembangan Organisasi di UKM Catur UNS</span>,
            yang melatih kemampuan saya dalam kolaborasi tim dan manajemen organisasi.
          </p>

          <!-- Meta grid with tilt micro-interaction -->
          <div class="grid grid-cols-2 gap-3 mt-6 pt-6 border-t border-zinc-800">
            <div
              v-for="(item, i) in meta"
              :key="item.label"
              class="meta-card group flex items-start gap-3 p-3 rounded-lg border border-zinc-800 bg-zinc-900/50 cursor-default"
              :class="visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-3'"
              :style="metaStyle(i)"
              @mousemove="onMetaMove($event, i)"
              @mouseenter="onMetaEnter(i)"
              @mouseleave="onMetaLeave(i)"
            >
              <component
                :is="item.icon"
                class="w-4 h-4 mt-0.5 flex-shrink-0 text-emerald-400 transition-transform duration-200"
                :class="metaHovering[i] ? 'scale-125 rotate-6' : ''"
              />
              <div>
                <p class="text-xs text-zinc-600 uppercase tracking-wider mb-0.5">{{ item.label }}</p>
                <p class="text-sm font-medium text-white">{{ item.value }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.meta-card {
  transition: transform 0.18s cubic-bezier(0.23,1,0.32,1),
              border-color 0.18s ease,
              background-color 0.18s ease,
              box-shadow 0.18s ease,
              opacity 0.5s ease;
  transform-style: preserve-3d;
  perspective: 600px;
}

@keyframes float-slow {
  0%, 100% { transform: translateY(0) scale(1); }
  50% { transform: translateY(-20px) scale(1.05); }
}
.animate-float-slow {
  animation: float-slow 8s ease-in-out infinite;
}

@media (prefers-reduced-motion: reduce) {
  .animate-float-slow { animation: none; }
  .meta-card { transform: none !important; }
}
</style>