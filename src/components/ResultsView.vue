<script setup>
import { ref, computed } from 'vue'
import RankingComponent from './RankingComponent.vue'

const props = defineProps({
  store: Object
})

const selectedCandidateId = ref('')
const selectedProvince = ref('')

const filteredCandidates = computed(() => {
  let candidates = props.store.candidates

  if (selectedProvince.value) {
    candidates = candidates.filter(c => c.provinceId === parseInt(selectedProvince.value))
  }

  return candidates
})

const getCandidateStats = (candidateId) => {
  const results = props.store.results.filter(r => r.candidateId === candidateId)
  const totalVotes = results.reduce((sum, r) => sum + r.votes, 0)

  const candidate = props.store.candidates.find(c => c.id === candidateId)
  const totalVotesInProvince = props.store.results
    .filter(r => {
      const cand = props.store.candidates.find(c => c.id === r.candidateId)
      return cand && cand.provinceId === candidate.provinceId
    })
    .reduce((sum, r) => sum + r.votes, 0)

  const percentage = totalVotesInProvince ? ((totalVotes / totalVotesInProvince) * 100).toFixed(2) : 0

  return {
    votes: totalVotes,
    percentage: percentage,
    tablesWithVotes: results.length
  }
}

const getListStats = computed(() => {
  const listStats = {}

  props.store.lists.forEach(list => {
    const candidatesInList = props.store.candidates.filter(c => c.listId === list.id)
    const totalVotes = candidatesInList.reduce((sum, c) => {
      const candidateResults = props.store.results.filter(r => r.candidateId === c.id)
      return sum + candidateResults.reduce((s, r) => s + r.votes, 0)
    }, 0)

    listStats[list.id] = {
      name: list.name,
      color: list.color,
      votes: totalVotes,
      candidates: candidatesInList.length
    }
  })

  return listStats
})

const tablesByPosition = computed(() => {
  const positions = {}

  props.store.candidates.forEach(candidate => {
    if (!positions[candidate.position]) {
      positions[candidate.position] = []
    }
    positions[candidate.position].push(candidate)
  })

  return positions
})

const getPositionStats = (position) => {
  const candidates = tablesByPosition.value[position] || []
  const positionTotal = candidates.reduce((sum, c) => {
    const results = props.store.results.filter(r => r.candidateId === c.id)
    return sum + results.reduce((s, r) => s + r.votes, 0)
  }, 0)

  const listVotes = {}
  candidates.forEach(c => {
    const list = props.store.lists.find(l => l.id === c.listId)
    if (list) {
      const results = props.store.results.filter(r => r.candidateId === c.id)
      const votes = results.reduce((s, r) => s + r.votes, 0)
      listVotes[list.id] = (listVotes[list.id] || 0) + votes
    }
  })

  return { total: positionTotal, byList: listVotes }
}

const getTotalParticipation = computed(() => {
  return props.store.results.reduce((sum, r) => sum + r.votes, 0)
})

const getParticipationByProvince = computed(() => {
  const participation = {}

  props.store.provinces.forEach(province => {
    const mesas = props.store.tables.filter(t => t.provinceId === province.id)
    const votes = props.store.results.filter(r => {
      const mesa = props.store.tables.find(t => t.id === r.tableId)
      return mesa && mesa.provinceId === province.id
    }).reduce((sum, r) => sum + r.votes, 0)

    participation[province.id] = {
      name: province.name,
      mesas: mesas.length,
      votes: votes,
      mesasWithVotes: new Set(
        props.store.results
          .filter(r => {
            const mesa = props.store.tables.find(t => t.id === r.tableId)
            return mesa && mesa.provinceId === province.id
          })
          .map(r => r.tableId)
      ).size
    }
  })

  return participation
})
</script>

