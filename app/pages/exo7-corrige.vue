<template>
    <main class="bg-slate-100 min-h-screen py-6 px-4 md:py-8">
      <div class="max-w-6xl mx-auto bg-white shadow-lg border border-slate-300 rounded-lg overflow-hidden">
        <!-- Hero avec grosse image directement chargée -->
        <header class="flex flex-col md:flex-row">
          <div class="flex-1 p-4 md:p-6">
            <h1 class="text-2xl md:text-3xl font-bold text-slate-900 mb-2">
              Exercice 7 – Page non optimisée
            </h1>
            <p class="text-sm text-slate-600 mb-4">
              Cette page charge toutes ses images en même temps, même celles tout en bas.
              Objectif de l’exercice : la rendre plus performante au chargement.
            </p>
            <p class="text-xs text-slate-500">
              Imaginez un contexte mobile avec un réseau lent : cette approche pose problème.
            </p>
          </div>
          <div class="flex-1">
            <!-- ERREUR : grande image chargée immédiatement, quelle que soit la position -->
            <img
              src="https://images.pexels.com/photos/2706379/pexels-photo-2706379.jpeg"
              alt="Illustration hero"
              class="w-full h-full object-cover"
            />
          </div>
        </header>
  
        <!-- Section de cartes avec beaucoup d'images -->
        <section class="px-4 md:px-6 py-6 md:py-8">
          <h2 class="text-lg md:text-xl font-semibold text-slate-900 mb-4">
            Articles & contenus (tout chargé d’un coup)
          </h2>
  
          <!-- ERREUR : grid figée, mais surtout aucune image lazy -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6">
            <article
              v-for="item in items"
              :key="item.id"
              class="bg-slate-50 border border-slate-200 flex flex-col"
            >
              <img
                :src="item.image"
                :alt="item.title"
                class="w-full h-32 md:h-40 object-cover"
              />
              <div class="p-3 md:p-4 flex flex-col flex-1">
                <p class="text-[11px] uppercase tracking-wide text-slate-500">
                  {{ item.category }}
                </p>
                <h3 class="text-sm font-semibold text-slate-900 mb-1">
                  {{ item.title }}
                </h3>
                <p class="text-xs text-slate-600 flex-1">
                  {{ item.description }}
                </p>
                <p class="text-[11px] text-slate-500 mt-2">
                  Temps de lecture : {{ item.readTime }} min
                </p>
              </div>
            </article>
          </div>
        </section>
  
        <!-- Section lourde tout en bas, mais déjà chargée -->
        <section class="px-4 md:px-6 pb-6 md:pb-8 border-t border-slate-200 pt-6">
          <h2 class="text-lg md:text-xl font-semibold text-slate-900 mb-3">
            Section “analyses lourdes”
          </h2>
          <p class="text-sm text-slate-600 mb-4">
            Même cette section située tout en bas de la page charge immédiatement ses images
            et son contenu. Il n’y a aucune forme de lazy loading ou de logique progressive.
          </p>
  
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 md:gap-4">
            <div class="bg-slate-50 border border-slate-200 p-3 md:p-4 flex flex-col sm:flex-row gap-3">
              <img
                src="https://images.pexels.com/photos/6476584/pexels-photo-6476584.jpeg"
                alt="Analyse 1"
                class="w-full sm:w-24 h-32 sm:h-20 object-cover rounded flex-shrink-0"
              />
              <div>
                <h3 class="text-sm font-semibold mb-1">
                  Rapport détaillé sur les temps de chargement
                </h3>
                <p class="text-xs text-slate-600">
                  Étude complète des temps de chargement sur différentes configurations réseau
                  et devices.
                </p>
              </div>
            </div>
  
            <div class="bg-slate-50 border border-slate-200 p-3 md:p-4 flex flex-col sm:flex-row gap-3">
              <img
                src="https://images.pexels.com/photos/6476589/pexels-photo-6476589.jpeg"
                alt="Analyse 2"
                class="w-full sm:w-24 h-32 sm:h-20 object-cover rounded flex-shrink-0"
              />
              <div>
                <h3 class="text-sm font-semibold mb-1">
                  Comparaison des stratégies de lazy loading
                </h3>
                <p class="text-xs text-slate-600">
                  Panorama des approches possibles pour différer le chargement des ressources
                  non critiques.
                </p>
              </div>
            </div>
          </div>
  
          <p class="mt-4 text-[11px] text-slate-500 text-right">
            Cette version est volontairement naïve en termes de performance.
          </p>
        </section>
      </div>
    </main>
  </template>
  
  <script setup lang="ts">
  const items = [
    {
      id: 1,
      title: 'Observer le comportement des utilisateurs sur mobile',
      category: 'Analyse',
      description:
        'Comment la latence et la lenteur de chargement impactent les taux de rebond sur les pages riches.',
      readTime: 7,
      image: 'https://images.pexels.com/photos/1181671/pexels-photo-1181671.jpeg',
    },
    {
      id: 2,
      title: 'Comprendre les priorités de chargement',
      category: 'Performance',
      description:
        'Décider quelles ressources doivent être chargées immédiatement, et lesquelles peuvent attendre.',
      readTime: 5,
      image: 'https://images.pexels.com/photos/1181467/pexels-photo-1181467.jpeg',
    },
    {
      id: 3,
      title: 'Structurer une homepage orientée performance',
      category: 'Design',
      description:
        'Réorganiser le contenu pour limiter le poids de la partie visible au premier rendu.',
      readTime: 6,
      image: 'https://images.pexels.com/photos/196655/pexels-photo-196655.jpeg',
    },
    {
      id: 4,
      title: 'Quand le lazy loading devient indispensable',
      category: 'Performance',
      description:
        'Cas concrets où le lazy loading d’images et de sections lourdes change radicalement l’expérience.',
      readTime: 4,
      image: 'https://images.pexels.com/photos/196644/pexels-photo-196644.jpeg',
    },
    {
      id: 5,
      title: 'Éviter les pièges du faux “infinite scroll”',
      category: 'UX',
      description:
        'Comprendre quand la charge progressive est utile, et quand elle complique l’expérience.',
      readTime: 8,
      image: 'https://images.pexels.com/photos/1181263/pexels-photo-1181263.jpeg',
    },
    {
      id: 6,
      title: 'Construire des pages pédagogiques performantes',
      category: 'Pédagogie',
      description:
        'Appliquer ces principes dans des contextes d’enseignement, comme vos exercices de responsive.',
      readTime: 9,
      image: 'https://images.pexels.com/photos/1181675/pexels-photo-1181675.jpeg',
    },
  ]
  </script>
  