<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  store: Object
})

const selectedTableId = ref('')
const selectedCandidateId = ref('')
const votes = ref('')
const fileInput = ref(null)

const addVotes = () => {
  if (selectedTableId.value && selectedCandidateId.value && votes.value) {
    const existingResult = props.store.results.find(
      r => r.tableId === parseInt(selectedTableId.value) && 
           r.candidateId === parseInt(selectedCandidateId.value)
    )

    if (existingResult) {
      existingResult.votes = parseInt(votes.value)
    } else {
      props.store.results.push({
        id: Date.now(),
        tableId: parseInt(selectedTableId.value),
        candidateId: parseInt(selectedCandidateId.value),
        votes: parseInt(votes.value)
      })
    }
    selectedTableId.value = ''
    selectedCandidateId.value = ''
    votes.value = ''
  } else {
    alert('Completa todos los campos')
  }
}

const getCandidatesForTable = computed(() => {
  if (!selectedTableId.value) return []
  const table = props.store.tables.find(t => t.id === parseInt(selectedTableId.value))
  if (!table) return []
  return props.store.candidates.filter(c => c.provinceId === table.provinceId)
})

const getTableInfo = computed(() => {
  if (!selectedTableId.value) return ''
  const table = props.store.tables.find(t => t.id === parseInt(selectedTableId.value))
  if (!table) return ''
  const province = props.store.provinces.find(p => p.id === table.provinceId)
  return `Mesa ${table.tableNumber} - ${province?.name}`
})

const getCandidateInfo = computed(() => {
  if (!selectedCandidateId.value) return ''
  const candidate = props.store.candidates.find(c => c.id === parseInt(selectedCandidateId.value))
  if (!candidate) return ''
  const list = props.store.lists.find(l => l.id === candidate.listId)
  return `${candidate.name} (${list?.name})`
})

const handleImport = (event) => {
  const file = event.target.files[0]
  if (!file) return

  const reader = new FileReader()
  reader.onload = (e) => {
    try {
      const lines = e.target.result.split('\n')
      const headers = lines[0].split(',').map(h => h.trim().toLowerCase())

      for (let i = 1; i < lines.length; i++) {
        if (!lines[i].trim()) continue
        const values = lines[i].split(',').map(v => v.trim())

        const row = {}
        headers.forEach((h, idx) => {
          row[h] = values[idx] || ''
        })

        const tableNum = row['numero_mesa'] || row['mesa'] || row['table_number'] || ''
        const candidateName = row['candidato'] || row['candidate'] || ''
        const votesCount = parseInt(row['votos'] || row['votes'] || '0')

        if (!tableNum || !candidateName || votesCount === 0) continue

        const table = props.store.tables.find(t => t.tableNumber === tableNum)
        const candidate = props.store.candidates.find(c => c.name.toLowerCase().includes(candidateName.toLowerCase()))

        if (table && candidate) {
          const existingResult = props.store.results.find(
            r => r.tableId === table.id && r.candidateId === candidate.id
          )

          if (existingResult) {
            existingResult.votes = votesCount
          } else {
            props.store.results.push({
              id: Date.now() + Math.random(),
              tableId: table.id,
              candidateId: candidate.id,
              votes: votesCount
            })
          }
        }
      }
      alert('Resultados importados exitosamente')
      fileInput.value.value = ''
    } catch (error) {
      alert('Error al importar: ' + error.message)
    }
  }
  reader.readAsText(file)
}

const downloadTemplate = () => {
  const template = 'numero_mesa,candidato,votos\n1001,Juan Pérez,150\n1001,María García,120\n1002,Juan Pérez,145\n'
  const element = document.createElement('a')
  element.setAttribute('href', 'data:text/csv;charset=utf-8,' + encodeURIComponent(template))
  element.setAttribute('download', 'template_resultados.csv')
  element.style.display = 'none'
  document.body.appendChild(element)
  element.click()
  document.body.removeChild(element)
}
</script>

