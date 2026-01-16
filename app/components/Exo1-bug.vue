<!-- pages/index.vue — VERSION BUGGÉE (à réparer) -->
<template>
    <!-- ERREUR 1 : layout centré mais largeur fixe, pas responsive -->
    <div class="min-h-screen flex flex-col bg-gray-50">
      <!-- Header avec largeur fixe -->
      <header class="bg-white shadow-sm">
        <nav class="mx-auto w-[1200px] px-4 py-4 flex items-center justify-between">
          <div class="flex items-center space-x-2">
            <span class="h-10 w-10 justify-center rounded-full bg-blue-600 text-white font-bold text-xl">
              R
            </span>
            <!-- ERREUR 2 : titre énorme sur mobile -->
            <span class="font-semibold text-3xl">
              Réparer ce site
            </span>
          </div>
  
          <!-- Menu toujours visible, même sur mobile -->
          <ul class="flex items-center space-x-8 text-base">
            <li><a href="#" class="hover:text-blue-600">Accueil</a></li>
            <li><a href="#" class="hover:text-blue-600">Exercice</a></li>
            <li><a href="#" class="hover:text-blue-600">Ressources</a></li>
          </ul>
        </nav>
      </header>
  
      <main class="flex-1">
        <!-- Hero avec largeur fixe et pas de padding mobile -->
        <section class="bg-gradient-to-b from-blue-50 to-gray-50">
          <div class="mx-auto w-[1200px] py-8 grid gap-10 grid-cols-2 items-center">
            <div>
              <!-- ERREUR 3 : titre trop gros + pas de breakpoints -->
              <h1 class="text-5xl font-extrabold tracking-tight mb-4 leading-tight">
                Apprenez le responsive en réparant un vrai site.
              </h1>
              <!-- ERREUR 4 : texte sur largeur fixe → overflow sur petit écran -->
              <p class="text-gray-600 mb-6 w-[700px]">
                Ce mini-projet Nuxt + Tailwind vous montre un site proprement responsive,
                puis une version cassée. Votre mission : trouver et corriger les erreurs
                de mise en page sur mobile et tablette.
              </p>
              <div class="flex gap-4">
                <button class="inline-flex items-center justify-center mx-8 my-3  bg-blue-600  text-base font-medium">
                  Voir la version à réparer
                </button>
                <button class="inline-flex items-center justify-center mx-8 my-3 border border-gray-300 text-base font-medium">
                  Documentation
                </button>
              </div>
            </div>
  
            <!-- ERREUR 5 : carte non responsive, largeur/hauteur fixes -->
            <div class="bg-white shadow-md rounded-none p-8 w-[500px] h-[300px]">
              <div class="text-xs font-medium text-gray-500 mb-2">Aperçu maquette</div>
              <div class="border border-gray-300 p-4 space-y-3">
                <div class="h-4 w-40 bg-gray-200"></div>
                <div class="h-6 w-64 bg-gray-200"></div>
                <div class="grid grid-cols-2 gap-3 pt-2">
                  <div class="h-16 bg-gray-100"></div>
                  <div class="h-16 bg-gray-100"></div>
                </div>
                <div class="h-24 bg-gray-100"></div>
              </div>
            </div>
          </div>
        </section>
  
        <!-- Section cartes -->
        <section class="mx-auto w-[1200px] py-10">
          <h2 class="text-3xl font-semibold mb-6">
            Tout est une histoire de css ?
          </h2>
  
          <!-- ERREUR 6 : grille forcée en 3 colonnes sur TOUTES les tailles -->
          <div class="grid gap-6 grid-cols-3">
            <article class="bg-white p-6 shadow-md">
              <h3 class="font-semibold mb-2">Grilles responsive</h3>
              <!-- ERREUR 7 : texte long sans marges ni contrôle -->
              <p class="text-sm text-gray-600">
                Comprendre comment passer d’une colonne sur mobile à plusieurs colonnes
                sur écran plus large, avec les classes Tailwind grid-cols-* et les
                préfixes sm:, md:, lg:. Ce texte est volontairement un peu plus long pour
                montrer le manque d’aération sur les petits écrans, surtout quand la
                largeur de la colonne ne s’adapte pas.
              </p>
            </article>
  
            <article class="bg-white p-6 shadow-md">
              <h3 class="font-semibold mb-2">Largeurs et débordements</h3>
              <p class="text-sm text-gray-600">
                Repérer les largeurs fixes qui cassent la mise en page, éviter les scrolls
                horizontaux inutiles, et utiliser w-full et les conteneurs adaptés.
              </p>
            </article>
  
            <article class="bg-white p-6 shadow-md">
              <h3 class="font-semibold mb-2">Typographie adaptée</h3>
              <p class="text-sm text-gray-600">
                Ajuster la taille des titres et des textes selon la taille d’écran,
                pour éviter les titres qui débordent ou deviennent illisibles sur mobile.
              </p>
            </article>
          </div>
        </section>
      </main>
  
      <!-- Footer avec largeur fixe -->
      <footer class="bg-gray-900 text-gray-400 text-sm">
        <div class="mx-auto w-[1200px] py-6 flex items-center justify-between">
          <p>© {{ new Date().getFullYear() }} – Exercice “Réparer ce site”.</p>
          <p class="text-xs">
            Stack : Nuxt 3 · Tailwind CSS · GitHub
          </p>
        </div>
      </footer>
    </div>
  </template>
  