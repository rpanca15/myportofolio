<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

// Verified slugs from simpleicons.org — 404 ones replaced:
// nuxtdotjs → nuxtdotjs (slug correct but icon may not exist; use "nuxt" instead)
// css3 → css (Simple Icons uses "css" not "css3")
// openjfx → removed (no icon), fallback to text badge
const techIconMap = {
  'Vue.js':       { icon: 'https://cdn.simpleicons.org/vuedotjs/41B883',    label: 'Vue.js' },
  'Nuxt.js':      { icon: 'https://cdn.simpleicons.org/nuxt/00DC82',        label: 'Nuxt.js' },
  'React.js':     { icon: 'https://cdn.simpleicons.org/react/61DAFB',       label: 'React.js' },
  'Node.js':      { icon: 'https://cdn.simpleicons.org/nodedotjs/339933',   label: 'Node.js' },
  'Express.js':   { icon: 'https://cdn.simpleicons.org/express/FFFFFF',     label: 'Express.js' },
  'Laravel':      { icon: 'https://cdn.simpleicons.org/laravel/FF2D20',     label: 'Laravel' },
  'Livewire':     { icon: 'https://cdn.simpleicons.org/livewire/FB70A9',    label: 'Livewire' },
  'Filament':     { icon: 'https://cdn.simpleicons.org/filament/FDAE4B',    label: 'Filament' },
  'Inertia.js':   { icon: 'https://cdn.simpleicons.org/inertia/9553E9',     label: 'Inertia.js' },
  'Tailwind CSS': { icon: 'https://cdn.simpleicons.org/tailwindcss/06B6D4', label: 'Tailwind' },
  'Tailwind':     { icon: 'https://cdn.simpleicons.org/tailwindcss/06B6D4', label: 'Tailwind' },
  'PostgreSQL':   { icon: 'https://cdn.simpleicons.org/postgresql/4169E1',  label: 'PostgreSQL' },
  'MySQL':        { icon: 'https://cdn.simpleicons.org/mysql/4479A1',       label: 'MySQL' },
  'Docker':       { icon: 'https://cdn.simpleicons.org/docker/2496ED',      label: 'Docker' },
  'Vite':         { icon: 'https://cdn.simpleicons.org/vite/646CFF',        label: 'Vite' },
}

const projects = [
  {
    title: 'OSW System',
    description: 'Sistem informasi modul Perencanaan dan Pengendalian Produksi berbasis web yang mengintegrasikan manajemen BOM, perencanaan kapasitas, penjadwalan produksi, eksekusi Work Order, dan analitik. Mendukung alur persetujuan hierarkis PPIC dengan RBAC dan arsitektur client-server dua lapis.',
    tech: ['Vue.js', 'Nuxt.js', 'Node.js', 'Express.js', 'PostgreSQL', 'Docker', 'Tailwind'],
    repo: null,
    demo: null,
    featured: true,
  },
  {
    title: 'Buketku.id',
    description: 'Platform e-commerce untuk penjualan buket bunga custom dengan fitur keranjang belanja, checkout multi-metode pembayaran, serta panel admin terpisah untuk pengelolaan produk dan transaksi.',
    tech: ['Laravel', 'Tailwind CSS', 'MySQL'],
    repo: null,
    demo: 'https://buketku.id',
    featured: true,
  },
  {
    title: 'Serangkaian & SerangkaianBooks',
    description: 'Platform dua-domain: Serangkaian memungkinkan dosen mengunggah jurnal penelitian untuk dikonversi menjadi buku, e-book, atau video (dengan alur step & pembayaran). SerangkaianBooks menjual hasil konversi dengan sistem monetisasi bagi hasil per penjualan.',
    tech: ['Laravel', 'Livewire', 'Filament', 'Tailwind CSS'],
    repo: null,
    demo: 'https://serangkaian.com',
    featured: false,
  },
]

// Scroll reveal
const sectionRef = ref(null)
const visibleItems = ref(new Set())
let observer = null

// Card tilt — flat separate refs instead of reactive array of objects
const cardHovering = ref([false, false, false])
const cardRot = ref(projects.map(() => ({ x: 0, y: 0 })))

