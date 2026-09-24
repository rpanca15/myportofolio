<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const experiences = [
  {
    role: 'Back-End Developer',
    company: 'PT. Stechoq Robotika Indonesia',
    period: 'Sep 2025 – Feb 2026',
    type: 'Magang',
    points: [
      'Membantu pengembangan dan pemeliharaan produk manufaktur web — menambah fitur baru dan memperbaiki bug',
      'Project magang ini menjadi dasar Tugas Akhir',
    ],
  },
  {
    role: 'Back-End Developer',
    company: 'BKPSDM Kota Surakarta',
    period: 'Feb – Jul 2025',
    type: 'Magang',
    points: [
      'Mengembangkan Sistem Pelatihan untuk ASN di 32 unit kerja menggunakan Laravel',
      'Menangani validasi data, manajemen role, dan sistem autentikasi',
      'Menyusun dokumentasi teknis: BPMN, Use Case, ERD, Class Diagram',
    ],
  },
  {
    role: 'Staff Divisi Pengembangan Organisasi',
    company: 'UKM Catur UNS',
    period: 'Mar 2025 - Mar 2026',
    type: 'Organisasi',
    points: [
      'Berkontribusi dalam pengembangan dan pengelolaan organisasi unit kegiatan mahasiswa',
    ],
  },
]

const sectionRef = ref(null)
const visibleItems = ref(new Set())
const lineVisible = ref(false)
let observer = null
let lineObserver = null

// Hovered exp index
const hoveredExp = ref(null)

onMounted(() => {
  const items = sectionRef.value?.querySelectorAll('[data-exp]')
  observer = new IntersectionObserver(
    (entries) => entries.forEach(e => { if (e.isIntersecting) visibleItems.value.add(e.target.dataset.exp) }),
    { threshold: 0.1 }
  )
  items?.forEach(el => observer.observe(el))

  lineObserver = new IntersectionObserver(
    ([entry]) => { if (entry.isIntersecting) lineVisible.value = true },
    { threshold: 0.05 }
  )
  if (sectionRef.value) lineObserver.observe(sectionRef.value)
})
onUnmounted(() => {
  observer?.disconnect()
  lineObserver?.disconnect()
})
</script>

