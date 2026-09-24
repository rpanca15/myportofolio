<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const contacts = [
  {
    label: 'Email',
    value: 'ridwanpancaputrapamungkas@gmail.com',
    href: 'mailto:ridwanpancaputrapamungkas@gmail.com',
    color: 'emerald',
    isPrimary: true,
  },
  {
    label: 'LinkedIn',
    value: 'Ridwan Panca Putra Pamungkas',
    href: 'https://www.linkedin.com/in/ridwan-panca-putra-pamungkas-a856b8298',
    color: 'sky',
  },
  {
    label: 'GitHub',
    value: 'rpanca15',
    href: 'https://github.com/rpanca15',
    color: 'zinc',
  },
]

const sectionRef = ref(null)
const visible = ref(false)
let observer = null

onMounted(() => {
  observer = new IntersectionObserver(
    ([entry]) => { if (entry.isIntersecting) visible.value = true },
    { threshold: 0.1 }
  )
  if (sectionRef.value) observer.observe(sectionRef.value)
})
onUnmounted(() => observer?.disconnect())

const copied = ref(false)
const copyEmail = async () => {
  try {
    await navigator.clipboard.writeText('ridwanpancaputrapamungkas@gmail.com')
    copied.value = true
    setTimeout(() => { copied.value = false }, 2500)
  } catch {}
}
</script>

