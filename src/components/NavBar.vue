<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

const scrolled = ref(false)
const menuOpen = ref(false)
const activeSection = ref('hero')
const scrollProgress = ref(0)
const aboutVisible = ref(true) // ← tambah ini

const links = [
  { label: 'About',      href: '#about' },
  { label: 'Skills',     href: '#skills' },
  { label: 'Projects',   href: '#projects' },
  { label: 'Experience', href: '#experience' },
  { label: 'Contact',    href: '#contact' },
]

const handleScroll = () => {
  scrolled.value = window.scrollY > 40

  const sections = ['hero', 'about', 'skills', 'projects', 'experience', 'contact']
  for (const id of [...sections].reverse()) {
    const el = document.getElementById(id)
    if (el && window.scrollY >= el.offsetTop - 120) {
      activeSection.value = id
      break
    }
  }

  // Track apakah section about masih terlihat
  const aboutEl = document.getElementById('about')
  if (aboutEl) {
    const rect = aboutEl.getBoundingClientRect()
    // about dianggap hilang kalau bottom-nya sudah melewati navbar (< 64px)
    aboutVisible.value = rect.bottom > 64
  }

  const docHeight = document.documentElement.scrollHeight - window.innerHeight
  scrollProgress.value = docHeight > 0 ? (window.scrollY / docHeight) * 100 : 0
}

// Avatar muncul kalau about sudah tidak terlihat DAN sudah pernah scroll
const showAvatar = computed(() => scrolled.value && !aboutVisible.value)

onMounted(() => window.addEventListener('scroll', handleScroll, { passive: true }))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))

const scrollTo = (href) => {
  menuOpen.value = false
  document.querySelector(href)?.scrollIntoView({ behavior: 'smooth' })
}

const hoveredLink = ref(null)
</script>

<template>
  <nav
    class="fixed top-0 left-0 right-0 z-50 transition-all duration-300"
    :class="scrolled ? 'bg-zinc-950/95 backdrop-blur border-b border-zinc-800/60' : 'bg-transparent'"
  >
    <div
      class="absolute bottom-0 left-0 h-px bg-gradient-to-r from-emerald-400/80 to-indigo-400/60 transition-all duration-100 ease-out"
      :style="{ width: scrollProgress + '%' }"
    ></div>

    <div class="max-w-5xl mx-auto px-6 h-16 flex items-center justify-between">
      <!-- Logo -->
      <button
        @click="scrollTo('#hero')"
        class="font-bold text-white text-base tracking-tight transition-all duration-200 hover:opacity-90 group relative"
      >
        <span class="relative">
          ridwanpanca
          <span class="text-emerald-400 transition-all duration-200 group-hover:text-emerald-300">.</span>
          <span class="absolute -inset-2 rounded-lg bg-emerald-400/0 group-hover:bg-emerald-400/5 transition-all duration-300 -z-10"></span>
        </span>
      </button>

      <!-- Desktop nav -->
      <ul class="hidden md:flex items-center gap-8">
        <li
          v-for="link in links"
          :key="link.href"
          class="relative"
          @mouseenter="hoveredLink = link.href"
          @mouseleave="hoveredLink = null"
        >
          <button
            @click="scrollTo(link.href)"
            class="text-sm font-medium transition-colors duration-200 pb-0.5 relative"
            :class="activeSection === link.href.slice(1) ? 'text-emerald-400' : 'text-zinc-400 hover:text-white'"
          >
            {{ link.label }}
          </button>
          <span
            class="absolute -bottom-1 left-0 right-0 h-px bg-emerald-400 transition-all duration-300 origin-center"
            :class="activeSection === link.href.slice(1) ? 'scale-x-100 opacity-100' : (hoveredLink === link.href ? 'scale-x-100 opacity-50' : 'scale-x-0 opacity-0')"
          ></span>
        </li>

        <!-- Avatar — muncul setelah section about hilang dari viewport -->
        <li class="flex items-center">
          <Transition
            enter-active-class="transition-all duration-300 ease-out"
            enter-from-class="opacity-0 scale-75 translate-x-2"
            enter-to-class="opacity-100 scale-100 translate-x-0"
            leave-active-class="transition-all duration-200 ease-in"
            leave-from-class="opacity-100 scale-100 translate-x-0"
            leave-to-class="opacity-0 scale-75 translate-x-2"
          >
            <button
              v-if="showAvatar"
              @click="scrollTo('#about')"
              class="w-8 h-8 rounded-full overflow-hidden border-2 border-zinc-700 hover:border-emerald-400/60 transition-all duration-200 hover:scale-110"
              title="Back to About"
            >
              <img
                src="/profil.jpeg"
                alt="Profile"
                class="w-full h-full object-cover object-[center_15%]"
              />
            </button>
          </Transition>
        </li>
      </ul>

      <!-- Mobile toggle -->
      <button
        class="md:hidden text-zinc-400 hover:text-white transition-colors p-1"
        @click="menuOpen = !menuOpen"
        aria-label="Toggle menu"
      >
        <svg class="w-5 h-5 transition-transform duration-200" :class="menuOpen ? 'rotate-45' : ''" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path v-if="!menuOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
          <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>

    <!-- Mobile menu -->
    <Transition
      enter-active-class="transition-all duration-200 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition-all duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div v-if="menuOpen" class="md:hidden bg-zinc-950 border-t border-zinc-800 px-6 py-4">
        <ul class="flex flex-col gap-4">
          <li v-for="link in links" :key="link.href">
            <button
              @click="scrollTo(link.href)"
              class="text-sm w-full text-left transition-colors duration-150 flex items-center gap-2 group"
              :class="activeSection === link.href.slice(1) ? 'text-emerald-400' : 'text-zinc-300 hover:text-white'"
            >
              <span
                class="w-1 h-1 rounded-full transition-colors duration-150"
                :class="activeSection === link.href.slice(1) ? 'bg-emerald-400' : 'bg-zinc-700 group-hover:bg-zinc-400'"
              ></span>
              {{ link.label }}
            </button>
          </li>
        </ul>
      </div>
    </Transition>
  </nav>
</template>