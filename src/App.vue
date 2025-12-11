<script setup>
import { ref, computed, onMounted } from 'vue'
import ResultsInput from './components/ResultsInput.vue'
import ResultsView from './components/ResultsView.vue'
import LegislatorsView from './components/LegislatorsView.vue'
import ExportData from './components/ExportData.vue'
import ImportData from './components/ImportData.vue'

const currentTab = ref('overview')

// Global Store
const store = ref({
  provinces: [],
  lists: [],
  candidates: [],
  tables: [],
  results: []
})

// API Stats
const apiStats = ref({
  provincias: 0,
  listas: 0,
  candidatos: 0,
  mesas: 0,
  votos_totales: 0
})

const loadAPIStats = async () => {
  try {
    const response = await fetch('http://127.0.0.1:8000/api/resultados/cantidades')
    if (response.ok) {
      apiStats.value = await response.json()
    }
  } catch (error) {
    console.error('Error cargando stats de API:', error)
  }
}

const stats = computed(() => {
  // Usar API stats si están disponibles, sino usar stats locales
  if (apiStats.value.provincias > 0 || apiStats.value.votos_totales > 0) {
    return {
      provincesCount: apiStats.value.provincias,
      listsCount: apiStats.value.listas,
      candidatesCount: apiStats.value.candidatos,
      tablesCount: apiStats.value.mesas,
      totalVotes: apiStats.value.votos_totales
    }
  }
  
  return {
    provincesCount: store.value.provinces.length,
    listsCount: store.value.lists.length,
    candidatesCount: store.value.candidates.length,
    tablesCount: store.value.tables.length,
    totalVotes: store.value.results.reduce((sum, r) => sum + r.votes, 0)
  }
})

onMounted(() => {
  loadAPIStats()
  // Cargar solo una vez al montar, sin intervalo automático
})

const listRanking = computed(() => {
  const ranking = []

  store.value.lists.forEach(list => {
    const candidatesInList = store.value.candidates.filter(c => c.listId === list.id)
    const totalVotes = candidatesInList.reduce((sum, c) => {
      const candidateResults = store.value.results.filter(r => r.candidateId === c.id)
      return sum + candidateResults.reduce((s, r) => s + r.votes, 0)
    }, 0)

    if (totalVotes > 0) {
      ranking.push({
        id: list.id,
        name: list.name,
        color: list.color,
        votes: totalVotes,
        percentage: stats.value.totalVotes > 0 ? ((totalVotes / stats.value.totalVotes) * 100).toFixed(2) : 0
      })
    }
  })

  return ranking.sort((a, b) => b.votes - a.votes)
})
</script>

