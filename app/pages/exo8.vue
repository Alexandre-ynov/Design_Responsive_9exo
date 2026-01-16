<!-- components/Exo8.vue — EXO 8 VERSION BUGGÉE -->
<template>
    <section class="bg-slate-100 py-6">
      <div class="mx-auto w-[1100px] bg-white shadow-lg border border-slate-300 p-8">
        <header class="mb-6">
          <h1 class="text-3xl font-bold text-slate-900">
            Exercice 8 – Accordéon non accessible
          </h1>
          <p class="text-sm text-slate-600 mt-2">
            Cette page contient une sorte de “FAQ” / accordéon, mais tout est mal pensé :
            aucune vraie interactivité, texte tronqué, sémantique bancale.
          </p>
        </header>
  
        <div class="space-y-4">
          <!-- Items d'accordéon, mais sans vraie logique -->
          <div
            v-for="item in items"
            :key="item.id"
            class="border border-slate-300 bg-slate-50"
          >
            <!-- ERREUR : div cliquable sans rôle, sans focus, pas de aria-* -->
            <div class="px-4 py-3 cursor-pointer flex items-center justify-between">
              <span class="text-sm font-semibold text-slate-900">
                {{ item.title }}
              </span>
              <span class="text-xl text-slate-400">+</span>
            </div>
  
            <!-- ERREUR : réponses toujours visibles mais coupées en hauteur -->
            <div class="px-4 pb-4 h-[80px] overflow-hidden text-xs text-slate-600">
              {{ item.content }}
            </div>
          </div>
        </div>
  
        <p class="mt-6 text-[11px] text-slate-500">
          Dans cette version, tout est “statique” : les icônes + ne font rien, on ne peut pas
          replier / déplier le contenu, et le texte est coupé par la hauteur fixe.
        </p>
      </div>
    </section>
  </template>
  
  <script setup lang="ts">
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
  </script>
  