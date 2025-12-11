<script setup>
import { ref } from 'vue'

const props = defineProps({
  store: Object
})

const listName = ref('')
const selectedPreset = ref('')
const searchFilter = ref('')

const argentinianLists = [
  { name: 'La Libertad Avanza', color: '#FFD700' },
  { name: 'Unión por la Patria', color: '#3B5BDB' },
  { name: 'Juntos por el Cambio', color: '#FFB500' },
  { name: 'Frente de Izquierda', color: '#D32F2F' },
  { name: 'Hacemos por nuestro País', color: '#FF6F00' },
  { name: 'Movimiento Popular Neuquino', color: '#1976D2' },
  { name: 'Somos Germán', color: '#F57C00' },
  { name: 'Consenso Federal', color: '#388E3C' },
  { name: 'Propuesta Republicana (PRO)', color: '#1565C0' },
  { name: 'Radical UCR', color: '#2E7D32' },
  { name: 'Peronismo', color: '#0D47A1' },
  { name: 'Coalición Cívica', color: '#7B1FA2' }
]

const addList = () => {
  if (listName.value.trim()) {
    if (!props.store.lists.find(l => l.name === listName.value)) {
      props.store.lists.push({
        id: Date.now(),
        name: listName.value,
        color: generateColor()
      })
      listName.value = ''
    } else {
      alert('La lista ya existe')
    }
  }
}

const addPresetList = () => {
  if (selectedPreset.value) {
    const preset = argentinianLists.find(l => l.name === selectedPreset.value)
    if (preset) {
      if (!props.store.lists.find(l => l.name === preset.name)) {
        props.store.lists.push({
          id: Date.now(),
          name: preset.name,
          color: preset.color
        })
        selectedPreset.value = ''
      } else {
        alert('Esta lista ya existe')
      }
    }
  }
}

const deleteList = (id) => {
  if (confirm('¿Eliminar lista? Se eliminarán también sus candidatos y votos')) {
    props.store.lists = props.store.lists.filter(l => l.id !== id)
    props.store.candidates = props.store.candidates.filter(c => c.listId !== id)
    props.store.results = props.store.results.filter(r => {
      const candidate = props.store.candidates.find(c => c.id === r.candidateId)
      return candidate && candidate.listId !== id
    })
  }
}

const generateColor = () => {
  const colors = ['#667eea', '#764ba2', '#f093fb', '#4facfe', '#00f2fe', '#fa709a', '#fee140']
  return colors[Math.floor(Math.random() * colors.length)]
}

const getAvailablePresets = () => {
  return argentinianLists.filter(
    preset => !props.store.lists.find(l => l.name === preset.name)
  )
}

const filteredLists = () => {
  return props.store.lists.filter(l =>
    l.name.toLowerCase().includes(searchFilter.value.toLowerCase())
  )
}
</script>

<template>
  <div class="lists-manager">
    <h2>📋 Gestión de Listas Electorales</h2>

    <div class="form-section">
      <div class="form-group">
        <label for="preset-list">Seleccionar Lista (Argentina):</label>
        <select v-model="selectedPreset" id="preset-list">
          <option value="">-- Seleccionar lista predefinida --</option>
          <option v-for="list in getAvailablePresets()" :key="list.name" :value="list.name">
            {{ list.name }}
          </option>
        </select>
      </div>
      <button @click="addPresetList" class="btn btn-primary" :disabled="!selectedPreset">
        Agregar Lista
      </button>
    </div>

    <div class="divider">O crear una lista personalizada</div>

    <div class="form-section">
      <div class="form-group">
        <label for="list-name">Nombre Personalizado:</label>
        <input
          id="list-name"
          v-model="listName"
          type="text"
          placeholder="Ej: Mi lista personalizada"
          @keyup.enter="addList"
        />
      </div>
      <button @click="addList" class="btn btn-primary" :disabled="!listName.trim()">
        Agregar Personalizada
      </button>
    </div>

    <div class="search-section">
      <input
        v-model="searchFilter"
        type="text"
        placeholder="Buscar lista..."
        class="search-input"
      />
    </div>

    <div v-if="filteredLists().length === 0" class="empty-state">
      <p>No hay listas registradas</p>
    </div>

    <div v-else class="lists-grid">
      <div v-for="list in filteredLists()" :key="list.id" class="list-card">
        <div class="list-header">
          <div class="color-indicator" :style="{ backgroundColor: list.color }"></div>
          <h3>{{ list.name }}</h3>
        </div>
        <div class="list-meta">
          <small>ID: {{ list.id }}</small>
          <small>Candidatos: {{ store.candidates.filter(c => c.listId === list.id).length }}</small>
        </div>
        <button @click="deleteList(list.id)" class="btn btn-danger btn-sm">
          Eliminar
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.lists-manager {
  animation: fadeIn 0.3s ease;
}

h2 {
  color: #333;
  margin-bottom: 20px;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
}

.form-section {
  display: flex;
  gap: 15px;
  margin-bottom: 25px;
  background: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
  flex-wrap: wrap;
}

.form-group {
  flex: 1;
  min-width: 250px;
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
}

.btn-primary {
  background: #667eea;
  color: white;
  align-self: flex-end;
}

.btn-primary:hover:not(:disabled) {
  background: #5568d3;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.btn-primary:disabled {
  background: #ccc;
  cursor: not-allowed;
  opacity: 0.6;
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
  width: 100%;
}

.divider {
  text-align: center;
  margin: 30px 0 20px 0;
  color: #999;
  font-size: 0.95em;
  position: relative;
  padding: 10px 0;
}

.divider::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 1px;
  background: #e0e0e0;
  z-index: 0;
}

.divider {
  position: relative;
}

.divider::after {
  content: attr(data-text);
  position: relative;
  z-index: 1;
  background: white;
  padding: 0 10px;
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

.lists-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 15px;
}

.list-card {
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
  transition: all 0.3s ease;
}

.list-card:hover {
  border-color: #667eea;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.2);
}

.list-header {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 15px;
}

.color-indicator {
  width: 30px;
  height: 30px;
  border-radius: 6px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}

.list-header h3 {
  margin: 0;
  color: #333;
}

.list-meta {
  display: flex;
  flex-direction: column;
  gap: 5px;
  margin-bottom: 15px;
  color: #666;
}

.list-meta small {
  font-size: 0.9em;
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
