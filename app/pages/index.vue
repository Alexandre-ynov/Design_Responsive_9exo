<!-- pages/index.vue -->
<template>
    <main class="min-h-screen bg-gray-50 flex items-center justify-center">
      <div class="max-w-md w-full space-y-8 p-6 md:p-8">
        <h1 class="text-3xl md:text-4xl font-bold text-center">
          Réparer ce site
        </h1>
  
        <p class="text-center text-gray-600 text-sm md:text-base">
          Choisissez un exercice pour afficher la version buggée et trouver la solution
          correspondante. Idéal pour travailler le responsive design étape par étape.
        </p>
  
        <nav class="space-y-4">
          <!-- Exo1 -->
          <NuxtLink
            to="/exo1"
            class="block w-full px-4 py-3 bg-white shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-gray-100 transition"
          >
            Exercice 1 – Layout de base
          </NuxtLink>
          <!-- Exo1 ma correction-->
          <NuxtLink
            to="/exo1-corrige"
            class="block w-full px-4 py-3 bg-green-500 shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-green-700 transition"
          >
            Exercice 1 – correction
          </NuxtLink>
          

          <!-- Exo2 -->
          <NuxtLink
            to="/exo2"
            class="block w-full px-4 py-3 bg-white shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-gray-100 transition"
          >
            Exercice 2 – Vidéo & contenu
          </NuxtLink>
          <!-- Exo2 ma correction-->
          <NuxtLink
            to="/exo2-corrige"
            class="block w-full px-4 py-3 bg-green-500 shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-green-700 transition"
          >
            Exercice 2 – correction
          </NuxtLink>
  
          <!-- Exo3 -->
          <NuxtLink
            to="/exo3"
            class="block w-full px-4 py-3 bg-white shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-gray-100 transition"
          >
            Exercice 3 – Rangée Netflix
          </NuxtLink>

          <!-- Exo3 ma correction-->
          <NuxtLink
            to="/exo3-corrige"
            class="block w-full px-4 py-3 bg-green-500 shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-green-700 transition"
          >
            Exercice 3 – correction
          </NuxtLink>

          <!-- Exo4 -->
          <NuxtLink
            to="/exo4"
            class="block w-full px-4 py-3 bg-white shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-gray-100 transition"
          >
            Exercice 4 – Tableau de bord responsive
          </NuxtLink>

          <!-- Exo4 ma correction-->
          <NuxtLink
            to="/exo4-corrige"
            class="block w-full px-4 py-3 bg-green-500 shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-green-700 transition"
          >
            Exercice 4 – correction
          </NuxtLink>

          <!-- Exo5 -->

          <NuxtLink
            to="/exo5"
            class="block w-full px-4 py-3 bg-white shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-gray-100 transition"
          >
            Exercice 5 – Sticky + avatars complètement ratés
          </NuxtLink>

          <!-- Exo5 ma correction-->
          <NuxtLink
            to="/exo5-corrige"
            class="block w-full px-4 py-3 bg-green-500 shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-green-700 transition"
          >
            Exercice 5 – correction
          </NuxtLink>

          <!-- Exo6 -->

          <NuxtLink
            to="/exo6"
            class="block w-full px-4 py-3 bg-white shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-gray-100 transition"
          >
            Exercice 6 – Masonry & Filtres
          </NuxtLink>
          <!-- Exo6 ma correction-->
          <NuxtLink
            to="/exo6-corrige"
            class="block w-full px-4 py-3 bg-green-500 shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-green-700 transition"
          >
            Exercice 6 – correction
          </NuxtLink>
          

          <!-- Exo7 -->

          <NuxtLink
            to="/exo7"
            class="block w-full px-4 py-3 bg-white shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-gray-100 transition"
          >
            Exercice 7 – Lazy + contenu progressif
          </NuxtLink>
          <!-- Exo7 ma correction-->
          <NuxtLink
            to="/exo7-corrige"
            class="block w-full px-4 py-3 bg-green-500 shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-green-700 transition"
          >
            Exercice 7 – correction
          </NuxtLink>
         

          <!-- Exo8 -->

          <NuxtLink
            to="/exo8"
            class="block w-full px-4 py-3 bg-white shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-gray-100 transition"
          >
            Exercice 8 – Accordéon
          </NuxtLink>
          <!-- Exo8 ma correction-->
          <NuxtLink
            to="/exo8-corrige"
            class="block w-full px-4 py-3 bg-green-500 shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-green-700 transition"
          >
            Exercice 8 – correction
          </NuxtLink>

           <!-- Exo9 -->

          <NuxtLink
            to="/exo9"
            class="block w-full px-4 py-3 bg-white shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-gray-100 transition"
          >
            Exercice 9 – Journal d'activité non-optimisé
          </NuxtLink>
          <!-- Exo9 ma correction-->
          <NuxtLink
            to="/exo9-corrige"
            class="block w-full px-4 py-3 bg-green-500 shadow-sm rounded-lg text-center font-semibold border border-gray-200 hover:bg-green-700 transition"
          >
            Exercice 9 – correction
          </NuxtLink>
         
        </nav>
  
        <p class="text-center text-xs text-gray-400">
          Nuxt 3 · Tailwind CSS · Exercices “Réparer ce site”
        </p>
      </div>
    </main>
  </template>
<script setup lang="ts">
</script>