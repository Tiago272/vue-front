<script setup>
import { ref } from 'vue'

const props = defineProps({
  store: Object
})

const provinceName = ref('')
const searchFilter = ref('')

const addProvince = () => {
  if (provinceName.value.trim()) {
    if (!props.store.provinces.find(p => p.name === provinceName.value)) {
      props.store.provinces.push({
        id: Date.now(),
        name: provinceName.value
      })
      provinceName.value = ''
    } else {
      alert('La provincia ya existe')
    }
  }
}

const deleteProvince = (id) => {
  if (confirm('¿Eliminar provincia? Se eliminarán también sus candidatos y mesas')) {
    props.store.provinces = props.store.provinces.filter(p => p.id !== id)
    props.store.candidates = props.store.candidates.filter(c => c.provinceId !== id)
    props.store.tables = props.store.tables.filter(t => t.provinceId !== id)
  }
}

const filteredProvinces = () => {
  return props.store.provinces.filter(p =>
    p.name.toLowerCase().includes(searchFilter.value.toLowerCase())
  )
}
</script>

<template>
  <div class="provinces-manager">
    <h2>🗺️ Gestión de Provincias</h2>

    <div class="form-section">
      <div class="form-group">
        <label for="province-name">Nombre de la Provincia:</label>
        <input
          id="province-name"
          v-model="provinceName"
          type="text"
          placeholder="Ej: Buenos Aires"
          @keyup.enter="addProvince"
        />
      </div>
      <button @click="addProvince" class="btn btn-primary">Agregar Provincia</button>
    </div>

    <div class="search-section">
      <input
        v-model="searchFilter"
        type="text"
        placeholder="Buscar provincia..."
        class="search-input"
      />
    </div>

    <div v-if="filteredProvinces().length === 0" class="empty-state">
      <p>No hay provincias registradas</p>
    </div>

    <div v-else class="provinces-list">
      <div v-for="province in filteredProvinces()" :key="province.id" class="province-card">
        <div class="province-info">
          <h3>{{ province.name }}</h3>
          <small>ID: {{ province.id }}</small>
        </div>
        <button @click="deleteProvince(province.id)" class="btn btn-danger btn-sm">
          Eliminar
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.provinces-manager {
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

input[type="text"],
input[type="number"],
input[type="email"],
select,
textarea {
  padding: 12px;
  border: 2px solid #e0e0e0;
  border-radius: 6px;
  font-size: 1em;
  transition: border-color 0.3s ease;
  font-family: inherit;
}

input:focus,
select:focus,
textarea:focus {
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

.provinces-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 15px;
}

.province-card {
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  padding: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.3s ease;
}

.province-card:hover {
  border-color: #667eea;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.2);
}

.province-info h3 {
  margin: 0 0 5px 0;
  color: #333;
}

.province-info small {
  color: #999;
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