const onCardMove = (e, i) => {
  const rect = e.currentTarget.getBoundingClientRect()
  const cx = rect.left + rect.width / 2
  const cy = rect.top + rect.height / 2
  cardRot.value[i] = {
    x: ((e.clientY - cy) / (rect.height / 2)) * 3,
    y: -((e.clientX - cx) / (rect.width / 2)) * 3,
  }
}
const onCardEnter = (i) => { cardHovering.value[i] = true }
const onCardLeave = (i) => {
  cardHovering.value[i] = false
  cardRot.value[i] = { x: 0, y: 0 }
}

// Returns plain style object — no string template literals in template
const cardStyle = (i) => {
  if (!cardHovering.value[i]) {
    return {
      transitionDelay: `${i * 90}ms`,
      perspective: '1000px',
    }
  }
  const r = cardRot.value[i]
  return {
    transitionDelay: `${i * 90}ms`,
    perspective: '1000px',
    transform: `rotateX(${r.x}deg) rotateY(${r.y}deg) translateY(-3px)`,
    boxShadow: '0 20px 60px rgba(0,0,0,0.4), 0 0 30px rgba(52,211,153,0.06)',
    borderColor: 'rgba(52,211,153,0.25)',
  }
}

// Hovered tech icon
const hoveredTech = ref(null)

onMounted(() => {
  const items = sectionRef.value?.querySelectorAll('[data-project]')
  observer = new IntersectionObserver(
    (entries) => entries.forEach(e => { if (e.isIntersecting) visibleItems.value.add(e.target.dataset.project) }),
    { threshold: 0.08, rootMargin: '0px 0px -30px 0px' }
  )
  items?.forEach(el => observer.observe(el))
})
onUnmounted(() => observer?.disconnect())
</script>

