<script setup lang="ts">
import { ref } from 'vue'

const mobileOpen = ref(false)
const toggleMobileMenu = () => {
  mobileOpen.value = !mobileOpen.value
}
const closeMobileMenu = () => {
  mobileOpen.value = false
}
</script>

<!-- pages/index.vue — VERSION OK (responsive) -->
<template>
    <div class="min-h-screen flex flex-col bg-gray-50">
      <!-- Header -->
      <header class="bg-white shadow-sm">
        <nav class="container mx-auto px-4 py-4 flex flex-row items-center justify-between relative">
          <div class="flex items-center space-x-2">
            <span class="inline-flex h-8 w-8 items-center justify-center rounded-full bg-blue-600 text-white font-bold">
              R
            </span>
            <span class="font-semibold text-lg">Réparer ce site</span>
          </div>

          <!-- Menu desktop -->
          <ul class="hidden md:flex items-center space-x-6 text-sm">
            <li><a href="#" class="hover:text-blue-600">Accueil</a></li>
            <li><a href="#" class="hover:text-blue-600">Exercice</a></li>
            <li><a href="#" class="hover:text-blue-600">Ressources</a></li>
          </ul>

          <!-- Faux bouton menu mobile (pour l’exemple) -->
          <button
            type="button"
            class="md:hidden inline-flex items-center justify-center border rounded-md px-3 py-2 text-sm shadow-sm bg-white ml-auto"
            @click="toggleMobileMenu"
            :aria-expanded="mobileOpen"
            aria-controls="mobile-nav"
          >
            {{ mobileOpen ? 'Fermer' : 'Menu' }}
          </button>

          <!-- Menu mobile -->
          <div
            v-if="mobileOpen"
            id="mobile-nav"
            class="md:hidden absolute left-4 right-4 top-full mt-3 bg-white border border-gray-200 rounded-lg shadow-lg"
          >
            <ul class="flex flex-col divide-y divide-gray-100 text-sm">
              <li><a href="#" class="block px-4 py-3 hover:bg-gray-50" @click="closeMobileMenu">Accueil</a></li>
              <li><a href="#" class="block px-4 py-3 hover:bg-gray-50" @click="closeMobileMenu">Exercice</a></li>
              <li><a href="#" class="block px-4 py-3 hover:bg-gray-50" @click="closeMobileMenu">Ressources</a></li>
            </ul>
          </div>
        </nav>
      </header>

      <!-- Hero -->
      <main class="flex-1">
        <section class="bg-gradient-to-b from-blue-50 to-gray-50">
          <div class="container mx-auto px-4 py-12 md:py-16 lg:py-20 grid grid-cols-1 md:grid-cols-2 gap-10 items-center">
            <div>
              <h1 class="text-3xl md:text-4xl lg:text-5xl font-bold tracking-tight mb-4">
                Apprenez le responsive en
                <span class="text-blue-600">réparant un vrai site</span>.
              </h1>
              <p class="text-gray-600 mb-6 max-w-xl">
                Ce mini-projet Nuxt + Tailwind vous montre un site proprement responsive,
                puis une version cassée. Votre mission : trouver et corriger les erreurs
                de mise en page sur mobile et tablette.
              </p>
              <div class="flex flex-wrap gap-3">
                <button class="inline-flex items-center justify-center px-5 py-2.5 rounded-md bg-blue-600 text-white text-sm font-medium hover:bg-blue-700 transition w-full sm:w-auto">
                  Voir la version à réparer
                </button>
                <button class="inline-flex items-center justify-center px-5 py-2.5 rounded-md border border-gray-300 text-sm font-medium hover:bg-gray-100 transition w-full sm:w-auto">
                  Documentation de l’exercice
                </button>
              </div>
            </div>

            <div class="bg-white shadow-sm rounded-xl p-4 md:p-6 lg:p-8 w-full max-w-md mx-auto">
              <div class="text-xs font-medium text-gray-500 mb-2">Aperçu maquette</div>
              <div class="overflow-x-auto">
                <div class="rounded-lg border border-dashed border-gray-200 p-4 space-y-3 min-w-[360px] sm:min-w-0">
                  <div class="h-4 w-32 bg-gray-200 rounded"></div>
                  <div class="h-6 w-48 bg-gray-200 rounded"></div>
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
                    <div class="h-16 bg-gray-100 rounded"></div>
                    <div class="h-16 bg-gray-100 rounded"></div>
                  </div>
                  <div class="h-24 bg-gray-100 rounded"></div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- Cartes -->
        <section class="container mx-auto px-4 py-12 md:py-16">
          <h2 class="text-2xl md:text-3xl font-semibold mb-6">
            Tout est une histoire de css ?
          </h2>

          <div class="grid gap-6 grid-cols-1 sm:grid-cols-2 lg:grid-cols-3">
            <article class="bg-white rounded-xl shadow-sm p-6 flex flex-col">
              <h3 class="font-semibold mb-2">Grilles responsive</h3>
              <p class="text-sm text-gray-600 mb-4">
                Comprendre comment passer d’une colonne sur mobile à plusieurs colonnes
                sur écran plus large, avec les classes Tailwind <code>grid-cols-*</code> et
                les préfixes <code>sm:</code>, <code>md:</code>, <code>lg:</code>.
              </p>
              <span class="mt-auto inline-flex text-xs px-2 py-1 rounded-full bg-blue-50 text-blue-700">
                grid / breakpoints
              </span>
            </article>

            <article class="bg-white rounded-xl shadow-sm p-6 flex flex-col">
              <h3 class="font-semibold mb-2">Largeurs et débordements</h3>
              <p class="text-sm text-gray-600 mb-4">
                Repérer les largeurs fixes qui cassent la mise en page, éviter
                les scrolls horizontaux inutiles, et utiliser <code>w-full</code> et
                les conteneurs adaptés.
              </p>
              <span class="mt-auto inline-flex text-xs px-2 py-1 rounded-full bg-green-50 text-green-700">
                width / overflow
              </span>
            </article>

            <article class="bg-white rounded-xl shadow-sm p-6 flex flex-col">
              <h3 class="font-semibold mb-2">Typographie adaptée</h3>
              <p class="text-sm text-gray-600 mb-4">
                Ajuster la taille des titres et des textes selon la taille d’écran,
                pour éviter les titres qui débordent ou deviennent illisibles sur mobile.
              </p>
              <span class="mt-auto inline-flex text-xs px-2 py-1 rounded-full bg-purple-50 text-purple-700">
                text / responsive
              </span>
            </article>
          </div>
        </section>
      </main>

      <!-- Footer -->
      <footer class="bg-gray-900 text-gray-400 text-sm">
        <div class="container mx-auto px-4 py-6 flex flex-col md:flex-row items-center justify-between gap-3">
          <p>© {{ new Date().getFullYear() }} – Exercice “Réparer ce site”.</p>
          <p class="text-xs">
            Stack : Nuxt 3 · Tailwind CSS · GitHub
          </p>
        </div>
      </footer>
    </div>
  </template>
