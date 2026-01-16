<!-- pages/exo3.vue — EXO 3 VERSION BUGGÉE -->
<template>
    <main class="min-h-screen bg-slate-950 text-slate-100">
      <section class="bg-slate-950 text-slate-100">
        <!-- ERREUR : largeur fixe, pas de container responsive -->
        <div class="mx-auto w-[1200px] py-8">
          <div class="flex items-center justify-between mb-6">
            <h1 class="text-3xl font-bold">
              Exercice 3 · Rangée type Netflix
            </h1>
            <!-- ERREUR : badge non adapté au mobile, pas de responsivité -->
            <span
              class="inline-flex items-center rounded-full bg-emerald-500 px-4 py-2 text-sm font-semibold"
            >
              Carrousel horizontal
            </span>
          </div>
  
          <!-- ERREUR : flex-wrap au lieu de scroll horizontal -->
          <!-- ERREUR : pas de overflow-x-auto → les cartes “débordent” juste sur petit écran -->
          <div class="flex flex-wrap gap-4 pb-4">
            <article
              v-for="(item, index) in items"
              :key="index"
              class="relative w-[260px] h-[180px] bg-slate-900 rounded-lg overflow-hidden cursor-pointer transition-all duration-700 hover:scale-110 hover:rotate-1"
            >
              <!-- ERREUR : pas de gestion de ratio, juste une hauteur fixe -->
              <div class="w-full h-[120px] bg-slate-700 relative">
                <div class="absolute inset-0 opacity-70 bg-gradient-to-br from-slate-600 to-slate-900"></div>
                <p class="absolute bottom-2 left-2 text-xs font-semibold">
                  {{ item.tag }}
                </p>
              </div>
  
              <div class="p-2 space-y-1 text-[11px]">
                <p class="uppercase tracking-wide text-pink-300">
                  {{ item.tag }}
                </p>
                <h2 class="font-semibold leading-tight">
                  {{ item.title }}
                </h2>
                <!-- ERREUR : texte minuscule et collé -->
                <p class="text-[10px] text-slate-400">
                  Niveau intermédiaire · 8 leçons
                </p>
              </div>
  
              <!-- ERREUR : badge un peu “jeté” en dehors du flux -->
              <div
                v-if="item.badge"
                class="absolute -top-2 right-2 bg-pink-600 text-[10px] font-bold px-2 py-1 rounded-full"
              >
                {{ item.badge }}
              </div>
            </article>
          </div>
  
          <p class="mt-4 text-xs text-slate-400">
            Ici, la rangée semble correcte sur grand écran, mais casse complètement sur mobile :
            les cartes passent simplement à la ligne, il n’y a pas de scroll horizontal ni de snapping.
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
  