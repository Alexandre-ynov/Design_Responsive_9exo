<template>
    <section class="bg-slate-100 min-h-screen py-6 px-4 md:py-8">
      <!-- Container responsive avec max-width -->
      <div class="max-w-6xl mx-auto bg-white shadow-lg border border-slate-300 rounded-lg overflow-hidden">
        <!-- Header sticky -->
        <header class="sticky top-0 bg-slate-900 text-white px-4 md:px-6 py-4 z-10">
          <h1 class="text-2xl md:text-3xl font-bold">
            Liste des utilisateurs (correction)
          </h1>
          <p class="text-xs text-slate-300 mt-1">
            Sticky fonctionnel et responsive
          </p>
        </header>
  
        <!-- Contenu responsive -->
        <div class="px-4 md:px-6 py-6">
          <!-- Layout responsive : deux colonnes sur desktop, une colonne sur mobile -->
          <div class="grid grid-cols-1 md:grid-cols-3 lg:grid-cols-4 gap-4 md:gap-6">
            <!-- Colonne gauche sticky (visible sur tous les écrans) -->
            <aside class="bg-slate-50 border border-slate-300 p-4 rounded-lg md:sticky md:top-20 md:self-start">
              <h2 class="text-lg font-bold mb-3">
                Résumé équipe
              </h2>
              <p class="text-xs text-slate-600 mb-4">
                Vue d'ensemble des utilisateurs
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
  
              <!-- Filtre amélioré -->
              <div class="mt-6 text-sm">
                <p class="font-semibold mb-2 text-slate-700">Filtrer par rôle</p>
                <select class="w-full border border-slate-300 px-3 py-2 text-sm rounded-md bg-white focus:ring-2 focus:ring-slate-900 outline-none">
                  <option>Tous</option>
                  <option>Design</option>
                  <option>Développement</option>
                  <option>Produit</option>
                </select>
              </div>
            </aside>
  
            <!-- Colonne droite : liste d’utilisateurs -->
            <main class="md:col-span-2 lg:col-span-3">
              <h2 class="text-lg md:text-xl font-bold mb-4">
                Utilisateurs
              </h2>
  
              <!-- Layout responsive : carte sur mobile, ligne sur desktop -->
              <ul class="space-y-3 md:space-y-2">
                <li
                  v-for="user in users"
                  :key="user.id"
                  class="flex flex-col md:flex-row md:items-center gap-3 md:gap-4 border-b border-slate-200 pb-3 md:pb-2 last:border-b-0"
                >
                  <img
                    :src="user.avatar"
                    alt="Avatar"
                    class="w-14 h-14 md:w-12 md:h-12 rounded-full object-cover bg-slate-300 flex-shrink-0"
                  />
                  <div class="flex-1 min-w-0">
                    <p class="text-sm md:text-base font-bold text-slate-900">
                      {{ user.name }}
                    </p>
                    <p class="text-xs md:text-sm text-slate-600">
                      {{ user.role }} · {{ user.team }}
                    </p>
                  </div>
                  <div class="text-xs md:text-sm text-slate-500 flex gap-4 md:gap-6 flex-shrink-0">
                    <div class="text-right">
                      <p class="font-semibold text-slate-700">{{ user.status }}</p>
                      <p class="text-slate-500">{{ user.lastActive }}</p>
                    </div>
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
  