<template>
  <section id="experience" class="py-28 relative overflow-hidden">
    <!-- Background: deepest dark with a cool blue-indigo ambient — distinct from zinc-900 sections -->
    <div class="absolute inset-0 bg-zinc-950"></div>
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_50%_60%_at_100%_30%,rgba(99,102,241,0.06),transparent)]"></div>
    <div class="absolute inset-0 bg-[radial-gradient(ellipse_40%_40%_at_0%_80%,rgba(52,211,153,0.04),transparent)]"></div>
    <!-- Blueprint-style grid (distinct from hero's 4rem grid) -->
    <div class="absolute inset-0 bg-[linear-gradient(rgba(99,102,241,0.03)_1px,transparent_1px),linear-gradient(90deg,rgba(99,102,241,0.03)_1px,transparent_1px)] bg-[size:80px_80px] opacity-80"></div>
    <!-- Moving ambient orbs -->
    <div class="absolute bottom-0 left-0 w-72 h-72 bg-indigo-500/[0.05] rounded-full blur-3xl pointer-events-none animate-drift-a"></div>
    <div class="absolute top-0 right-1/4 w-48 h-48 bg-emerald-500/[0.04] rounded-full blur-3xl pointer-events-none animate-drift-b"></div>

    <div class="max-w-5xl mx-auto px-6 relative z-10" ref="sectionRef">
      <p class="font-mono text-emerald-400 text-xs tracking-widest mb-3">04 — Experience</p>
      <h2 class="text-3xl md:text-4xl font-bold text-white mb-16">Pengalaman</h2>

      <div class="relative pl-8">
        <!-- Animated timeline line -->
        <div class="absolute left-0 top-2 bottom-2 w-px overflow-hidden">
          <div
            class="w-full bg-gradient-to-b from-emerald-400/60 via-indigo-400/30 to-zinc-800 transition-all duration-1000 ease-out"
            :class="lineVisible ? 'h-full' : 'h-0'"
          ></div>
        </div>

        <div class="space-y-12">
          <div
            v-for="(exp, i) in experiences"
            :key="i"
            :data-exp="i"
            class="relative transition-all duration-500"
            :class="visibleItems.has(String(i)) ? 'opacity-100 translate-x-0' : 'opacity-0 -translate-x-6'"
            :style="`transition-delay: ${i * 130}ms`"
            @mouseenter="hoveredExp = i"
            @mouseleave="hoveredExp = null"
          >
            <!-- Timeline dot with halo -->
            <div class="absolute -left-[2.32rem] top-1.5 w-3 h-3 rounded-full border-2 z-10 transition-all duration-300"
                 :class="hoveredExp === i
                   ? (exp.type === 'Magang' ? 'border-emerald-400 bg-emerald-400/30 scale-125' : 'border-indigo-400 bg-indigo-400/30 scale-125')
                   : 'border-emerald-400 bg-zinc-950'"
            >
              <span
                v-if="i === 0"
                class="absolute inset-[-3px] rounded-full border border-emerald-400/40 animate-ping"
                style="animation-duration: 2.5s;"
              ></span>
            </div>

            <!-- Card -->
            <div
              class="exp-card border rounded-xl p-5 transition-all duration-250 cursor-default"
              :class="hoveredExp === i
                ? (exp.type === 'Magang'
                    ? 'border-emerald-500/25 bg-emerald-500/[0.03] shadow-[0_0_20px_rgba(52,211,153,0.06)]'
                    : 'border-indigo-500/25 bg-indigo-500/[0.03] shadow-[0_0_20px_rgba(99,102,241,0.06)]')
                : 'border-zinc-800/0 bg-transparent'"
            >
              <div class="flex flex-wrap items-start justify-between gap-2 mb-4">
                <div>
                  <h3
                    class="text-white font-semibold text-lg transition-colors duration-200"
                    :class="hoveredExp === i ? (exp.type === 'Magang' ? 'text-emerald-50' : 'text-indigo-50') : ''"
                  >{{ exp.role }}</h3>
                  <p
                    class="text-sm font-mono transition-colors duration-200"
                    :class="exp.type === 'Magang' ? 'text-emerald-400' : 'text-indigo-400'"
                  >{{ exp.company }}</p>
                </div>
                <div class="text-right shrink-0">
                  <p class="text-zinc-400 text-sm">{{ exp.period }}</p>
                  <span
                    class="text-xs font-mono px-2 py-0.5 rounded border"
                    :class="exp.type === 'Magang'
                      ? 'text-emerald-400/70 border-emerald-400/20'
                      : 'text-indigo-400/70 border-indigo-400/20'"
                  >{{ exp.type }}</span>
                </div>
              </div>

              <ul class="space-y-2">
                <li
                  v-for="(point, j) in exp.points"
                  :key="point"
                  class="flex items-start gap-3 text-sm text-zinc-400 transition-colors duration-200"
                  :class="hoveredExp === i ? 'text-zinc-300' : ''"
                  :style="`transition-delay: ${j * 30}ms`"
                >
                  <span
                    class="font-mono mt-0.5 shrink-0 transition-colors duration-200"
                    :class="exp.type === 'Magang' ? 'text-emerald-400' : 'text-indigo-400'"
                  >▹</span>
                  {{ point }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.exp-card {
  transition:
    border-color 0.22s ease,
    background-color 0.22s ease,
    box-shadow 0.22s ease;
}

@keyframes drift-a {
  0%, 100% { transform: translate(0, 0) scale(1); }
  33% { transform: translate(30px, -20px) scale(1.1); }
  66% { transform: translate(-10px, 15px) scale(0.95); }
}
@keyframes drift-b {
  0%, 100% { transform: translate(0, 0) scale(1); }
  50% { transform: translate(-25px, 20px) scale(1.08); }
}
.animate-drift-a { animation: drift-a 14s ease-in-out infinite; }
.animate-drift-b { animation: drift-b 10s ease-in-out infinite; }

@media (prefers-reduced-motion: reduce) {
  .animate-drift-a, .animate-drift-b { animation: none; }
}
</style>