<template>
  <div class="app">
    <header class="app-header">
      <h1>🗳️ Sistema de Gestión Electoral</h1>
      <p class="subtitle">Administración integral de elecciones</p>
    </header>

    <nav class="tab-navigation">
      <button
        v-for="tab in [
          { id: 'overview', label: '📊 Resumen' },
          { id: 'legislators', label: '👨‍⚖️ Legisladores' },
          { id: 'results', label: '📝 Ingreso Resultados' },
          { id: 'view', label: '📈 Análisis' },
          { id: 'import', label: '📥 Importar' },
          { id: 'export', label: '💾 Exportar' }
        ]"
        :key="tab.id"
        :class="{ active: currentTab === tab.id }"
        @click="currentTab = tab.id"
        class="tab-button"
      >
        {{ tab.label }}
      </button>
    </nav>

    <main class="app-content">
      <!-- Overview Tab -->
      <section v-if="currentTab === 'overview'" class="tab-panel">
        <div class="stats-grid">
          <div class="stat-card">
            <div class="stat-number">{{ stats.provincesCount }}</div>
            <div class="stat-label">Provincias</div>
          </div>
          <div class="stat-card">
            <div class="stat-number">{{ stats.listsCount }}</div>
            <div class="stat-label">Listas</div>
          </div>
          <div class="stat-card">
            <div class="stat-number">{{ stats.candidatesCount }}</div>
            <div class="stat-label">Candidatos</div>
          </div>
          <div class="stat-card">
            <div class="stat-number">{{ stats.tablesCount }}</div>
            <div class="stat-label">Mesas</div>
          </div>
          <div class="stat-card">
            <div class="stat-number">{{ stats.totalVotes.toLocaleString() }}</div>
            <div class="stat-label">Votos Totales</div>
          </div>
        </div>

        <div class="guides-section">
          <div class="guide-item">
            <div class="guide-icon">🗺️</div>
            <div class="guide-content">
              <h4>Provincias</h4>
              <p>Crear y gestionar provincias</p>
            </div>
          </div>

          <div class="guide-item">
            <div class="guide-icon">📋</div>
            <div class="guide-content">
              <h4>Listas</h4>
              <p>Crear y gestionar listas electorales</p>
            </div>
          </div>

          <div class="guide-item">
            <div class="guide-icon">👥</div>
            <div class="guide-content">
              <h4>Candidatos</h4>
              <p>Agregar candidatos a listas en provincias</p>
            </div>
          </div>

          <div class="guide-item">
            <div class="guide-icon">📍</div>
            <div class="guide-content">
              <h4>Mesas</h4>
              <p>Crear mesas manualmente o importar</p>
            </div>
          </div>

          <div class="guide-item">
            <div class="guide-icon">📝</div>
            <div class="guide-content">
              <h4>Ingreso Resultados</h4>
              <p>Cargar votos manualmente o importar</p>
            </div>
          </div>

          <div class="guide-item">
            <div class="guide-icon">📈</div>
            <div class="guide-content">
              <h4>Análisis</h4>
              <p>Ver resultados por candidato y tablas agregadas</p>
            </div>
          </div>

          <div class="guide-item">
            <div class="guide-icon">💾</div>
            <div class="guide-content">
              <h4>Exportar</h4>
              <p>Descargar resultados en formato CSV/Excel</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Legislators Tab -->
      <LegislatorsView v-else-if="currentTab === 'legislators'" />

      <!-- Results Input Tab -->
      <ResultsInput v-else-if="currentTab === 'results'" :store="store" />

      <!-- Results View Tab -->
      <ResultsView v-else-if="currentTab === 'view'" :store="store" />

      <!-- Import Tab -->
      <ImportData v-else-if="currentTab === 'import'" />

      <!-- Export Tab -->
      <ExportData v-else-if="currentTab === 'export'" />
    </main>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.app-header {
  text-align: center;
  color: white;
  margin-bottom: 30px;
}

.app-header h1 {
  font-size: 2.5em;
  margin: 0;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.subtitle {
  margin: 10px 0 0 0;
  font-size: 1.1em;
  opacity: 0.9;
}

.tab-navigation {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
  background: rgba(255, 255, 255, 0.95);
  padding: 15px;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  justify-content: center;
}

.tab-button {
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  background: #f0f0f0;
  cursor: pointer;
  font-size: 0.95em;
  font-weight: 500;
  transition: all 0.3s ease;
  color: #333;
}

.tab-button:hover {
  background: #e0e0e0;
  transform: translateY(-2px);
}

.tab-button.active {
  background: #667eea;
  color: white;
  box-shadow: 0 4px 8px rgba(102, 126, 234, 0.4);
}

.app-content {
  background: white;
  border-radius: 10px;
  padding: 30px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  max-width: 1400px;
  margin: 0 auto;
}

.tab-panel {
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.stat-card {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 25px;
  border-radius: 10px;
  text-align: center;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
  transition: transform 0.3s ease;
}

.stat-card:hover {
  transform: translateY(-5px);
}

.stat-number {
  font-size: 2.5em;
  font-weight: bold;
  margin-bottom: 10px;
}

.stat-label {
  font-size: 1em;
  opacity: 0.9;
}

.guides-section {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.guide-item {
  display: flex;
  gap: 15px;
  padding: 20px;
  background: #f9f9f9;
  border-radius: 8px;
  border-left: 4px solid #667eea;
  transition: all 0.3s ease;
}

.guide-item:hover {
  transform: translateX(5px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.15);
}

.guide-icon {
  font-size: 2em;
  flex-shrink: 0;
}

.guide-content h4 {
  margin: 0 0 5px 0;
  color: #333;
  font-size: 1.1em;
}

.guide-content p {
  margin: 0;
  color: #666;
  font-size: 0.95em;
}

.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: #999;
  font-size: 1.2em;
}

.ranking-container {
  display: none;
}

h2 {
  color: #333;
  margin-bottom: 30px;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
}

.ranking-card {
  display: none;
}
</style>
