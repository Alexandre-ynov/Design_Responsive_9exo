<template>
    <section class="bg-slate-100 min-h-screen py-6 px-4 md:py-8">
      <div class="max-w-7xl mx-auto bg-white shadow-lg border border-slate-300 rounded-lg overflow-hidden">
        <!-- Header responsive -->
        <header class="px-4 md:px-8 py-4 border-b border-slate-300 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
          <div class="flex items-center space-x-3">
            <div class="h-10 w-10 bg-slate-900 text-white flex items-center justify-center text-xl font-bold flex-shrink-0">
              E6
            </div>
            <div class="min-w-0">
              <h1 class="text-lg sm:text-xl md:text-2xl font-bold text-slate-900 truncate">
                Masonry & Filtres (correction)
              </h1>
              <p class="text-xs text-slate-500">
                Responsive avec menu et cartes adaptées
              </p>
            </div>
          </div>
  
          <!-- Menu burger (visible sur mobile uniquement) -->
          <button @click="menuOpen = !menuOpen" class="md:hidden flex flex-col justify-center h-6 w-6 space-y-1 self-start sm:self-center flex-shrink-0">
            <span class="h-0.5 w-full bg-slate-900 transition-all" :class="menuOpen ? 'rotate-45 translate-y-1.5' : ''"></span>
            <span class="h-0.5 w-full bg-slate-900 transition-all" :class="menuOpen ? 'opacity-0' : ''"></span>
            <span class="h-0.5 w-full bg-slate-900 transition-all" :class="menuOpen ? '-rotate-45 -translate-y-1.5' : ''"></span>
          </button>
          
          <!-- Menu desktop (masqué sur mobile) -->
          <nav class="hidden md:flex gap-2 lg:gap-4 text-xs md:text-sm font-semibold">
            <a href="#" class="text-slate-900 hover:underline">Accueil</a>
            <a href="#" class="text-slate-500 hover:text-slate-900">Contenus</a>
            <a href="#" class="text-slate-500 hover:text-slate-900">Statistiques</a>
            <a href="#" class="text-slate-500 hover:text-slate-900">Paramètres</a>
          </nav>
        </header>
  
        <!-- Menu mobile (visible uniquement quand ouvert) -->
        <nav v-if="menuOpen" class="md:hidden bg-slate-50 border-b border-slate-300 px-4 py-4 space-y-3">
          <a href="#" class="block text-slate-900 font-semibold hover:underline">Accueil</a>
          <a href="#" class="block text-slate-600 hover:text-slate-900">Contenus</a>
          <a href="#" class="block text-slate-600 hover:text-slate-900">Statistiques</a>
          <a href="#" class="block text-slate-600 hover:text-slate-900">Paramètres</a>
        </nav>
  
        <!-- Barre de filtres responsive -->
        <div class="px-4 md:px-8 py-4 border-b border-slate-300">
          <p class="text-xs text-slate-500 mb-3">
            Filtres contenus — scroll horizontal sur mobile, wrap sur desktop.
          </p>
  
          <!-- Filtres avec scroll horizontal sur mobile -->
          <div class="overflow-x-auto md:overflow-x-visible pb-2 md:pb-0 no-scrollbar">
            <div class="flex gap-2 md:gap-3 text-xs font-semibold uppercase tracking-wide md:flex-wrap">
              <button class="px-3 md:px-4 py-2 bg-slate-900 text-white rounded-md hover:bg-slate-800 transition whitespace-nowrap flex-shrink-0">
                Tous
              </button>
              <button class="px-3 md:px-4 py-2 bg-slate-200 text-slate-700 rounded-md hover:bg-slate-300 transition whitespace-nowrap flex-shrink-0">
                Articles longs
              </button>
              <button class="px-3 md:px-4 py-2 bg-slate-200 text-slate-700 rounded-md hover:bg-slate-300 transition whitespace-nowrap flex-shrink-0">
                Courtes notes
              </button>
              <button class="px-3 md:px-4 py-2 bg-slate-200 text-slate-700 rounded-md hover:bg-slate-300 transition whitespace-nowrap flex-shrink-0">
                Analyses
              </button>
              <button class="px-3 md:px-4 py-2 bg-slate-200 text-slate-700 rounded-md hover:bg-slate-300 transition whitespace-nowrap flex-shrink-0">
                Rapports
              </button>
              <button class="px-3 md:px-4 py-2 bg-slate-200 text-slate-700 rounded-md hover:bg-slate-300 transition whitespace-nowrap flex-shrink-0">
                Mémos
              </button>
              <button class="px-3 md:px-4 py-2 bg-slate-200 text-slate-700 rounded-md hover:bg-slate-300 transition whitespace-nowrap flex-shrink-0">
                Archives
              </button>
            </div>
          </div>
        </div>
  
        <!-- Grille de cartes responsive -->
        <div class="px-4 md:px-8 py-6">
          <h2 class="text-lg md:text-xl font-bold text-slate-900 mb-6">
            Contenus recommandés
          </h2>
  
          <!-- Grille responsive : 1 col mobile, 2 cols tablet, 3 cols desktop -->
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 md:gap-6">
            <article
              v-for="card in cards"
              :key="card.id"
              class="bg-slate-50 border border-slate-200 rounded-lg overflow-hidden flex flex-col hover:shadow-md transition"
            >
              <!-- Image responsive -->
              <div class="h-32 md:h-40 w-full bg-gradient-to-br from-slate-300 to-slate-400"></div>
  
              <div class="p-3 flex flex-col flex-1">
                <p class="text-[10px] md:text-xs uppercase tracking-wide text-slate-500 mb-2">
                  {{ card.category }}
                </p>
                <h3 class="text-sm md:text-base font-semibold text-slate-900 mb-2 line-clamp-2">
                  {{ card.title }}
                </h3>
                <!-- Texte avec ellipsis intelligent -->
                <p class="text-xs md:text-sm text-slate-600 mb-4 line-clamp-2 flex-grow">
                  {{ card.description }}
                </p>
  
                <!-- Graphique amélioré -->
                <div class="mt-auto">
                  <p class="text-xs text-slate-500 mb-2">
                    Engagement
                  </p>
                  <div class="flex gap-1 h-4 w-full">
                    <div class="flex-1 bg-emerald-400 rounded-sm"></div>
                    <div class="flex-1 bg-amber-400 rounded-sm"></div>
                    <div class="flex-1 bg-red-400 rounded-sm"></div>
                    <div class="flex-1 bg-slate-200 rounded-sm"></div>
                  </div>
                </div>
              </div>
            </article>
          </div>
  
          <p class="mt-6 text-xs text-slate-500 text-center">
            Grille responsive avec cartes adaptées à tous les appareils
          </p>
        </div>
      </div>
    </section>
  </template>
  
  <script setup lang="ts">
import { ref } from 'vue'

const menuOpen = ref(false)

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

<style scoped>
.no-scrollbar::-webkit-scrollbar { display: none; }
.no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
</style>