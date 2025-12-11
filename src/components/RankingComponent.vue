<script setup>
import { ref, onMounted, computed } from 'vue'

const apiRanking = ref([])
const loading = ref(false)
const selectedCargo = ref('TODOS')

// Cargar datos de la API
const loadRankingFromAPI = async () => {
  loading.value = true
  try {
    const response = await fetch('http://127.0.0.1:8000/api/resultados/ranking')
    if (response.ok) {
      apiRanking.value = await response.json()
    }
  } catch (error) {
    console.error('Error cargando ranking:', error)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  loadRankingFromAPI()
  // Cargar solo una vez al montar, sin intervalo automático
})

// Obtener cargos únicos
const cargosList = computed(() => {
  const cargos = new Set(apiRanking.value.map(item => item.cargo))
  return ['TODOS', ...Array.from(cargos)]
})

// Ranking agregado por lista desde la API
const aggregatedRanking = computed(() => {
  let filteredData = apiRanking.value
  
  // Filtrar por cargo
  if (selectedCargo.value !== 'TODOS') {
    filteredData = filteredData.filter(item => item.cargo === selectedCargo.value)
  }

  const rankingMap = {}
  
  filteredData.forEach(item => {
    if (!rankingMap[item.lista]) {
      rankingMap[item.lista] = {
        nombre: item.lista,
        votos: 0,
        alianzas: new Set(),
        provincias: new Set(),
        registros: 0
      }
    }
    rankingMap[item.lista].votos += item.votos
    rankingMap[item.lista].alianzas.add(item.alianza)
    rankingMap[item.lista].provincias.add(item.provincia)
    rankingMap[item.lista].registros += 1
  })

  const totalVotes = Object.values(rankingMap).reduce((sum, item) => sum + item.votos, 0)

  const ranking = Object.values(rankingMap).map(item => ({
    nombre: item.nombre,
    votos: item.votos,
    registros: item.registros,
    alianzas: Array.from(item.alianzas),
    provincias: Array.from(item.provincias),
    percentage: totalVotes > 0 ? ((item.votos / totalVotes) * 100).toFixed(2) : 0
  }))

  return ranking.sort((a, b) => b.votos - a.votos)
})
</script>

<template>
  <div class="ranking-component">
    <h3>📊 Ranking en Vivo (API)</h3>
    
    <div class="filter-section">
      <label>Filtrar por Cargo:</label>
      <select v-model="selectedCargo" class="cargo-select">
        <option v-for="cargo in cargosList" :key="cargo" :value="cargo">
          {{ cargo }}
        </option>
      </select>
    </div>
    
    <div v-if="loading" class="loading-state">
      <p>Cargando datos...</p>
    </div>

    <div v-else-if="aggregatedRanking.length === 0" class="empty-state-ranking">
      <p>No hay datos de votación disponibles</p>
    </div>

    <div v-else class="ranking-list-summary">
      <div v-for="(item, index) in aggregatedRanking" :key="item.nombre" class="ranking-item" :class="{ 'rank-1': index === 0, 'rank-2': index === 1, 'rank-3': index === 2 }">
        <div class="rank-number">{{ index + 1 }}</div>
        <div class="list-color-indicator" :class="{ 'api-color': index > 2 }"></div>
        <div class="list-info">
          <span class="list-name">{{ item.nombre }}</span>
          <span class="list-meta">{{ item.alianzas.join(', ') }} • {{ item.registros }} registros</span>
        </div>
        <div class="votes-info">
          <span class="votes-count">{{ item.votos.toLocaleString() }} votos</span>
          <span class="votes-percentage">{{ item.percentage }}%</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.ranking-component {
  background: white;
  border: 2px solid #667eea;
  border-radius: 8px;
  padding: 25px;
  margin: 20px 0;
}

.ranking-component h3 {
  margin-top: 0;
  margin-bottom: 20px;
  color: #333;
  font-size: 1.3em;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
}