<template>
  <div class="results-view">
    <h2>📈 Análisis de Resultados</h2>

    <!-- API Ranking Component -->
    <RankingComponent />

    <!-- Candidate View -->
    <div class="section-card">
      <h3>👤 Resultados por Candidato</h3>

      <div class="filters">
        <label>Filtrar por Provincia:</label>
        <select v-model="selectedProvince" class="filter-select">
          <option value="">-- Todas las provincias --</option>
          <option v-for="p in store.provinces" :key="p.id" :value="p.id">
            {{ p.name }}
          </option>
        </select>
      </div>

      <div v-if="filteredCandidates.length === 0" class="empty-state">
        <p>No hay candidatos en la provincia seleccionada</p>
      </div>

      <div v-else class="candidates-results">
        <div v-for="candidate in filteredCandidates" :key="candidate.id" class="candidate-result">
          <div class="candidate-header">
            <div>
              <h4>{{ candidate.name }}</h4>
              <small>{{ candidate.position }}</small>
            </div>
            <div
              class="list-badge"
              :style="{ backgroundColor: store.lists.find(l => l.id === candidate.listId)?.color }"
            >
              {{ store.lists.find(l => l.id === candidate.listId)?.name }}
            </div>
          </div>
          <div class="stats">
            <div class="stat">
              <span class="stat-value">{{ getCandidateStats(candidate.id).votes }}</span>
              <span class="stat-label">Votos</span>
            </div>
            <div class="stat">
              <span class="stat-value">{{ getCandidateStats(candidate.id).percentage }}%</span>
              <span class="stat-label">% en Provincia</span>
            </div>
            <div class="stat">
              <span class="stat-value">{{ getCandidateStats(candidate.id).tablesWithVotes }}</span>
              <span class="stat-label">Mesas</span>
            </div>
          </div>
          <div class="progress-bar">
            <div
              class="progress-fill"
              :style="{ width: getCandidateStats(candidate.id).percentage + '%' }"
            ></div>
          </div>
        </div>
      </div>
    </div>

    <!-- List View -->
    <div class="section-card">
      <h3>📋 Votos por Lista (Agregado Nacional)</h3>
      <div class="lists-grid">
        <div v-for="(stats, listId) in getListStats" :key="listId" class="list-stat-card">
          <div class="list-color" :style="{ backgroundColor: stats.color }"></div>
          <div class="list-info">
            <h4>{{ stats.name }}</h4>
            <p class="votes">{{ stats.votes.toLocaleString() }} votos</p>
            <small>{{ stats.candidates }} candidatos</small>
          </div>
          <div class="list-percentage">
            {{
              getTotalParticipation > 0
                ? ((stats.votes / getTotalParticipation) * 100).toFixed(2)
                : 0
            }}%
          </div>
        </div>
      </div>
    </div>

    <!-- Position Statistics -->
    <div class="section-card">
      <h3>🏛️ Resultados por Cargo</h3>
      <div v-for="(candidates, position) in tablesByPosition" :key="position" class="position-table">
        <h4>{{ position }}</h4>
        <div class="position-stats">
          <div class="stats-header">
            <span>Lista</span>
            <span>Votos</span>
            <span>%</span>
          </div>
          <div v-for="list in store.lists" :key="list.id" class="stats-row">
            <div class="list-name" :style="{ backgroundColor: list.color }">
              {{ list.name }}
            </div>
            <div class="votes">{{ getPositionStats(position).byList[list.id] || 0 }}</div>
            <div class="percentage">
              {{
                getPositionStats(position).total > 0
                  ? (
                      ((getPositionStats(position).byList[list.id] || 0) /
                        getPositionStats(position).total) *
                      100
                    ).toFixed(2)
                  : 0
              }}%
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Participation -->
    <div class="section-card">
      <h3>📊 Participación por Provincia</h3>
      <div class="participation-table">
        <table>
          <thead>
            <tr>
              <th>Provincia</th>
              <th>Mesas</th>
              <th>Mesas con Votos</th>
              <th>Total Votos</th>
              <th>% Participación</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(p, provinceId) in getParticipationByProvince" :key="provinceId">
              <td><strong>{{ p.name }}</strong></td>
              <td>{{ p.mesas }}</td>
              <td>{{ p.mesasWithVotes }}</td>
              <td>{{ p.votes.toLocaleString() }}</td>
              <td>
                {{
                  p.mesas > 0 ? ((p.mesasWithVotes / p.mesas) * 100).toFixed(2) : 0
                }}%
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<style scoped>
.results-view {
  animation: fadeIn 0.3s ease;
}

