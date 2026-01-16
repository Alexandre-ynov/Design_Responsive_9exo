<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount, nextTick } from 'vue'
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
  const user = users[i % users.length] ?? 'Utilisateur'
  const action = actions[i % actions.length] ?? 'a effectué une action'
  const context = contexts[i % contexts.length] ?? 'Contexte'
  const timeAgo = `${(i % 12) + 1} min`
  return {
    id: i + 1,
    user,
    action,
    context,
    timeAgo,
  }
})

// Lazy loading: charger par lots et uniquement ce qui est visible
const pageSize = 20
const loadedCount = ref(pageSize)
const visibleLogs = computed(() => logs.slice(0, loadedCount.value))
const containerRef = ref<HTMLElement | null>(null)
const sentinelRef = ref<HTMLElement | null>(null)
let observer: IntersectionObserver | null = null

const loadMore = () => {
  if (loadedCount.value < logs.length) {
    loadedCount.value = Math.min(loadedCount.value + pageSize, logs.length)
  }
}

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          loadMore()
        }
      })
    },
    {
      root: containerRef.value ?? undefined,
      rootMargin: '200px',
      threshold: 0.1,
    }
  )

  nextTick(() => {
    if (sentinelRef.value) observer?.observe(sentinelRef.value)
  })
})

onBeforeUnmount(() => {
  observer?.disconnect()
})
</script>

<template>
  <section class="bg-slate-100 min-h-screen py-6 px-4 md:py-8">
    <div class="max-w-6xl mx-auto bg-white shadow-2xl border border-slate-300 rounded-lg overflow-hidden">
      <!-- Header lourd -->
      <header
        class="px-4 md:px-8 py-4 md:py-6 bg-gradient-to-r from-slate-900 via-slate-800 to-slate-900 text-white shadow-xl"
      >
        <h1 class="text-2xl md:text-3xl font-bold mb-1">
          Exercice 9 – Journal d’activité optimisé (lazy loading)
        </h1>
        <p class="text-xs md:text-sm text-slate-200">
          Cette page charge la liste par lots (lazy loading) et n’affiche que les éléments visibles,
          sans animations lourdes inutiles.
        </p>
      </header>

      <!-- Barre d'infos animée inutilement -->
      <div
        class="px-4 md:px-8 py-2 md:py-3 bg-slate-900 text-slate-100 flex flex-col sm:flex-row sm:items-center gap-2 sm:gap-4 sm:justify-between"
      >
        <p class="text-[11px] md:text-xs">
          Entrées chargées progressivement au défilement (lazy). Rendu par blocs de 20 éléments.
        </p>
        <span class="text-[10px] md:text-[11px] bg-slate-700 px-2 py-1 rounded-full whitespace-nowrap">
          Chargement progressif (lazy)
        </span>
      </div>

      <!-- Liste massive -->
      <main class="px-4 md:px-8 py-4 md:py-6">
        <h2 class="text-lg md:text-xl font-semibold text-slate-900 mb-4">
          Journal d’activité
        </h2>

        <!-- ERREURS :
             - overflow-y sur un énorme bloc
             - toutes les lignes ont animate-pulse + ombre
             - beaucoup d’éléments rendus sans limite
        -->
        <div ref="containerRef" class="max-h-[400px] md:max-h-[600px] overflow-y-auto bg-slate-950/95 rounded-xl p-3 md:p-4 space-y-2">
          <article
            v-for="log in visibleLogs"
            :key="log.id"
            class="flex flex-col sm:flex-row sm:items-center gap-2 sm:gap-3 bg-slate-900/80 border border-slate-700/80 rounded-lg px-3 md:px-4 py-2 md:py-3 shadow-md hover:shadow-lg transition"
          >
            <!-- Badge index -->
            <div
              class="h-7 w-7 md:h-8 md:w-8 flex items-center justify-center rounded-full bg-slate-800 border border-slate-500 text-[10px] md:text-[11px] text-slate-200 flex-shrink-0"
            >
              #{{ log.id }}
            </div>

            <!-- Détails -->
            <div class="flex-1 text-[11px] md:text-xs text-slate-100">
              <p class="mb-1">
                <span class="font-semibold text-white">{{ log.user }}</span>
                <span class="mx-1 text-slate-400">{{ log.action }}</span>
                <span class="text-slate-300">dans</span>
                <span class="ml-1 font-medium text-emerald-300">{{ log.context }}</span>
              </p>
              <p class="text-[10px] md:text-[11px] text-slate-400">
                Exemple de ligne lourde avec ombres, opacités et animations appliquées à
                chaque entrée.
              </p>
            </div>

            <!-- Temps -->
            <div class="text-[10px] md:text-[11px] text-slate-300 text-right flex-shrink-0">
              il y a {{ log.timeAgo }}
            </div>
          </article>
          <!-- Sentinel pour chargement paresseux -->
          <div ref="sentinelRef" class="h-8"></div>
          <!-- Indicateur de chargement -->
          <p v-if="loadedCount < logs.length" class="text-center text-[10px] md:text-[11px] text-slate-400">
            Chargement…
          </p>
        </div>

        <p class="mt-4 text-[10px] md:text-[11px] text-slate-500">
          Cette version rend uniquement ce qui est visible au défilement, grâce au lazy loading
          par lots. Le reste se charge progressivement.
        </p>
      </main>
    </div>
  </section>
</template>