.filter-section {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 20px;
  padding-bottom: 15px;
  border-bottom: 1px solid #e0e0e0;
}

.filter-section label {
  font-weight: 600;
  color: #333;
}

.cargo-select {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 0.95em;
  color: #333;
  cursor: pointer;
  transition: all 0.3s ease;
}

.cargo-select:hover {
  border-color: #667eea;
}

.cargo-select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 2px rgba(102, 126, 234, 0.1);
}

.loading-state {
  text-align: center;
  padding: 30px 20px;
  color: #667eea;
  font-size: 1em;
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.empty-state-ranking {
  text-align: center;
  padding: 30px 20px;
  color: #999;
  font-size: 1em;
  background: #f5f5f5;
  border-radius: 6px;
}

.ranking-list-summary {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.ranking-item {
  display: grid;
  grid-template-columns: 50px 50px 1fr auto;
  gap: 15px;
  align-items: center;
  padding: 15px;
  background: #f9f9f9;
  border-radius: 6px;
  border-left: 4px solid #667eea;
  transition: all 0.3s ease;
}

.ranking-item:hover {
  background: white;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.15);
  transform: translateX(5px);
}

.ranking-item.rank-1 {
  border-left-color: #ffd700;
  background: linear-gradient(135deg, #fffef0 0%, #f9f9f9 100%);
}

.ranking-item.rank-2 {
  border-left-color: #c0c0c0;
  background: linear-gradient(135deg, #f8f8f8 0%, #f9f9f9 100%);
}

.ranking-item.rank-3 {
  border-left-color: #cd7f32;
  background: linear-gradient(135deg, #fff5f0 0%, #f9f9f9 100%);
}

.rank-number {
  font-size: 1.5em;
  font-weight: bold;
  color: #667eea;
  text-align: center;
}

.ranking-item.rank-1 .rank-number {
  color: #ffd700;
  font-size: 2em;
}

.ranking-item.rank-2 .rank-number {
  color: #c0c0c0;
}

.ranking-item.rank-3 .rank-number {
  color: #cd7f32;
}

.list-color-indicator {
  width: 50px;
  height: 50px;
  border-radius: 6px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.list-color-indicator.api-color {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.ranking-item.rank-1 .list-color-indicator {
  background: linear-gradient(135deg, #ffd700 0%, #ffed4e 100%);
}

.ranking-item.rank-2 .list-color-indicator {
  background: linear-gradient(135deg, #c0c0c0 0%, #e8e8e8 100%);
}

.ranking-item.rank-3 .list-color-indicator {
  background: linear-gradient(135deg, #cd7f32 0%, #e8a76a 100%);
}

.list-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.list-name {
  font-weight: 600;
  color: #333;
  font-size: 0.95em;
}

.list-meta {
  font-size: 0.8em;
  color: #999;
}

.votes-info {
  display: flex;
  gap: 15px;
  align-items: center;
}

.votes-count {
  font-weight: 600;
  color: #667eea;
  font-size: 0.95em;
}

.votes-percentage {
  background: #667eea;
  color: white;
  padding: 4px 10px;
  border-radius: 4px;
  font-weight: 600;
  font-size: 0.85em;
}

.ranking-item.rank-1 .votes-percentage {
  background: #ffd700;
  color: #333;
}

.ranking-item.rank-2 .votes-percentage {
  background: #c0c0c0;
  color: #333;
}

.ranking-item.rank-3 .votes-percentage {
  background: #cd7f32;
  color: white;
}

@media (max-width: 768px) {
  .ranking-item {
    grid-template-columns: auto 1fr;
    gap: 12px;
  }

  .list-color-indicator {
    grid-column: 1;
    grid-row: 1;
  }

  .rank-number {
    grid-column: 2;
    grid-row: 1;
  }

  .list-info {
    grid-column: 2;
    grid-row: 2;
  }

  .votes-info {
    grid-column: 1 / -1;
    gap: 10px;
    font-size: 0.9em;
  }
}
</style>
