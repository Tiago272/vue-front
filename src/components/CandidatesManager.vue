<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  store: Object
})

const candidateName = ref('')
const selectedProvinceId = ref('')
const selectedListId = ref('')
const selectedPosition = ref('')
const searchFilter = ref('')

const positions = ref([
  'Diputado',
  'Senador',
  'Gobernador',
  'Intendente',
  'Concejal'
])

const addCandidate = () => {
  if (candidateName.value.trim() && selectedProvinceId.value && selectedListId.value && selectedPosition.value) {
    props.store.candidates.push({
      id: Date.now(),
      name: candidateName.value,
      provinceId: parseInt(selectedProvinceId.value),
      listId: parseInt(selectedListId.value),
      position: selectedPosition.value
    })
    candidateName.value = ''
    selectedProvinceId.value = ''
    selectedListId.value = ''
    selectedPosition.value = ''
  } else {
    alert('Completa todos los campos')
  }
}

const deleteCandidate = (id) => {
  props.store.candidates = props.store.candidates.filter(c => c.id !== id)
  props.store.results = props.store.results.filter(r => r.candidateId !== id)
}

const filteredCandidates = computed(() => {
  return props.store.candidates.filter(c => {
    const province = props.store.provinces.find(p => p.id === c.provinceId)
    const list = props.store.lists.find(l => l.id === c.listId)
    const searchText = `${c.name} ${province?.name || ''} ${list?.name || ''}`.toLowerCase()
    return searchText.includes(searchFilter.value.toLowerCase())
  })
})

const getProvinceName = (id) => props.store.provinces.find(p => p.id === id)?.name || 'N/A'
const getListName = (id) => props.store.lists.find(l => l.id === id)?.name || 'N/A'
const getListColor = (id) => props.store.lists.find(l => l.id === id)?.color || '#ccc'
</script>

<template>
  <div class="candidates-manager">
    <h2>👥 Gestión de Candidatos</h2>

    <div class="form-section">
      <div class="form-group">
        <label for="candidate-name">Nombre del Candidato:</label>
        <input
          id="candidate-name"
          v-model="candidateName"
          type="text"
          placeholder="Ej: Juan Pérez"
        />
      </div>

      <div class="form-group">
        <label for="province-select">Provincia:</label>
        <select v-model="selectedProvinceId" id="province-select">
          <option value="">-- Seleccionar provincia --</option>
          <option v-for="p in store.provinces" :key="p.id" :value="p.id">
            {{ p.name }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="list-select">Lista:</label>
        <select v-model="selectedListId" id="list-select">
          <option value="">-- Seleccionar lista --</option>
          <option v-for="l in store.lists" :key="l.id" :value="l.id">
            {{ l.name }}
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="position-select">Cargo:</label>
        <select v-model="selectedPosition" id="position-select">
          <option value="">-- Seleccionar cargo --</option>
          <option v-for="pos in positions" :key="pos" :value="pos">
            {{ pos }}
          </option>
        </select>
      </div>

      <button @click="addCandidate" class="btn btn-primary">Agregar Candidato</button>
    </div>

    <div class="search-section">
      <input
        v-model="searchFilter"
        type="text"
        placeholder="Buscar candidato..."
        class="search-input"
      />
    </div>

    <div v-if="filteredCandidates.length === 0" class="empty-state">
      <p>No hay candidatos registrados</p>
    </div>

    <div v-else class="candidates-table">
      <table>
        <thead>
          <tr>
            <th>Candidato</th>
            <th>Provincia</th>
            <th>Lista</th>
            <th>Cargo</th>
            <th>Acciones</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="candidate in filteredCandidates" :key="candidate.id">
            <td>
              <strong>{{ candidate.name }}</strong>
            </td>
            <td>{{ getProvinceName(candidate.provinceId) }}</td>
            <td>
              <span class="list-badge" :style="{ backgroundColor: getListColor(candidate.listId) }">
                {{ getListName(candidate.listId) }}
              </span>
            </td>
            <td>{{ candidate.position }}</td>
            <td>
              <button @click="deleteCandidate(candidate.id)" class="btn btn-danger btn-sm">
                Eliminar
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style scoped>
.candidates-manager {
  animation: fadeIn 0.3s ease;
}

h2 {
  color: #333;
  margin-bottom: 20px;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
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

.btn {
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1em;
  font-weight: 500;
  transition: all 0.3s ease;
  white-space: nowrap;
  align-self: flex-end;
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

.btn-danger {
  background: #ff6b6b;
  color: white;
}

.btn-danger:hover {
  background: #ee5a52;
}

.btn-sm {
  padding: 8px 16px;
  font-size: 0.9em;
  align-self: auto;
}

.search-section {
  margin-bottom: 20px;
}

.search-input {
  width: 100%;
  max-width: 300px;
  padding: 10px 15px;
  border: 2px solid #e0e0e0;
  border-radius: 6px;
}

.empty-state {
  text-align: center;
  padding: 40px 20px;
  color: #999;
  font-size: 1.1em;
  background: #f5f5f5;
  border-radius: 8px;
}

.candidates-table {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  background: white;
}

thead {
  background: #f0f0f0;
}

th {
  padding: 15px;
  text-align: left;
  font-weight: 600;
  color: #333;
  border-bottom: 2px solid #e0e0e0;
}

td {
  padding: 15px;
  border-bottom: 1px solid #e0e0e0;
}

tr:hover {
  background: #f9f9f9;
}

.list-badge {
  display: inline-block;
  color: white;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 0.9em;
  font-weight: 500;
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