<template>
  <section id="projects" class="py-28 relative overflow-hidden">
    <div class="absolute inset-0 bg-zinc-900"></div>
    <div class="absolute inset-0 bg-[linear-gradient(135deg,rgba(52,211,153,0.03)_0%,transparent_50%,rgba(99,102,241,0.03)_100%)]"></div>
    <div class="absolute inset-0 bg-[linear-gradient(to_right,#27272a_1px,transparent_1px),linear-gradient(to_bottom,#27272a_1px,transparent_1px)] bg-[size:56px_56px] opacity-30"></div>
    <div class="absolute top-0 left-1/2 -translate-x-1/2 w-px h-32 bg-gradient-to-b from-emerald-400/30 to-transparent pointer-events-none"></div>
    <div class="absolute top-1/4 right-0 w-[500px] h-[500px] bg-emerald-500/[0.03] rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-5xl mx-auto px-6 relative z-10" ref="sectionRef">
      <p class="font-mono text-emerald-400 text-xs tracking-widest mb-3">03 — Projects</p>
      <h2 class="text-3xl md:text-4xl font-bold text-white mb-16">Proyek Pilihan</h2>

      <div class="space-y-6">
        <article
          v-for="(project, i) in projects"
          :key="project.title"
          :data-project="i"
          class="project-card group border rounded-xl p-6 md:p-8 bg-zinc-950/60 relative overflow-hidden cursor-default"
          :class="[
            project.featured ? 'border-zinc-700' : 'border-zinc-800',
            visibleItems.has(String(i)) ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-6',
          ]"
          :style="cardStyle(i)"
          @mousemove="onCardMove($event, i)"
          @mouseenter="onCardEnter(i)"
          @mouseleave="onCardLeave(i)"
        >
          <!-- Shimmer -->
          <div class="absolute inset-0 rounded-xl bg-gradient-to-br from-white/[0.02] to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-400 pointer-events-none"></div>

          <!-- Corner accent -->
          <div class="absolute top-0 right-0 w-16 h-16 overflow-hidden pointer-events-none">
            <div class="absolute top-0 right-0 w-px h-16 bg-emerald-400/0 group-hover:bg-emerald-400/40 transition-colors duration-300"></div>
            <div class="absolute top-0 right-0 h-px w-16 bg-emerald-400/0 group-hover:bg-emerald-400/40 transition-colors duration-300"></div>
          </div>

          <!-- Featured left glow bar -->
          <div
            v-if="project.featured"
            class="absolute left-0 top-6 bottom-6 w-0.5 bg-emerald-400/0 group-hover:bg-emerald-400/70 rounded-r transition-all duration-400"
          ></div>

          <div class="flex items-start justify-between gap-4 flex-wrap relative z-10">
            <div class="flex-1 min-w-0">
              <div class="flex items-center gap-3 mb-3">
                <h3 class="text-white font-semibold text-lg group-hover:text-emerald-50 transition-colors duration-200">{{ project.title }}</h3>
                <span v-if="project.featured" class="text-[10px] font-mono text-emerald-400 border border-emerald-400/40 px-2 py-0.5 rounded">
                  Featured
                </span>
              </div>
              <p class="text-zinc-400 text-sm leading-relaxed max-w-2xl mb-6 group-hover:text-zinc-300 transition-colors duration-200">{{ project.description }}</p>

              <!-- Tech icons row -->
              <div class="flex flex-wrap gap-2.5 items-center">
                <template v-for="tech in project.tech" :key="tech">
                  <!-- Icon chip if mapped -->
                  <div
                    v-if="techIconMap[tech]"
                    class="tech-icon-chip flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg border border-zinc-800 bg-zinc-900/80 cursor-default"
                    :class="hoveredTech === `${i}-${tech}` ? 'tech-icon-chip--active' : ''"
                    @mouseenter="hoveredTech = `${i}-${tech}`"
                    @mouseleave="hoveredTech = null"
                  >
                    <img
                      :src="techIconMap[tech].icon"
                      :alt="techIconMap[tech].label"
                      class="w-3.5 h-3.5 object-contain transition-all duration-200"
                      :class="hoveredTech === `${i}-${tech}` ? 'scale-125 drop-shadow-sm' : 'opacity-70'"
                      loading="lazy"
                    />
                    <span
                      class="text-[11px] font-mono transition-colors duration-150"
                      :class="hoveredTech === `${i}-${tech}` ? 'text-white' : 'text-zinc-500'"
                    >{{ techIconMap[tech].label }}</span>
                  </div>
                  <!-- Fallback text badge for unmapped tech -->
                  <span
                    v-else
                    class="text-xs font-mono text-zinc-500 bg-zinc-800 px-2.5 py-1 rounded-lg border border-zinc-700 hover:text-zinc-300 hover:bg-zinc-700 transition-all duration-150 cursor-default"
                  >{{ tech }}</span>
                </template>
              </div>
            </div>

            <!-- Links -->
            <div class="flex items-center gap-3 shrink-0">
              <a
                v-if="project.repo"
                :href="project.repo"
                target="_blank"
                rel="noopener"
                class="text-zinc-500 hover:text-white transition-all duration-200 hover:scale-110"
                title="GitHub"
              >
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/>
                </svg>
              </a>
              <a
                v-if="project.demo"
                :href="project.demo"
                target="_blank"
                rel="noopener"
                class="group/link flex items-center gap-1.5 text-xs font-mono text-zinc-500 hover:text-emerald-400 border border-zinc-700 hover:border-emerald-400/50 px-3 py-1.5 rounded-lg transition-all duration-200"
              >
                Live
                <svg class="w-3.5 h-3.5 transition-transform duration-200 group-hover/link:translate-x-0.5 group-hover/link:-translate-y-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
                </svg>
              </a>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.project-card {
  transition:
    opacity 0.5s ease,
    transform 0.22s cubic-bezier(0.23, 1, 0.32, 1),
    box-shadow 0.22s ease,
    border-color 0.22s ease;
  transform-style: preserve-3d;
}

.tech-icon-chip {
  transition:
    transform 0.18s cubic-bezier(0.34, 1.56, 0.64, 1),
    border-color 0.15s ease,
    background-color 0.15s ease;
}
.tech-icon-chip--active {
  transform: translateY(-3px) scale(1.08);
  border-color: rgba(52, 211, 153, 0.3);
  background-color: rgba(52, 211, 153, 0.04);
}

@media (prefers-reduced-motion: reduce) {
  .project-card,
  .tech-icon-chip { transition: opacity 0.3s ease !important; transform: none !important; }
}
</style>