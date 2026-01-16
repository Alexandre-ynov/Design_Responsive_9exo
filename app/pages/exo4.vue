<!-- components/Exo4-bug.vue — EXO 4 VERSION BUGGÉE -->
<template>
  <section class="bg-slate-100 py-8">
    <!-- Largeur fixe, pas responsive -->
    <div class="mx-auto w-[1200px] bg-white shadow-lg border border-slate-300">
      <!-- Header -->
      <div class="px-10 py-6 border-b border-slate-300 flex items-center justify-between">
        <div>
          <h1 class="text-4xl font-bold text-slate-900">
            Tableau de bord responsive
          </h1>
          <p class="text-xs text-slate-500 mt-1">
            Exercice 4 – Version buggée
          </p>
        </div>
        <!-- Bouton énorme, non adapté mobile -->
        <button class="px-8 py-3 bg-slate-900 text-white text-lg font-semibold rounded-none">
          Nouvelle vue
        </button>
      </div>

      <!-- Barre grise moche + tabs non fonctionnels -->
      <div class="px-10 py-4 border-b-4 border-slate-300">
        <!-- Barre rectangulaire non arrondie, lourde visuellement -->
        <div class="h-2 w-full bg-slate-400 mb-4"></div>

        <!-- Tabs trop espacés, pas scrollables, pas cliquables -->
        <div class="flex flex-row space-x-12 text-sm font-semibold uppercase tracking-wide">
          <button class="pb-3 border-b-4 border-blue-600 text-blue-600">
            Vue principale
          </button>
          <button class="pb-3 border-b-4 border-transparent text-slate-500">
            Détails
          </button>
          <button class="pb-3 border-b-4 border-transparent text-slate-500">
            Performances
          </button>
          <button class="pb-3 border-b-4 border-transparent text-slate-500">
            Paramètres avancés
          </button>
          <button class="pb-3 border-b-4 border-transparent text-slate-500">
            Historique complet des actions
          </button>
        </div>
      </div>

      <!-- Contenu principal figé -->
      <div class="px-10 py-8">
        <!-- Grille forcée à 3 colonnes -->
        <div class="grid grid-cols-3 gap-6 mb-8">
          <!-- Carte 1 -->
          <div class="bg-slate-50 border border-slate-300 h-[220px] p-4">
            <h2 class="text-lg font-bold mb-2">Activité</h2>
            <p class="text-[11px] text-slate-600 mb-2">
              Dernières actions utilisateurs (non tronquées, risque d’overflow).
            </p>
            <ul class="space-y-1 text-[11px] leading-snug">
              <li>• Marc a modifié un layout desktop.</li>
              <li>• Julie a cassé la version mobile sans le savoir.</li>
              <li>• Antoine a poussé en production sans tests.</li>
              <li>• Clara a re-codé la grille en inline-block.</li>
              <li>• Luc a supprimé tous les breakpoints.</li>
              <li>• Etc. etc. etc. etc. etc. etc. etc.</li>
            </ul>
          </div>

          <!-- Carte 2 -->
          <div class="bg-slate-50 border border-slate-300 h-[220px] flex items-center justify-center">
            <div class="w-[400px] text-center">
              <h2 class="text-lg font-bold mb-2">Statistiques</h2>
              <p class="text-[11px] text-slate-600 mb-4">
                Aperçu rapide (non responsive, largeur figée).
              </p>
              <div class="flex justify-between text-xs">
                <div>
                  <p class="font-semibold text-slate-800">Sessions</p>
                  <p>1 248</p>
                </div>
                <div>
                  <p class="font-semibold text-slate-800">Utilisateurs</p>
                  <p>326</p>
                </div>
                <div>
                  <p class="font-semibold text-slate-800">Conversions</p>
                  <p>4,3%</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Carte 3 -->
          <div class="bg-slate-50 border border-slate-300 h-[220px] p-4">
            <h2 class="text-lg font-bold mb-2">Filtres</h2>
            <form class="space-y-2 text-[11px]">
              <div class="flex flex-col">
                <label class="mb-1">Période</label>
                <select class="border border-slate-300 px-2 py-1">
                  <option>7 jours</option>
                  <option>30 jours</option>
                  <option>90 jours</option>
                </select>
              </div>
              <div class="flex flex-col">
                <label class="mb-1">Vue</label>
                <select class="border border-slate-300 px-2 py-1">
                  <option>Desktop</option>
                  <option>Mobile</option>
                  <option>Tablet</option>
                </select>
              </div>
              <div class="flex justify-between">
                <label class="flex items-center space-x-1">
                  <input type="checkbox" class="border-slate-300" />
                  <span>Inclure les erreurs</span>
                </label>
                <label class="flex items-center space-x-1">
                  <input type="checkbox" class="border-slate-300" />
                  <span>Données brutes</span>
                </label>
              </div>
              <button
                type="button"
                class="mt-1 w-full bg-slate-900 text-white py-1.5 text-xs font-semibold rounded-none"
              >
                Appliquer les filtres (non responsive)
              </button>
            </form>
          </div>
        </div>

        <!-- Tableau pas responsive -->
        <div class="border border-slate-300 mb-8">
          <div class="bg-slate-900 text-white px-6 py-3 text-lg font-semibold">
            Détails des événements
          </div>
          <div class="px-6 py-4 text-[11px]">
            <div class="grid grid-cols-4 font-semibold border-b border-slate-300 pb-2 mb-2">
              <div>Date</div>
              <div>Utilisateur</div>
              <div>Action</div>
              <div>Résultat</div>
            </div>
            <div class="grid grid-cols-4 gap-y-2">
              <span>2025-09-12</span>
              <span>Marc</span>
              <span>Modif layout</span>
              <span>Casse mobile</span>

              <span>2025-09-13</span>
              <span>Julie</span>
              <span>Ajout composant tabs avec 14 variantes très longues</span>
              <span>Scroll horizontal forcé</span>

              <span>2025-09-14</span>
              <span>Antoine</span>
              <span>Suppression breakpoints</span>
              <span>Version figée</span>
            </div>
          </div>
        </div>

        <div class="py-4 text-[11px] text-slate-500 text-right">
          Cette vue est volontairement mal conçue pour les petits écrans.
        </div>
      </div>
    </div>
  </section>
</template>