<template>
  <section id="contact" class="py-28 relative overflow-hidden">
    <!-- Background -->
    <div class="absolute inset-0 bg-zinc-900"></div>
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_80%_60%_at_50%_120%,rgba(52,211,153,0.07),transparent)]"></div>
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_40%_30%_at_10%_10%,rgba(99,102,241,0.04),transparent)]"></div>
    <div class="absolute inset-0 bg-[repeating-linear-gradient(135deg,transparent,transparent_80px,rgba(52,211,153,0.007)_80px,rgba(52,211,153,0.007)_81px)] pointer-events-none"></div>
    <!-- Bottom glow -->
    <div class="absolute bottom-0 left-1/2 -translate-x-1/2 w-[700px] h-56 bg-emerald-500/[0.07] rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-5xl mx-auto px-6 relative z-10" ref="sectionRef">

      <!-- Header -->
      <div
        class="mb-16 transition-all duration-700"
        :class="visible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-4'"
      >
        <p class="font-mono text-emerald-400 text-xs tracking-widest mb-3">05 — Contact</p>
        <h2 class="text-3xl md:text-4xl font-bold text-white mb-4">Mari Terhubung</h2>
        <p class="text-zinc-400 max-w-md leading-relaxed text-sm">
          Sedang mencari peluang baru. Punya tawaran kolaborasi atau sekadar ingin menyapa
          — inbox saya selalu terbuka.
        </p>
      </div>

      <!-- Layout: availability pill + cards -->
      <div class="grid md:grid-cols-5 gap-6 items-start">

        <!-- Left: availability card (dekoratif, bukan link) -->
        <div
          class="md:col-span-2 transition-all duration-700 delay-100"
          :class="visible ? 'opacity-100 translate-x-0' : 'opacity-0 -translate-x-6'"
        >
          <div class="rounded-2xl border border-zinc-800 bg-zinc-950/60 p-6 space-y-5">
            <!-- Status indicator -->
            <div class="flex items-center gap-3">
              <span class="relative flex h-2.5 w-2.5">
                <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-60"></span>
                <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-400"></span>
              </span>
              <span class="text-xs font-mono text-emerald-400">Open to opportunities</span>
            </div>

            <!-- Terminal-style snippet -->
            <div class="rounded-lg bg-zinc-950 border border-zinc-800 p-4 font-mono text-xs leading-relaxed">
              <p class="text-zinc-600 mb-1">// status.json</p>
              <p><span class="text-indigo-400">const</span> <span class="text-sky-300">me</span> <span class="text-zinc-400">=</span> <span class="text-zinc-400">{</span></p>
              <p class="pl-4"><span class="text-emerald-300">role</span><span class="text-zinc-500">:</span> <span class="text-amber-300">"Full-Stack Dev"</span><span class="text-zinc-500">,</span></p>
              <p class="pl-4"><span class="text-emerald-300">status</span><span class="text-zinc-500">:</span> <span class="text-amber-300">"available"</span><span class="text-zinc-500">,</span></p>
              <p class="pl-4"><span class="text-emerald-300">location</span><span class="text-zinc-500">:</span> <span class="text-amber-300">"Surakarta, ID"</span></p>
              <p><span class="text-zinc-400">}</span></p>
            </div>

            <!-- Response time note -->
            <p class="text-xs text-zinc-600 leading-relaxed">
              Biasanya merespons dalam <span class="text-zinc-400">1–2 hari kerja</span>.
            </p>
          </div>
        </div>

        <!-- Right: contact cards -->
        <div
          class="md:col-span-3 space-y-3 transition-all duration-700 delay-200"
          :class="visible ? 'opacity-100 translate-x-0' : 'opacity-0 translate-x-6'"
        >
          <!-- Email — primary, full-width -->
          <div
            class="contact-card group relative overflow-hidden rounded-2xl border border-zinc-800 bg-zinc-950/60 p-6 cursor-pointer"
            :class="copied ? 'border-emerald-400/50 bg-emerald-400/[0.04]' : ''"
            @click="copyEmail"
            title="Klik untuk menyalin"
          >
            <!-- Copy flash -->
            <div
              class="absolute inset-0 rounded-2xl pointer-events-none transition-opacity duration-400"
              :class="copied ? 'opacity-100 bg-emerald-400/[0.05]' : 'opacity-0'"
            ></div>
            <!-- Hover glow edge -->
            <div class="absolute inset-0 rounded-2xl opacity-0 group-hover:opacity-100 transition-opacity duration-300 bg-[radial-gradient(ellipse_80%_60%_at_50%_0%,rgba(52,211,153,0.06),transparent)] pointer-events-none"></div>

            <div class="relative flex items-start justify-between gap-4">
              <div class="flex-1 min-w-0">
                <p class="text-[10px] font-mono text-zinc-600 group-hover:text-zinc-400 transition-colors mb-2 uppercase tracking-widest">Email</p>
                <p class="text-sm text-zinc-200 group-hover:text-white transition-colors break-all font-medium">
                  ridwanpancaputrapamungkas@gmail.com
                </p>
              </div>
              <!-- Icon area -->
              <div class="shrink-0 flex flex-col items-end gap-3">
                <div class="w-9 h-9 rounded-lg bg-emerald-500/10 border border-emerald-500/20 flex items-center justify-center group-hover:bg-emerald-500/15 group-hover:border-emerald-500/35 transition-all duration-200">
                  <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                  </svg>
                </div>
              </div>
            </div>

            <!-- Copy hint -->
            <div class="relative flex items-center gap-1.5 mt-4 pt-4 border-t border-zinc-800 group-hover:border-zinc-700 transition-colors">
              <svg
                class="w-3 h-3 transition-all duration-200"
                :class="copied ? 'text-emerald-400' : 'text-zinc-600 group-hover:text-zinc-400'"
                fill="none" stroke="currentColor" viewBox="0 0 24 24"
              >
                <path v-if="!copied" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/>
                <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
              </svg>
              <span
                class="text-[10px] font-mono transition-all duration-200"
                :class="copied ? 'text-emerald-400' : 'text-zinc-600 group-hover:text-zinc-400'"
              >
                {{ copied ? 'Tersalin ke clipboard' : 'Klik untuk salin' }}
              </span>
            </div>
          </div>

          <!-- LinkedIn + GitHub side by side -->
          <div class="grid grid-cols-2 gap-3">
            <!-- LinkedIn -->
            <a
              href="https://www.linkedin.com/in/ridwan-panca-putra-pamungkas-a856b8298"
              target="_blank" rel="noopener"
              class="contact-card group relative overflow-hidden rounded-2xl border border-zinc-800 bg-zinc-950/60 p-5 block"
            >
              <div class="absolute inset-0 rounded-2xl opacity-0 group-hover:opacity-100 transition-opacity duration-300 bg-[radial-gradient(ellipse_80%_60%_at_50%_0%,rgba(14,165,233,0.06),transparent)] pointer-events-none"></div>
              <div class="relative">
                <div class="w-8 h-8 rounded-lg bg-sky-500/10 border border-sky-500/20 flex items-center justify-center mb-4 group-hover:bg-sky-500/15 group-hover:border-sky-500/35 transition-all duration-200">
                  <svg class="w-3.5 h-3.5 text-sky-400" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/>
                  </svg>
                </div>
                <p class="text-[10px] font-mono text-zinc-600 group-hover:text-zinc-400 transition-colors mb-1 uppercase tracking-widest">LinkedIn</p>
                <p class="text-xs text-zinc-300 group-hover:text-white transition-colors font-medium leading-snug">Ridwan Panca</p>
                <div class="flex items-center gap-1 mt-3">
                  <span class="text-[10px] font-mono text-zinc-700 group-hover:text-zinc-500 transition-colors">Buka profil</span>
                  <svg class="w-2.5 h-2.5 text-zinc-700 group-hover:text-zinc-400 group-hover:translate-x-0.5 group-hover:-translate-y-0.5 transition-all duration-150" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
                  </svg>
                </div>
              </div>
            </a>

            <!-- GitHub -->
            <a
              href="https://github.com/rpanca15"
              target="_blank" rel="noopener"
              class="contact-card group relative overflow-hidden rounded-2xl border border-zinc-800 bg-zinc-950/60 p-5 block"
            >
              <div class="absolute inset-0 rounded-2xl opacity-0 group-hover:opacity-100 transition-opacity duration-300 bg-[radial-gradient(ellipse_80%_60%_at_50%_0%,rgba(255,255,255,0.03),transparent)] pointer-events-none"></div>
              <div class="relative">
                <div class="w-8 h-8 rounded-lg bg-zinc-700/30 border border-zinc-700/50 flex items-center justify-center mb-4 group-hover:bg-zinc-700/50 group-hover:border-zinc-600/60 transition-all duration-200">
                  <svg class="w-3.5 h-3.5 text-zinc-300" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/>
                  </svg>
                </div>
                <p class="text-[10px] font-mono text-zinc-600 group-hover:text-zinc-400 transition-colors mb-1 uppercase tracking-widest">GitHub</p>
                <p class="text-xs text-zinc-300 group-hover:text-white transition-colors font-medium">rpanca15</p>
                <div class="flex items-center gap-1 mt-3">
                  <span class="text-[10px] font-mono text-zinc-700 group-hover:text-zinc-500 transition-colors">Lihat repo</span>
                  <svg class="w-2.5 h-2.5 text-zinc-700 group-hover:text-zinc-400 group-hover:translate-x-0.5 group-hover:-translate-y-0.5 transition-all duration-150" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
                  </svg>
                </div>
              </div>
            </a>
          </div>
        </div>
      </div>

      <!-- Footer -->
      <div
        class="mt-20 pt-8 border-t border-zinc-800/60 flex flex-col sm:flex-row items-center justify-between gap-3 transition-all duration-700 delay-500"
        :class="visible ? 'opacity-100' : 'opacity-0'"
      >
        <p class="text-zinc-700 text-xs font-mono">© 2026 Ridwan Panca Putra Pamungkas</p>
        <div class="flex items-center gap-4 text-[10px] font-mono text-zinc-700">
          <span class="flex items-center gap-1.5">
            <span class="w-1 h-1 rounded-full bg-emerald-500/50 inline-block"></span>
            Vue.js
          </span>
          <span class="text-zinc-800">·</span>
          <span>Tailwind CSS</span>
          <span class="text-zinc-800">·</span>
          <span>Vite</span>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
.contact-card {
  transition:
    transform 0.22s cubic-bezier(0.34, 1.56, 0.64, 1),
    border-color 0.22s ease,
    background-color 0.22s ease,
    box-shadow 0.22s ease;
}
.contact-card:hover {
  transform: translateY(-3px);
  border-color: rgba(255, 255, 255, 0.08);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.35);
}

@media (prefers-reduced-motion: reduce) {
  .contact-card { transform: none !important; transition: opacity 0.3s ease !important; }
}
</style>