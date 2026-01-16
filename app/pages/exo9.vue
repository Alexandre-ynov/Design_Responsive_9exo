<!-- components/Exo9-bug.vue — EXO 9 VERSION BUGGÉE (non performante) -->
<script setup lang="ts">
type LogEntry = {
  id: number
  user: string
  action: string
  context: string
  timeAgo: string
}

// Génère une grosse liste dès le départ (150 entrées)
const users = ['Marc', 'Julie', 'Antoine', 'Clara', 'Luc', 'Emma', 'Rachid', 'Sofia']
const actions = [
  'a ouvert une page',
  'a modifié un layout',
  'a cassé la version mobile',
  'a lancé un test',
  'a revert un commit',
  'a créé un nouvel exercice',
  'a changé un breakpoint',
]
const contexts = [
  'Exercice 1',
  'Exercice 2',
  'Exercice 3',
  'Exercice 4',
  'Page d’accueil',
  'Dashboard',
  'Section mobile',
]

const logs: LogEntry[] = Array.from({ length: 150 }, (_, i) => {
  const user = users[i % users.length]
  const action = actions[i % actions.length]
  const context = contexts[i % contexts.length]
  const timeAgo = `${(i % 12) + 1} min`
  return {
    id: i + 1,
    user,
    action,
    context,
    timeAgo,
  }
})
</script>

<template>
  <section class="bg-slate-100 py-6">
    <div class="mx-auto w-[1200px] bg-white shadow-2xl border border-slate-300">
      <!-- Header lourd -->
      <header
        class="px-8 py-6 bg-gradient-to-r from-slate-900 via-slate-800 to-slate-900 text-white shadow-xl"
      >
        <h1 class="text-3xl font-bold mb-1">
          Exercice 9 – Journal d’activité non optimisé
        </h1>
        <p class="text-sm text-slate-200">
          Cette page rend directement une longue liste (150 lignes) avec des animations et
          des styles lourds, même si l’utilisateur n’a pas besoin de tout voir.
        </p>
      </header>

      <!-- Barre d'infos animée inutilement -->
      <div
        class="px-8 py-3 bg-slate-900 text-slate-100 flex items-center justify-between animate-pulse"
      >
        <p class="text-xs">
          150 entrées rendues en une seule fois. Aucune pagination, aucun lazy, animations
          sur toute la barre.
        </p>
        <span class="text-[11px] bg-slate-700 px-2 py-1 rounded-full">
          Mauvaise pratique de performance
        </span>
      </div>

      <!-- Liste massive -->
      <main class="px-8 py-6">
        <h2 class="text-xl font-semibold text-slate-900 mb-4">
          Journal d’activité
        </h2>

        <!-- ERREURS :
             - overflow-y sur un énorme bloc
             - toutes les lignes ont animate-pulse + ombre
             - beaucoup d’éléments rendus sans limite
        -->
        <div class="max-h-[600px] overflow-y-scroll bg-slate-950/95 rounded-xl p-4 space-y-2">
          <article
            v-for="log in logs"
            :key="log.id"
            class="flex items-center gap-4 bg-slate-900/80 border border-slate-700/80 rounded-lg px-4 py-3 shadow-xl animate-pulse"
          >
            <!-- Badge index -->
            <div
              class="h-8 w-8 flex items-center justify-center rounded-full bg-slate-800 border border-slate-500 text-[11px] text-slate-200"
            >
              #{{ log.id }}
            </div>

            <!-- Détails -->
            <div class="flex-1 text-xs text-slate-100">
              <p class="mb-1">
                <span class="font-semibold text-white">{{ log.user }}</span>
                <span class="mx-1 text-slate-400">{{ log.action }}</span>
                <span class="text-slate-300">dans</span>
                <span class="ml-1 font-medium text-emerald-300">{{ log.context }}</span>
              </p>
              <p class="text-[11px] text-slate-400">
                Exemple de ligne lourde avec ombres, opacités et animations appliquées à
                chaque entrée.
              </p>
            </div>

            <!-- Temps -->
            <div class="text-[11px] text-slate-300 text-right">
              il y a {{ log.timeAgo }}
            </div>
          </article>
        </div>

        <p class="mt-4 text-[11px] text-slate-500">
          Cette version ne fait aucune différence entre ce qui est visible immédiatement et
          le reste. L’ensemble de la liste et des animations est rendu dès le premier
          chargement.
        </p>
      </main>
    </div>
  </section>
</template>
