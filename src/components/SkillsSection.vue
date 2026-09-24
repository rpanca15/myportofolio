<script setup>
import { ref, onMounted, onUnmounted, nextTick } from 'vue'

const categories = [
  {
    id: 'web',
    label: 'Web & Framework',
    color: 'emerald',
    dir: 'forward',
    dur: 35,
    skills: [
      { name: 'Vue.js',       icon: 'https://cdn.simpleicons.org/vuedotjs/41B883' },
      { name: 'React',        icon: 'https://cdn.simpleicons.org/react/61DAFB' },
      { name: 'Laravel',      icon: 'https://cdn.simpleicons.org/laravel/FF2D20' },
      { name: 'Nuxt.js',      icon: 'https://cdn.simpleicons.org/nuxt/00DC82' },
      { name: 'Node.js',      icon: 'https://cdn.simpleicons.org/nodedotjs/339933' },
      { name: 'Express.js',   icon: 'https://cdn.simpleicons.org/express/FFFFFF' },
      { name: 'Inertia.js',   icon: 'https://cdn.simpleicons.org/inertia/9553E9' },
      { name: 'Livewire',     icon: 'https://cdn.simpleicons.org/livewire/FB70A9' },
      { name: 'Tailwind CSS', icon: 'https://cdn.simpleicons.org/tailwindcss/06B6D4' },
      { name: 'Filament',     icon: 'https://cdn.simpleicons.org/filament/FDAE4B' },
      { name: 'HTML',         icon: 'https://cdn.simpleicons.org/html5/E34F26' },
      { name: 'CSS',          icon: 'https://cdn.simpleicons.org/css/1572B6' },
      { name: 'Vite',         icon: 'https://cdn.simpleicons.org/vite/646CFF' },
    ],
  },
  {
    id: 'lang',
    label: 'Languages & Runtime',
    color: 'indigo',
    dir: 'reverse',
    dur: 28,
    skills: [
      { name: 'JavaScript', icon: 'https://cdn.simpleicons.org/javascript/F7DF1E' },
      { name: 'TypeScript', icon: 'https://cdn.simpleicons.org/typescript/3178C6' },
      { name: 'PHP',        icon: 'https://cdn.simpleicons.org/php/777BB4' },
      { name: 'Python',     icon: 'https://cdn.simpleicons.org/python/3776AB' },
      { name: 'Java', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg' },
      { name: 'C',          icon: 'https://cdn.simpleicons.org/c/A8B9CC' },
      { name: 'JavaFX', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg' },
    ],
  },
  {
    id: 'infra',
    label: 'Database & DevOps',
    color: 'sky',
    dir: 'forward',
    dur: 40,
    skills: [
      { name: 'PostgreSQL', icon: 'https://cdn.simpleicons.org/postgresql/4169E1' },
      { name: 'MySQL',      icon: 'https://cdn.simpleicons.org/mysql/4479A1' },
      { name: 'SQLite',     icon: 'https://cdn.simpleicons.org/sqlite/003B57' },
      { name: 'Docker',     icon: 'https://cdn.simpleicons.org/docker/2496ED' },
      { name: 'Nginx',      icon: 'https://cdn.simpleicons.org/nginx/009639' },
      { name: 'GitHub',     icon: 'https://cdn.simpleicons.org/github/FFFFFF' },
      { name: 'GitLab',     icon: 'https://cdn.simpleicons.org/gitlab/FC6D26' },
      { name: 'NPM',        icon: 'https://cdn.simpleicons.org/npm/CB3837' },
      { name: 'PNPM',       icon: 'https://cdn.simpleicons.org/pnpm/F69220' },
      { name: 'Composer',   icon: 'https://cdn.simpleicons.org/composer/885630' },
      { name: 'Apache',     icon: 'https://cdn.simpleicons.org/apache/D22128' },
    ],
  },
]

const colorMap = {
  emerald: {
    pill: 'bg-emerald-500/10 text-emerald-400 border-emerald-500/20',
    glow: 'hover:shadow-[0_0_18px_rgba(52,211,153,0.2)] hover:border-emerald-500/40',
  },
  indigo: {
    pill: 'bg-indigo-500/10 text-indigo-400 border-indigo-500/20',
    glow: 'hover:shadow-[0_0_18px_rgba(99,102,241,0.2)] hover:border-indigo-500/40',
  },
  sky: {
    pill: 'bg-sky-500/10 text-sky-400 border-sky-500/20',
    glow: 'hover:shadow-[0_0_18px_rgba(14,165,233,0.2)] hover:border-sky-500/40',
  },
}

// Ref array untuk setiap strip element
const stripRefs = ref([])

function setStripRef(el, index) {
  if (el) stripRefs.value[index] = el
}

// Setelah mount: ukur lebar DOM asli, lalu klon hingga strip
// cukup panjang (minimal 2× viewport) untuk seamless loop.
// translateX(-50%) dijamin mendarat di boundary karena kita
// selalu klon kelipatan genap dari lebar asli yang terukur.
async function initMarquees() {
  await document.fonts.ready
  await nextTick()

  const viewportW = window.innerWidth
  const minStripW = viewportW * 3 // 3× viewport = aman di semua ukuran layar

  stripRefs.value.forEach((strip) => {
    if (!strip) return

    // Ukur lebar SATU set item yang sudah dirender browser
    const oneSetWidth = strip.scrollWidth

    // Hitung berapa kali harus klon agar total strip >= minStripW
    // Harus genap agar -50% selalu mendarat tepat di awal klon pertama
    const rawRepeats = Math.ceil(minStripW / oneSetWidth)
    const extraRepeats = rawRepeats % 2 === 0 ? rawRepeats : rawRepeats + 1

    // Klon dan append ke strip
    const originalChildren = [...strip.children]
    for (let i = 0; i < extraRepeats; i++) {
      originalChildren.forEach((child) => {
        strip.appendChild(child.cloneNode(true))
      })
    }

    // Animasi -50% dari total strip = tepat -oneSetWidth × extraRepeats
    // yang merupakan kelipatan genap, sehingga loop seamless
  })
}

const hoveredChip = ref(null)

const sectionRef = ref(null)
const visible = ref(false)
let observer = null

onMounted(() => {
  initMarquees()

  observer = new IntersectionObserver(
    ([e]) => {
      if (e.isIntersecting) visible.value = true
    },
    { threshold: 0.1 },
  )
  if (sectionRef.value) observer.observe(sectionRef.value)
})

onUnmounted(() => observer?.disconnect())
</script>

<template>
  <section id="skills" class="py-28 relative overflow-hidden" ref="sectionRef">
    <!-- Background layers -->
    <div class="absolute inset-0 bg-zinc-950"></div>
    <div
      class="absolute inset-0 bg-[radial-gradient(ellipse_70%_60%_at_30%_20%,rgba(52,211,153,0.04),transparent)]"
    ></div>
    <div
      class="absolute inset-0 bg-[radial-gradient(ellipse_50%_40%_at_80%_80%,rgba(99,102,241,0.05),transparent)]"
    ></div>
    <div
      class="absolute inset-0 bg-[radial-gradient(circle,#ffffff08_1px,transparent_1px)] bg-[size:32px_32px] opacity-60"
    ></div>

    <!-- Header -->
    <div class="max-w-5xl mx-auto px-6 relative z-10 mb-10">
      <p class="font-mono text-emerald-400 text-xs tracking-widest mb-3">02 — Skills</p>
      <h2
        class="text-3xl md:text-4xl font-bold text-white mb-2 transition-all duration-700"
        :class="visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-4'"
      >
        Tech Stack
      </h2>
      <p
        class="text-zinc-500 text-sm transition-all duration-700 delay-100"
        :class="visible ? 'opacity-100' : 'opacity-0'"
      >
        Teknologi yang saya gunakan sehari-hari
      </p>
    </div>

    <!-- Marquee tracks -->
    <div class="relative z-10 space-y-6">
      <div
        v-for="(cat, ci) in categories"
        :key="cat.id"
        class="transition-all duration-700"
        :class="visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-6'"
        :style="`transition-delay: ${ci * 120}ms`"
      >
        <!-- Category label -->
        <div class="max-w-5xl mx-auto px-6 flex items-center gap-3 mb-3">
          <span
            class="text-[10px] font-mono uppercase tracking-widest px-2.5 py-1 rounded-full border"
            :class="colorMap[cat.color].pill"
          >
            {{ cat.label }}
          </span>
          <div class="flex-1 h-px bg-zinc-800"></div>
        </div>

        <!-- Marquee viewport -->
        <div class="relative w-full overflow-hidden py-3">
          <!-- Fade edges -->
          <div
            class="absolute left-0 top-0 bottom-0 w-20 bg-gradient-to-r from-zinc-950 to-transparent z-10 pointer-events-none"
          ></div>
          <div
            class="absolute right-0 top-0 bottom-0 w-20 bg-gradient-to-l from-zinc-950 to-transparent z-10 pointer-events-none"
          ></div>

          <!--
            Strip: hanya render SATU set item via v-for.
            onMounted akan ukur lebar asli lalu klon secukupnya.
            Tidak ada hover pause — animasi jalan terus.
          -->
          <div
            :ref="(el) => setStripRef(el, ci)"
            class="flex items-center gap-4"
            :class="cat.dir === 'reverse' ? 'marquee-reverse' : 'marquee-forward'"
            :style="`padding-left: 1rem; animation-duration: ${cat.dur}s`"
          >
            <div
              v-for="skill in cat.skills"
              :key="skill.name"
              class="icon-chip flex flex-col items-center gap-2 px-4 py-3 rounded-xl border border-zinc-800 bg-zinc-900/70 cursor-default select-none shrink-0"
              :class="[colorMap[cat.color].glow]"
              @mouseenter="hoveredChip = `${cat.id}-${skill.name}`"
              @mouseleave="hoveredChip = null"
            >
              <img
                :src="skill.icon"
                :alt="skill.name"
                class="w-6 h-6 object-contain transition-all duration-200"
                :class="
                  hoveredChip === `${cat.id}-${skill.name}`
                    ? 'opacity-100 scale-125 -rotate-6'
                    : 'opacity-70'
                "
                loading="lazy"
              />
              <span
                class="text-[10px] font-medium whitespace-nowrap transition-colors duration-200"
                :class="
                  hoveredChip === `${cat.id}-${skill.name}` ? 'text-white' : 'text-zinc-500'
                "
              >
                {{ skill.name }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
@keyframes scroll-left {
  from {
    transform: translateX(0);
  }
  to {
    transform: translateX(-50%);
  }
}

@keyframes scroll-right {
  from {
    transform: translateX(-50%);
  }
  to {
    transform: translateX(0);
  }
}

.marquee-forward {
  width: max-content;
  animation: scroll-left linear infinite;
  will-change: transform;
}

.marquee-reverse {
  width: max-content;
  animation: scroll-right linear infinite;
  will-change: transform;
}

.icon-chip {
  transition:
    transform 0.18s cubic-bezier(0.34, 1.56, 0.64, 1),
    box-shadow 0.18s ease,
    border-color 0.18s ease,
    background-color 0.18s ease;
}

.icon-chip:hover {
  transform: translateY(-4px) scale(1.08);
  background-color: rgba(255, 255, 255, 0.03);
}
</style>