<template>
    <section class="bg-white">
      <!-- ERREUR : pas de container, largeur fixe -->
      <div class="container mx-auto px-4 py-8 md:max-w-4xl md:py-10 lg:max-w-5xl lg:py12">
        <!-- ERREUR : flex en ligne uniquement, jamais de colonne sur mobile -->
        <div class="flex flex-col items-stretch gap-10 md:flex-row md:gap-20">
          <!-- Bloc texte -->
          <div class="w-full md:w-1/2">
            <p class="text-sm font-semibold text-blue-600 mb-2 tracking-wide uppercase">
              Exercice 2 – Section vidéo
            </p>
            <!-- ERREUR : titre très grand sans breakpoints -->
            <h2 class="text-xl md:text-2xl lg:text-3xl font-bold mb-4">
              Présenter une vidéo et des fonctionnalités, sans casser le layout sur mobile.
            </h2>
            <!-- ERREUR : paragraphe sur largeur fixe → overflow sur petits écrans -->
            <p class="text-gray-600 mb-6 w-full">
              Cette section mélange plusieurs notions de responsive design : flex, vidéo,
              et mise en page. Mais ici, la mise en page est figée pour les grands écrans,
              ce qui pose problème sur mobile.
            </p>

            <!-- ERREUR : espacement horizontal entre les items alors qu'ils sont en colonne -->
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <div class="mt-1 h-5 w-5 flex items-center shrink-0 justify-center rounded-full bg-blue-100 text-blue-700 text-xs font-semibold">
                  1
                </div>
                <!-- ERREUR : pas d'espace entre le rond et le texte sur petites tailles -->
                <div>
                  <p class="font-semibold">Flex direction figée</p>
                  <p class="text-sm text-gray-600">
                    Les blocs restent toujours côte à côte, même sur un écran très étroit.
                  </p>
                </div>
              </li>

              <li class="flex items-start gap-3">
                <div class="mt-1 h-5 w-5 flex items-center shrink-0 justify-center rounded-full bg-blue-100 text-blue-700 text-xs font-semibold">
                  2
                </div>
                <div>
                  <p class="font-semibold">Ordre unique</p>
                  <p class="text-sm text-gray-600">
                    Impossible de faire passer la vidéo au-dessus ou au-dessous du texte
                    selon la taille de l’écran.
                  </p>
                </div>
              </li>

              <li class="flex items-start gap-3">
                <div class="mt-1 h-5 w-5 flex items-center justify-center shrink-0 rounded-full bg-blue-100 text-blue-700 text-xs font-semibold">
                  3
                </div>
                <div>
                  <p class="font-semibold">Vidéo non responsive</p>
                  <p class="text-sm text-gray-600">
                    Le bloc vidéo utilise une hauteur et une largeur fixes, ce qui casse
                    la mise en page sur mobile.
                  </p>
                </div>
              </li>
            </ul>
          </div>

          <!-- Bloc vidéo / visuel -->
          <div class="md:w-1/2 lg:max-w-xl">
            <!-- ERREUR : pas de aspect-video, tailles fixes -->
            <div class="bg-gray-900 shadow-md rounded-none">
              <div class="relative" style="height: 320px; width: 100%;">
                <img
                  src="https://images.pexels.com/photos/1181675/pexels-photo-1181675.jpeg"
                  alt="Exemple de vidéo de cours"
                  class="w-full h-full object-cover"
                />
                <!-- Bouton play un peu arbitraire, sans centrage propre -->
                <button
                  class="absolute inset-1 m-auto h-10 w-10 rounded-full bg-white/80 flex items-center justify-center hover:cursor-pointer shadow-md"
                  aria-label="Lire la vidéo"
                >
                  <span class="ml-0.5 border-l-8 border-t-3 border-b-4 border-l-blue-600 border-t-transparent border-b-transparent"></span>
                </button>
              </div>

              <!-- ERREUR : texte petit mais collé, sans padding horizontal -->
              <div class="py-2 px-4 text-xs text-gray-300 flex justify-between">
                <span>Cours : Responsive Design · Chapitre 2</span>
                <span>Durée : 08:32</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </template>
