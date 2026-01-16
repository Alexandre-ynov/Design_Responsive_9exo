<template>
    <main class="min-h-screen bg-slate-950 text-slate-100">
      <section class="bg-slate-950 text-slate-100">
        <div class="container mx-auto px-4 py-10 md:py-14">
          <!-- En-tête -->
          <div class="flex items-center justify-between gap-3 mb-6">
            <div>
              <h1 class="text-xl md:text-2xl font-semibold flex items-center gap-2">
                Exercice 3 · Rangée type Netflix
              </h1>
              <p class="mt-1 text-xs md:text-sm text-slate-400">
                Scroll horizontal, snapping, vignettes animées, gradients et layout responsive.
              </p>
            </div>

            <span
              class="hidden md:inline-flex items-center rounded-full border border-emerald-400/50 px-3 py-1 text-[11px] font-medium text-emerald-200 animate-pulse"
            >
              Carrousel horizontal
            </span>
          </div>

          <!-- Wrapper scroll horizontal -->
          <div class="relative">
            <!-- Dégradé à droite pour l’effet “Netflix” -->
            <div
              class="pointer-events-none absolute inset-y-0 right-0 w-16 bg-gradient-to-l from-slate-950 to-transparent"
            />

            <!-- Rangée scrollable -->
            <div
              class="flex gap-4 md:gap-5 overflow-x-auto scroll-smooth snap-x snap-mandatory pb-4 -mx-4 px-4 no-scrollbar"
            >
              <!-- Vignettes -->
              <article
                v-for="(item, index) in items"
                :key="index"
                class="group relative snap-start shrink-0 w-[70%] xs:w-[55%] sm:w-[220px] md:w-[240px] lg:w-[260px] cursor-pointer"
              >
                <div
                  class="overflow-hidden rounded-xl bg-slate-900/80 ring-1 ring-slate-800/80 transition-transform duration-300 ease-out group-hover:-translate-y-1 group-hover:scale-[1.03] group-hover:ring-pink-500/60 group-hover:shadow-2xl"
                >
                  <!-- Visuel -->
                  <div class="aspect-[16/9] relative bg-gradient-to-br from-slate-700 to-slate-900">
                    <div
                      class="absolute inset-0 opacity-60 group-hover:opacity-80 transition-opacity"
                    ></div>

                    <!-- Faux visuel / pattern -->
                    <div
                      class="absolute inset-3 rounded-lg border border-white/10 flex items-center justify-center text-[11px] text-slate-200/80"
                    >
                      <span class="px-2 py-1 rounded-md bg-black/40 backdrop-blur-sm">
                        Preview du module
                      </span>
                    </div>

                    <!-- Badge -->
                    <div
                      v-if="item.badge"
                      class="absolute left-2 top-2 rounded-full bg-pink-600/90 px-2 py-0.5 text-[10px] font-semibold uppercase tracking-wide"
                    >
                      {{ item.badge }}
                    </div>
                  </div>

                  <!-- Infos -->
                  <div class="px-3 py-3 md:px-4 md:py-3 space-y-1">
                    <p class="text-[11px] uppercase tracking-wide text-pink-300/80">
                      {{ item.tag }}
                    </p>
                    <h2 class="text-sm md:text-base font-semibold leading-snug line-clamp-2">
                      {{ item.title }}
                    </h2>
                    <p class="text-[11px] text-slate-400">
                      Niveau :
                      <span class="text-emerald-300">Intermédiaire</span>
                      · 8 leçons
                    </p>
                  </div>
                </div>
              </article>
            </div>
          </div>

          <!-- Petit texte de consigne pour vos étudiant·e·s (facultatif) -->
          <p class="mt-6 text-xs md:text-sm text-slate-400 max-w-xl">
            Objectifs : maîtriser le scroll horizontal, le comportement des éléments
            shrink-0, le snapping (<code>snap-x</code>, <code>snap-start</code>),
            et des micro-animations au survol sans casser le layout mobile.
          </p>
        </div>
      </section>
    </main>
  </template>

  <script setup lang="ts">
  const items = [
    { title: 'Design système en pratique', tag: 'UI / UX', badge: 'Nouveau' },
    { title: 'Refactorisation d’un layout', tag: 'Refacto', badge: 'Populaire' },
    { title: 'Audit responsive complet', tag: 'Responsive', badge: 'À revoir' },
    { title: 'Accessibilité et contrastes', tag: 'A11Y', badge: '' },
    { title: 'Animation & micro-interactions', tag: 'Motion', badge: '🔥' },
    { title: 'Composants réutilisables', tag: 'Architecture', badge: '' },
    { title: 'Refonte mobile first', tag: 'Mobile', badge: 'Focus' },
  ]
  </script>

  <style scoped>
  .no-scrollbar::-webkit-scrollbar {
    display: none;
  }
  .no-scrollbar {
    -ms-overflow-style: none;
    scrollbar-width: none;
  }
  </style>
