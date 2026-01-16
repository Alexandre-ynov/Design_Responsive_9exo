<!-- components/ResponsiveVideoSection.vue — VERSION SOLUTION -->
<template>
    <section class="bg-white">
      <div class="container mx-auto px-4 py-12 md:py-16">
        <div class="flex flex-col lg:flex-row gap-10 lg:items-center">
          <!-- Bloc texte -->
          <div class="lg:w-1/2 order-2 lg:order-1">
            <p class="text-sm font-semibold text-blue-600 mb-2 tracking-wide uppercase">
              Exercice 2 – Section vidéo
            </p>
            <h2 class="text-2xl md:text-3xl font-bold mb-4">
              Présenter une vidéo et des fonctionnalités, sans casser le layout sur mobile.
            </h2>
            <p class="text-gray-600 mb-6 max-w-xl">
              Cette section mélange plusieurs notions de responsive design :
              changement de direction du flex, réorganisation des colonnes,
              bloc vidéo fluide avec ratio fixe, espacement vertical adapté,
              et comportement différent entre mobile et desktop.
            </p>
  
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <div class="mt-1 h-5 w-5 flex items-center justify-center rounded-full bg-blue-100 text-blue-700 text-xs font-semibold">
                  1
                </div>
                <div>
                  <p class="font-semibold">Flex direction responsive</p>
                  <p class="text-sm text-gray-600">
                    Sur mobile, les blocs sont empilés (<code>flex-col</code>),
                    sur desktop ils sont côte à côte (<code>lg:flex-row</code>).
                  </p>
                </div>
              </li>
  
              <li class="flex items-start gap-3">
                <div class="mt-1 h-5 w-5 flex items-center justify-center rounded-full bg-blue-100 text-blue-700 text-xs font-semibold">
                  2
                </div>
                <div>
                  <p class="font-semibold">Ordre différent selon la taille</p>
                  <p class="text-sm text-gray-600">
                    Le texte passe sous la vidéo sur mobile (<code>order-2</code>),
                    mais à gauche de la vidéo sur grand écran (<code>lg:order-1</code>).
                  </p>
                </div>
              </li>
  
              <li class="flex items-start gap-3">
                <div class="mt-1 h-5 w-5 flex items-center justify-center rounded-full bg-blue-100 text-blue-700 text-xs font-semibold">
                  3
                </div>
                <div>
                  <p class="font-semibold">Bloc vidéo avec ratio fixe</p>
                  <p class="text-sm text-gray-600">
                    On utilise <code>aspect-video</code> et <code>object-cover</code> pour
                    garder un ratio propre quel que soit l’écran, sans déformation.
                  </p>
                </div>
              </li>
            </ul>
          </div>
  
          <!-- Bloc vidéo / visuel -->
          <div class="lg:w-1/2 order-1 lg:order-2">
            <div class="rounded-xl overflow-hidden shadow-sm bg-gray-900">
              <div class="aspect-video relative">
                <!-- Dans un vrai projet : iframe YouTube ou composant vidéo -->
                <img
                  src="https://images.pexels.com/photos/1181675/pexels-photo-1181675.jpeg"
                  alt="Exemple de vidéo de cours"
                  class="h-full w-full object-cover"
                />
                <button
                  class="absolute inset-0 m-auto h-14 w-14 rounded-full bg-white/90 flex items-center justify-center shadow-md"
                  aria-label="Lire la vidéo"
                >
                  <span class="ml-0.5 border-l-8 border-t-4 border-b-4 border-l-blue-600 border-t-transparent border-b-transparent"></span>
                </button>
              </div>
  
              <div class="px-4 py-3 border-t border-gray-800 flex items-center justify-between text-xs text-gray-300">
                <span>Cours : Responsive Design · Chapitre 2</span>
                <span>Durée : 08:32</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </template>
  