h2 {
  color: #333;
  margin-bottom: 20px;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
}

h3 {
  color: #333;
  margin-top: 0;
  margin-bottom: 15px;
}

h4 {
  margin: 0 0 5px 0;
  color: #333;
}

.section-card {
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 25px;
}

.filters {
  margin-bottom: 20px;
  display: flex;
  gap: 10px;
  align-items: center;
}

.filter-select {
  padding: 8px 12px;
  border: 2px solid #e0e0e0;
  border-radius: 6px;
  font-size: 0.95em;
}

.filter-select:focus {
  outline: none;
  border-color: #667eea;
}

.empty-state {
  text-align: center;
  padding: 30px 20px;
  color: #999;
  background: #f5f5f5;
  border-radius: 6px;
}

.candidates-results {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.candidate-result {
  background: #f9f9f9;
  border-left: 4px solid #667eea;
  padding: 15px;
  border-radius: 6px;
}

.candidate-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  flex-wrap: wrap;
  gap: 10px;
}

.candidate-header h4 {
  margin: 0;
}

.candidate-header small {
  color: #999;
}

.list-badge {
  color: white;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 0.9em;
  font-weight: 500;
}

.stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 15px;
  margin-bottom: 12px;
}

.stat {
  text-align: center;
}

.stat-value {
  display: block;
  font-size: 1.5em;
  font-weight: bold;
  color: #667eea;
}

.stat-label {
  display: block;
  font-size: 0.85em;
  color: #999;
  margin-top: 4px;
}

.progress-bar {
  height: 8px;
  background: #e0e0e0;
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
  transition: width 0.3s ease;
}

.lists-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 15px;
}

.list-stat-card {
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  padding: 15px;
  display: flex;
  gap: 15px;
  align-items: center;
  transition: all 0.3s ease;
}

.list-stat-card:hover {
  border-color: #667eea;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.2);
}

.list-color {
  width: 50px;
  height: 50px;
  border-radius: 8px;
  flex-shrink: 0;
}

.list-info {
  flex: 1;
}

.list-info h4 {
  margin: 0 0 4px 0;
}

.list-info .votes {
  font-weight: 600;
  color: #667eea;
  margin: 4px 0;
}

.list-info small {
  color: #999;
}

.list-percentage {
  font-size: 1.8em;
  font-weight: bold;
  color: #667eea;
}

.position-table {
  margin-bottom: 20px;
  padding: 15px;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
}

.position-table h4 {
  margin-top: 0;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
}

.position-stats {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.stats-header {
  display: grid;
  grid-template-columns: 1fr 100px 80px;
  gap: 10px;
  font-weight: 600;
  padding: 10px;
  background: #f0f0f0;
  border-radius: 4px;
}

.stats-row {
  display: grid;
  grid-template-columns: 1fr 100px 80px;
  gap: 10px;
  padding: 10px;
  border-bottom: 1px solid #e0e0e0;
  align-items: center;
}

.list-name {
  color: white;
  padding: 8px 12px;
  border-radius: 4px;
  font-weight: 500;
}

.votes {
  text-align: center;
  font-weight: 500;
}

.percentage {
  text-align: center;
  font-weight: 600;
  color: #667eea;
}

.participation-table {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: #f0f0f0;
}

th {
  padding: 12px;
  text-align: left;
  font-weight: 600;
  border-bottom: 2px solid #e0e0e0;
}

td {
  padding: 12px;
  border-bottom: 1px solid #e0e0e0;
}

tbody tr:hover {
  background: #f9f9f9;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
</style>
