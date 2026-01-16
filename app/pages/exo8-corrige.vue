<template>
    <section class="bg-slate-100 min-h-screen py-6 px-4 md:py-10">
      <div class="max-w-4xl mx-auto bg-white shadow-lg border border-slate-300 rounded-xl p-5 md:p-8">
        <header class="mb-6 md:mb-8">
          <h1 class="text-2xl md:text-3xl font-bold text-slate-900">
            Exercice 8 – Accordéon non accessible
          </h1>
          <p class="text-sm md:text-base text-slate-600 mt-2">
            Cette page contient une sorte de “FAQ” / accordéon, mais tout est mal pensé :
            aucune vraie interactivité, texte tronqué, sémantique bancale.
          </p>
        </header>
  
        <div class="space-y-3 md:space-y-4">
          <!-- Items d'accordéon, mais sans vraie logique -->
          <div
            v-for="item in items"
            :key="item.id"
            class="border border-slate-300 bg-slate-50 rounded-lg overflow-hidden"
          >
            <!-- Bouton accessible -->
            <button
              class="w-full px-4 py-3 flex items-center justify-between text-left focus:outline-none focus-visible:ring-2 focus-visible:ring-slate-900"
              :aria-expanded="openId === item.id"
              :aria-controls="`panel-${item.id}`"
              :id="`button-${item.id}`"
              @click="toggle(item.id)"
            >
              <span class="text-sm md:text-base font-semibold text-slate-900 pr-4">
                {{ item.title }}
              </span>
              <span class="text-xl text-slate-400" aria-hidden="true">
                {{ openId === item.id ? '–' : '+' }}
              </span>
            </button>

            <!-- Panneau dépliable -->
            <div
              v-show="openId === item.id"
              class="px-4 pb-4 text-sm text-slate-600"
              role="region"
              :id="`panel-${item.id}`"
              :aria-labelledby="`button-${item.id}`"
            >
              {{ item.content }}
            </div>
          </div>
        </div>
      </div>
    </section>
  </template>
  
  <script setup lang="ts">
  import { ref } from 'vue'

  const items = [
    {
      id: 1,
      title: 'Pourquoi utiliser un accordéon dans une page de cours ?',
      content:
        'Les accordéons permettent de structurer des contenus longs (FAQ, consignes, documentation) sans surcharger la page. Ils sont très présents dans les interfaces modernes, mais souvent mal implémentés en termes d’accessibilité et de responsive design.',
    },
    {
      id: 2,
      title: 'Qu’est-ce qu’un accordéon accessible ?',
      content:
        'Un accordéon accessible repose sur de vrais boutons (<button>), des attributs aria-expanded et aria-controls, des identifiants uniques pour lier le bouton et le panneau, et une gestion propre du focus clavier. Le but est que la navigation soit possible sans souris.',
    },
    {
      id: 3,
      title: 'Que doivent faire vos étudiant·e·s dans cet exercice ?',
      content:
        'Ils doivent transformer cette liste statique en un véritable accordéon : rendre les titres cliquables de façon accessible, permettre d’ouvrir/fermer les panneaux, supprimer les hauteurs fixes qui tronquent le texte, et améliorer la lisibilité sur mobile.',
    },
  ]

  const openId = ref<number | null>(items[0]?.id ?? null)
  const toggle = (id: number) => {
    openId.value = openId.value === id ? null : id
  }
  </script>
  