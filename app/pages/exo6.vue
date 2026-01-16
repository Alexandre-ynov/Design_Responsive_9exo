<!-- components/Exo6-bug.vue — EXO 6 VERSION BUGGÉE -->
<template>
    <section class="bg-slate-100 py-6">
      <div class="mx-auto w-[1200px] bg-white shadow-lg border border-slate-300">
        <!-- Header non responsive -->
        <header class="px-8 py-4 border-b border-slate-300 flex items-center justify-between">
          <div class="flex items-center space-x-3">
            <div class="h-10 w-10 bg-slate-900 text-white flex items-center justify-center text-xl font-bold">
              E6
            </div>
            <div>
              <h1 class="text-2xl font-bold text-slate-900">
                Masonry & Filtres (bug)
              </h1>
              <p class="text-xs text-slate-500">
                Menu, chips et cartes cassés sur mobile
              </p>
            </div>
          </div>
  
          <!-- Faux hamburger inutile + menu toujours affiché -->
          <div class="flex items-center space-x-6">
            <button class="flex flex-col justify-between h-6 w-6">
              <span class="h-[3px] w-full bg-slate-900"></span>
              <span class="h-[3px] w-full bg-slate-900"></span>
              <span class="h-[3px] w-full bg-slate-900"></span>
            </button>
            <nav class="flex space-x-6 text-sm font-semibold">
              <a href="#" class="text-slate-900">Accueil</a>
              <a href="#" class="text-slate-500">Contenus</a>
              <a href="#" class="text-slate-500">Statistiques</a>
              <a href="#" class="text-slate-500">Paramètres</a>
            </nav>
          </div>
        </header>
  
        <!-- Barre de filtres moche / non responsive -->
        <div class="px-8 py-4 border-b border-slate-300">
          <p class="text-xs text-slate-500 mb-2">
            Filtres contenus (ligne cassée sur petit écran)
          </p>
  
          <!-- ERREUR : pas de scroll, pas de wrap propre, espace énorme -->
          <div class="flex flex-row space-x-6 text-xs font-semibold uppercase tracking-wide">
            <button class="px-4 py-2 bg-slate-900 text-white rounded-none">
              Tous
            </button>
            <button class="px-4 py-2 bg-slate-200 text-slate-700 rounded-none">
              Articles longs
            </button>
            <button class="px-4 py-2 bg-slate-200 text-slate-700 rounded-none">
              Courtes notes
            </button>
            <button class="px-4 py-2 bg-slate-200 text-slate-700 rounded-none">
              Analyses
            </button>
            <button class="px-4 py-2 bg-slate-200 text-slate-700 rounded-none">
              Rapports détaillés
            </button>
            <button class="px-4 py-2 bg-slate-200 text-slate-700 rounded-none">
              Archives très très longues
            </button>
          </div>
        </div>
  
        <!-- Grille de cartes : pas de masonry, hauteurs fixes -->
        <div class="px-8 py-6">
          <h2 class="text-lg font-bold text-slate-900 mb-4">
            Contenus recommandés
          </h2>
  
          <!-- ERREUR : grid figée en 3 colonnes, sans breakpoints -->
          <div class="grid grid-cols-3 gap-6">
            <article
              v-for="card in cards"
              :key="card.id"
              class="bg-slate-50 border border-slate-200 h-[260px] flex flex-col"
            >
              <!-- Image fixe -->
              <div class="h-[110px] w-full bg-slate-300"></div>
  
              <div class="p-3 flex flex-col flex-1">
                <p class="text-[11px] uppercase tracking-wide text-slate-500 mb-1">
                  {{ card.category }}
                </p>
                <h3 class="text-sm font-semibold text-slate-900 mb-1 truncate">
                  {{ card.title }}
                </h3>
                <!-- ERREUR : texte toujours tronqué -->
                <p class="text-[11px] text-slate-600 mb-2 truncate">
                  {{ card.description }}
                </p>
  
                <!-- Pseudo “graphique” mal fait -->
                <div class="mt-auto">
                  <p class="text-[10px] text-slate-500 mb-1">
                    Engagement
                  </p>
                  <div class="flex h-6 w-full border border-slate-300">
                    <div class="flex-1 bg-emerald-400"></div>
                    <div class="flex-1 bg-amber-400"></div>
                    <div class="flex-1 bg-red-400"></div>
                    <div class="flex-1 bg-slate-200"></div>
                  </div>
                </div>
              </div>
            </article>
          </div>
  
          <p class="mt-4 text-[11px] text-slate-500">
            Sur mobile, cette grille devient illisible : colonnes trop nombreuses, hauteurs
            figées, texte coupé.
          </p>
        </div>
      </div>
    </section>
  </template>
  
  <script setup lang="ts">
  const cards = [
    {
      id: 1,
      title: 'Analyse approfondie de la navigation mobile dans les médias politiques',
      category: 'Analyse',
      description:
        'Un tour d’horizon des patterns de navigation mobile utilisés par les grands médias politiques, avec un focus sur l’ergonomie.',
    },
    {
      id: 2,
      title: 'Résumé quotidien des flux de dépêches',
      category: 'Note courte',
      description:
        'Une synthèse très courte des flux de dépêches reçus sur les dernières 24h, filtrée par pertinence.',
    },
    {
      id: 3,
      title: 'Rapport mensuel de performance éditoriale',
      category: 'Rapport',
      description:
        'Visualisation des volumes de publication, engagement, temps de lecture, et répartition par thématique.',
    },
    {
      id: 4,
      title: 'Étude comparative des newsletters politiques',
      category: 'Analyse',
      description:
        'Comparaison des formats, des fréquences d’envoi, et des niveaux d’engagement sur plusieurs newsletters.',
    },
    {
      id: 5,
      title: 'Fiche mémo : bonnes pratiques responsive',
      category: 'Mémo',
      description:
        'Une fiche synthétique pour se rappeler des pièges classiques en responsive design sur des pages riches en contenu.',
    },
    {
      id: 6,
      title: 'Archive : premiers prototypes de PolitWire',
      category: 'Archive',
      description:
        'Retour sur les tout premiers prototypes de la plateforme, avec captures d’écran et commentaires.',
    },
  ]
  </script>
  