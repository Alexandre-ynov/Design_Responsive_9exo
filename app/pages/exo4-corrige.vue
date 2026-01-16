<template>
  <main class="min-h-screen bg-slate-100 p-0 md:p-8 font-sans">
    <section class="max-w-7xl mx-auto w-full bg-white shadow-xl md:rounded-2xl overflow-hidden border border-slate-200">

      <header class="px-6 py-6 md:px-10 md:py-8 border-b border-slate-200 flex flex-col md:flex-row md:items-center justify-between gap-4">
        <div>
          <h1 class="text-2xl md:text-3xl font-bold text-slate-900 tracking-tight">
            Tableau de bord responsive
          </h1>
          <p class="text-sm text-slate-500 mt-1">
            Exercice 4 – Version corrigée. Tabs fonctionnels, layout fluide et lisible.
          </p>
        </div>
        <button class="w-full md:w-auto px-6 py-2.5 bg-slate-900 text-white font-semibold rounded-lg hover:bg-slate-800 transition-all active:scale-95">
          Nouvelle vue
        </button>
      </header>

      <nav class="px-6 md:px-10 py-4 border-b border-slate-200 bg-slate-50/50">
        <div class="flex items-center gap-2 overflow-x-auto pb-2 md:pb-0 md-no-scrollbar">
          <button class="whitespace-nowrap px-4 py-2 bg-slate-900 text-white rounded-full text-sm font-medium shadow-sm">
            Vue principale
          </button>
          <button class="whitespace-nowrap px-4 py-2 text-slate-600 hover:bg-white hover:shadow-sm rounded-full text-sm font-medium transition-all">
            Détails
          </button>
          <button class="whitespace-nowrap px-4 py-2 text-slate-600 hover:bg-white hover:shadow-sm rounded-full text-sm font-medium transition-all">
            Performances
          </button>
          <button class="whitespace-nowrap px-4 py-2 text-slate-600 hover:bg-white hover:shadow-sm rounded-full text-sm font-medium transition-all">
            Paramètres avancés
          </button>
          <button class="whitespace-nowrap px-4 py-2 text-slate-600 hover:bg-white hover:shadow-sm rounded-full text-sm font-medium transition-all">
            Historique complet des actions
          </button>
        </div>
        <div class="pt-1 md:hidden text-[11px] text-slate-500 flex items-center gap-2">
          <span class="h-px flex-1 bg-slate-200"></span>
          <span class="shrink-0">Glissez pour défiler</span>
          <span class="h-px flex-1 bg-slate-200"></span>
        </div>
      </nav>

      <div class="px-6 py-8 md:px-10">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-8">

          <div class="bg-white border border-slate-200 rounded-xl p-6 shadow-sm">
            <h2 class="text-lg font-bold text-slate-800 mb-2">Activité récente</h2>
            <p class="text-xs text-slate-500 mb-4">Dernières actions effectuées par les utilisateurs.</p>
            <ul class="space-y-2 text-[13px] text-slate-600 leading-relaxed">
              <li class="flex items-start gap-2"><span>•</span> Marc a modifié un layout desktop.</li>
              <li class="flex items-start gap-2"><span>•</span> Julie a cassé la version mobile sans le savoir.</li>
              <li class="flex items-start gap-2"><span>•</span> Antoine a poussé en production sans tests.</li>
              <li class="flex items-start gap-2"><span>•</span> Clara a re-codé la grille en inline-block.</li>
              <li class="flex items-start gap-2 text-slate-400 italic"><span>•</span> Luc a supprimé tous les breakpoints.</li>
            </ul>
          </div>

          <div class="bg-white border border-slate-200 rounded-xl p-6 shadow-sm">
            <h2 class="text-lg font-bold text-slate-800 mb-2">Statistiques globales</h2>
            <p class="text-xs text-slate-500 mb-6">Aperçu rapide se redisposant selon la taille de l'écran.</p>
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div class="text-center p-3 bg-slate-50 rounded-lg border border-slate-100">
                <p class="text-[10px] uppercase text-slate-400 font-bold mb-1">Sessions</p>
                <p class="text-lg font-bold text-slate-900">1 248</p>
              </div>
              <div class="text-center p-3 bg-slate-50 rounded-lg border border-slate-100">
                <p class="text-[10px] uppercase text-slate-400 font-bold mb-1">Users</p>
                <p class="text-lg font-bold text-slate-900">326</p>
              </div>
              <div class="text-center p-3 bg-slate-50 rounded-lg border border-slate-100">
                <p class="text-[10px] uppercase text-slate-400 font-bold mb-1">Conv.</p>
                <p class="text-lg font-bold text-emerald-600">4,3%</p>
              </div>
            </div>
          </div>

          <div class="bg-white border border-slate-200 rounded-xl p-6 shadow-sm">
            <h2 class="text-lg font-bold text-slate-800 mb-4 font-bold">Filtres de vue</h2>
            <form class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex flex-col gap-1.5">
                  <label class="text-[11px] font-bold text-slate-500 uppercase">Période</label>
                  <select class="text-sm border border-slate-200 rounded-md px-2 py-2 bg-slate-50 focus:ring-2 focus:ring-slate-900 outline-none">
                    <option>7 jours</option>
                    <option>30 jours</option>
                    <option>90 jours</option>
                  </select>
                </div>
                <div class="flex flex-col gap-1.5">
                  <label class="text-[11px] font-bold text-slate-500 uppercase">Vue</label>
                  <select class="text-sm border border-slate-200 rounded-md px-2 py-2 bg-slate-50 focus:ring-2 focus:ring-slate-900 outline-none">
                    <option>Desktop</option>
                    <option>Mobile</option>
                    <option>Tablet</option>
                  </select>
                </div>
              </div>
              <div class="flex flex-wrap gap-4 py-1">
                <label class="flex items-center space-x-2 text-xs text-slate-600 cursor-pointer">
                  <input type="checkbox" class="rounded border-slate-300 text-slate-900 focus:ring-slate-900" />
                  <span>Inclure les erreurs</span>
                </label>
                <label class="flex items-center space-x-2 text-xs text-slate-600 cursor-pointer">
                  <input type="checkbox" class="rounded border-slate-300 text-slate-900 focus:ring-slate-900" />
                  <span>Données brutes</span>
                </label>
              </div>
              <button type="button" class="w-full bg-slate-900 text-white py-2.5 text-xs font-bold rounded-lg hover:bg-black transition-colors shadow-md">
                Appliquer les filtres
              </button>
            </form>
          </div>
        </div>

        <div class="border border-slate-200 rounded-xl overflow-hidden shadow-sm bg-white">
          <div class="bg-slate-900 text-white px-6 py-4 flex justify-between items-center">
            <span class="font-bold tracking-wide text-sm">Détails des événements</span>
            <span class="text-[10px] font-medium text-slate-400">Vue condensée</span>
          </div>

          <div class="md:hidden divide-y divide-slate-100">
            <div class="p-5 space-y-2">
              <div class="flex justify-between items-center"><span class="text-xs font-bold text-slate-400">2025-09-12</span><span class="text-sm font-bold text-indigo-600">Marc</span></div>
              <div class="text-[13px] text-slate-800 font-medium">Modification du layout principal</div>
              <div class="text-[11px] font-bold text-orange-600 bg-orange-50 px-2 py-1 rounded inline-block">Casse mobile (corrigée)</div>
            </div>
            <div class="p-5 space-y-2">
              <div class="flex justify-between items-center"><span class="text-xs font-bold text-slate-400">2025-09-13</span><span class="text-sm font-bold text-indigo-600">Julie</span></div>
              <div class="text-[13px] text-slate-800 font-medium">Refonte du composant de tabs</div>
              <div class="text-[11px] font-bold text-emerald-600 bg-emerald-50 px-2 py-1 rounded inline-block">Tabs fonctionnels & accessibles</div>
            </div>
             <div class="p-5 space-y-2">
              <div class="flex justify-between items-center"><span class="text-xs font-bold text-slate-400">2025-09-14</span><span class="text-sm font-bold text-indigo-600">Antoine</span></div>
              <div class="text-[13px] text-slate-800 font-medium">Passage complet en mobile-first</div>
              <div class="text-[11px] font-bold text-blue-600 bg-blue-50 px-2 py-1 rounded inline-block">Layout fluide & maintenable</div>
            </div>
          </div>

          <table class="hidden md:table w-full text-left border-collapse">
            <thead class="bg-slate-50 text-slate-500 text-[11px] uppercase font-bold border-b border-slate-200">
              <tr>
                <th class="px-8 py-4">Date</th>
                <th class="px-8 py-4">Utilisateur</th>
                <th class="px-8 py-4">Action</th>
                <th class="px-8 py-4">Résultat</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100 text-[13px]">
              <tr class="hover:bg-slate-50/80 transition-colors">
                <td class="px-8 py-4 text-slate-500">2025-09-12</td>
                <td class="px-8 py-4 font-bold text-slate-900">Marc</td>
                <td class="px-8 py-4 text-slate-600">Modification du layout principal</td>
                <td class="px-8 py-4"><span class="text-orange-600 font-bold">Casse mobile (corrigée)</span></td>
              </tr>
              <tr class="hover:bg-slate-50/80 transition-colors">
                <td class="px-8 py-4 text-slate-500">2025-09-13</td>
                <td class="px-8 py-4 font-bold text-slate-900">Julie</td>
                <td class="px-8 py-4 text-slate-600">Refonte du composant de tabs</td>
                <td class="px-8 py-4"><span class="text-emerald-600 font-bold">Tabs fonctionnels & accessibles</span></td>
              </tr>
              <tr class="hover:bg-slate-50/80 transition-colors">
                <td class="px-8 py-4 text-slate-500">2025-09-14</td>
                <td class="px-8 py-4 font-bold text-slate-900">Antoine</td>
                <td class="px-8 py-4 text-slate-600">Passage complet en mobile-first</td>
                <td class="px-8 py-4"><span class="text-blue-600 font-bold">Layout fluide & maintenable</span></td>
              </tr>
            </tbody>
          </table>
        </div>

        <p class="mt-8 text-[11px] text-slate-400 text-center md:text-right italic">
          Vue pensée pour démontrer des patterns d'interface avancés en responsive design.
        </p>
      </div>
    </section>
  </main>
</template>

<style scoped>
@media (min-width: 768px) {
  .md-no-scrollbar::-webkit-scrollbar { display: none; }
  .md-no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
}
</style>
<script setup lang="ts">
</script>