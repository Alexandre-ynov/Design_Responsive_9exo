<!-- components/Exo5-bug.vue — EXO 5 VERSION BUGGÉE -->
<template>
    <section class="bg-slate-100 py-6">
      <!-- Pas de container, max-width pas gérée -->
      <div class="mx-auto w-full bg-white shadow-lg border border-slate-300">
        <!-- Header mal fichu, fixe au lieu de sticky -->
        <header class="fixed top-0 left-0 w-full bg-slate-900 text-white px-10 py-4 z-10">
          <h1 class="text-3xl font-bold">
            Liste des utilisateurs (bug)
          </h1>
          <p class="text-xs text-slate-300">
            Sticky et avatars mal gérés
          </p>
        </header>
  
        <!-- Contenu avec énorme padding top pour "compenser" le header fixe -->
        <div class="pt-28 px-10 pb-10">
          <!-- Layout : deux colonnes figées, pas de vraie responsivité -->
          <div class="flex flex-row gap-8">
            <!-- Colonne gauche supposée "sticky", mais cassée -->
            <aside class="w-[320px] h-[500px] bg-slate-50 border border-slate-300 p-4 overflow-hidden sticky top-0">
              <h2 class="text-xl font-bold mb-3">
                Résumé équipe
              </h2>
              <p class="text-[11px] text-slate-600 mb-4">
                Cette colonne devrait rester visible en scrollant, mais le sticky est mal
                configuré et ne fonctionne pas comme prévu.
              </p>
  
              <div class="space-y-3 text-sm">
                <div class="flex justify-between">
                  <span>Total utilisateurs</span>
                  <span class="font-bold">128</span>
                </div>
                <div class="flex justify-between">
                  <span>Actifs</span>
                  <span class="font-bold text-emerald-600">96</span>
                </div>
                <div class="flex justify-between">
                  <span>En pause</span>
                  <span class="font-bold text-amber-600">18</span>
                </div>
                <div class="flex justify-between">
                  <span>Inactifs</span>
                  <span class="font-bold text-red-600">14</span>
                </div>
              </div>
  
              <!-- "Filtre" moche, peu lisible -->
              <div class="mt-6 text-[11px]">
                <p class="font-semibold mb-1">Filtrer par rôle</p>
                <select class="w-full border border-slate-400 px-2 py-1 text-[11px] rounded-none">
                  <option>Tous</option>
                  <option>Design</option>
                  <option>Développement</option>
                  <option>Produit</option>
                </select>
              </div>
            </aside>
  
            <!-- Colonne droite : liste d’utilisateurs -->
            <main class="flex-1 h-[500px] overflow-y-scroll border border-slate-200 p-4">
              <h2 class="text-xl font-bold mb-4">
                Utilisateurs
              </h2>
  
              <!-- ERREURS :
                - avatars déformés (pas arrondis, pas object-cover)
                - lignes trop serrées
                - textes tronqués même quand il y a de la place
                - responsive inexistant (ligne figée)
              -->
              <ul class="space-y-3">
                <li
                  v-for="user in users"
                  :key="user.id"
                  class="flex flex-row items-center border-b border-slate-200 pb-2"
                >
                  <img
                    :src="user.avatar"
                    alt="Avatar"
                    class="w-16 h-10 mr-4 bg-slate-300"
                  />
                  <div class="w-[220px] truncate">
                    <p class="text-sm font-bold">
                      {{ user.name }}
                    </p>
                    <p class="text-[11px] text-slate-600 truncate">
                      {{ user.role }} · {{ user.team }}
                    </p>
                  </div>
                  <div class="ml-auto text-[11px] text-slate-500 text-right">
                    <p>Status : {{ user.status }}</p>
                    <p>Dernière activité : {{ user.lastActive }}</p>
                  </div>
                </li>
              </ul>
            </main>
          </div>
        </div>
      </div>
    </section>
  </template>
  
  <script setup lang="ts">
  const users = [
    {
      id: 1,
      name: 'Luc Jean',
      role: 'IA Artist',
      team: 'IA Start-up',
      status: 'Actif',
      lastActive: 'il y a 2 h',
      avatar: 'https://images.pexels.com/photos/614810/pexels-photo-614810.jpeg',
    },
    {
      id: 2,
      name: 'Julie Martin',
      role: 'UI Designer',
      team: 'Design System',
      status: 'Actif',
      lastActive: 'il y a 15 min',
      avatar: 'https://images.pexels.com/photos/415829/pexels-photo-415829.jpeg',
    },
    {
      id: 3,
      name: 'Antoine Durand',
      role: 'Développeur Frontend',
      team: 'Interface',
      status: 'En pause',
      lastActive: 'hier',
      avatar: 'https://images.pexels.com/photos/2379004/pexels-photo-2379004.jpeg',
    },
    {
      id: 4,
      name: 'Clara Rossi',
      role: 'Data Analyst',
      team: 'Insights',
      status: 'Actif',
      lastActive: 'il y a 5 min',
      avatar: 'https://images.pexels.com/photos/1181519/pexels-photo-1181519.jpeg',
    },
    {
      id: 5,
      name: 'Luc Moreau',
      role: 'DevOps Engineer',
      team: 'Infrastructure',
      status: 'Inactif',
      lastActive: 'il y a 10 j',
      avatar: 'https://images.pexels.com/photos/712513/pexels-photo-712513.jpeg',
    },
  ]
  </script>
  