<template>
  <div class="results-input">
    <h2>📝 Ingreso de Resultados</h2>

    <div class="form-section">
      <div class="form-group">
        <label for="table-select">Mesa Electoral:</label>
        <select v-model="selectedTableId" id="table-select">
          <option value="">-- Seleccionar mesa --</option>
          <option v-for="t in store.tables" :key="t.id" :value="t.id">
            Mesa {{ t.tableNumber }}
          </option>
        </select>
        <small v-if="getTableInfo" class="info-text">{{ getTableInfo }}</small>
      </div>

      <div class="form-group">
        <label for="candidate-select">Candidato:</label>
        <select v-model="selectedCandidateId" id="candidate-select" :disabled="!selectedTableId">
          <option value="">-- Seleccionar candidato --</option>
          <option v-for="c in getCandidatesForTable" :key="c.id" :value="c.id">
            {{ c.name }} - {{ c.position }}
          </option>
        </select>
        <small v-if="getCandidateInfo" class="info-text">{{ getCandidateInfo }}</small>
      </div>

      <div class="form-group">
        <label for="votes">Votos:</label>
        <input
          id="votes"
          v-model="votes"
          type="number"
          placeholder="0"
          min="0"
          @keyup.enter="addVotes"
        />
      </div>

      <button @click="addVotes" class="btn btn-primary">Registrar Votos</button>
    </div>

    <div class="import-section">
      <h3>Importar Resultados</h3>
      <p>Formato CSV: numero_mesa, candidato, votos</p>
      <div class="import-buttons">
        <button @click="downloadTemplate" class="btn btn-secondary">
          📥 Descargar Template
        </button>
        <label class="btn btn-secondary">
          📤 Importar CSV
          <input
            ref="fileInput"
            type="file"
            accept=".csv"
            @change="handleImport"
            style="display: none"
          />
        </label>
      </div>
    </div>

    <div v-if="store.results.length === 0" class="empty-state">
      <p>No hay resultados registrados</p>
    </div>

    <div v-else class="results-summary">
      <h3>Últimos Registros</h3>
      <div class="results-list">
        <div
          v-for="result in store.results.slice(-10).reverse()"
          :key="result.id"
          class="result-item"
        >
          <div class="result-info">
            <strong>{{
              store.candidates.find(c => c.id === result.candidateId)?.name
            }}</strong>
            <span class="table-info">
              Mesa {{ store.tables.find(t => t.id === result.tableId)?.tableNumber }}
            </span>
          </div>
          <div class="result-votes">{{ result.votes }} votos</div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.results-input {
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
  margin: 0 0 15px 0;
}

.form-section {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
  margin-bottom: 25px;
  background: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

label {
  margin-bottom: 8px;
  font-weight: 500;
  color: #333;
}

input,
select {
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 6px;
  font-size: 1em;
  transition: border-color 0.3s ease;
  font-family: inherit;
}

input:focus,
select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

select:disabled {
  background: #f0f0f0;
  cursor: not-allowed;
}

.info-text {
  margin-top: 5px;
  color: #667eea;
  font-size: 0.9em;
}

.btn {
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1em;
  font-weight: 500;
  transition: all 0.3s ease;
  white-space: nowrap;
}

.btn-primary {
  background: #667eea;
  color: white;
  grid-column: 1 / -1;
}

.btn-primary:hover {
  background: #5568d3;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.btn-secondary {
  background: #4facfe;
  color: white;
}

.btn-secondary:hover {
  background: #3d95e6;
}

.import-section {
  background: #f0f7ff;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 25px;
  border-left: 4px solid #4facfe;
}

.import-buttons {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: #999;
  font-size: 1.1em;
  background: #f5f5f5;
  border-radius: 8px;
}

.results-summary {
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
  margin-top: 20px;
}

.results-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.result-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px;
  background: #f9f9f9;
  border-radius: 6px;
  border-left: 4px solid #667eea;
}

.result-info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.table-info {
  font-size: 0.85em;
  color: #999;
}

.result-votes {
  font-weight: 600;
  color: #667eea;
  font-size: 1.1em;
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
