<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  store: Object
})

const tableNumber = ref('')
const selectedProvinceId = ref('')
const selectedCircuit = ref('')
const address = ref('')
const searchFilter = ref('')
const fileInput = ref(null)

const addTable = () => {
  if (tableNumber.value && selectedProvinceId.value) {
    props.store.tables.push({
      id: Date.now(),
      tableNumber: tableNumber.value,
      provinceId: parseInt(selectedProvinceId.value),
      circuit: selectedCircuit.value,
      address: address.value
    })
    tableNumber.value = ''
    selectedProvinceId.value = ''
    selectedCircuit.value = ''
    address.value = ''
  } else {
    alert('Completa al menos el número de mesa y provincia')
  }
}

const deleteTable = (id) => {
  if (confirm('¿Eliminar mesa? Se eliminarán también sus resultados')) {
    props.store.tables = props.store.tables.filter(t => t.id !== id)
    props.store.results = props.store.results.filter(r => r.tableId !== id)
  }
}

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
        
        const tableRow = {}
        headers.forEach((h, idx) => {
          tableRow[h] = values[idx] || ''
        })

        if (tableRow['numero'] || tableRow['table_number'] || tableRow['numero_mesa']) {
          const numField = tableRow['numero'] || tableRow['table_number'] || tableRow['numero_mesa']
          const provinceField = tableRow['provincia'] || tableRow['province'] || ''
          const circuitField = tableRow['circuito'] || tableRow['circuit'] || ''
          const addressField = tableRow['domicilio'] || tableRow['address'] || ''

          const province = props.store.provinces.find(p =>
            p.name.toLowerCase().includes(provinceField.toLowerCase())
          )

          if (province) {
            props.store.tables.push({
              id: Date.now() + Math.random(),
              tableNumber: numField,
              provinceId: province.id,
              circuit: circuitField,
              address: addressField
            })
          }
        }
      }
      alert(`Se importaron ${props.store.tables.length} mesas`)
      fileInput.value.value = ''
    } catch (error) {
      alert('Error al importar: ' + error.message)
    }
  }
  reader.readAsText(file)
}

const filteredTables = computed(() => {
  return props.store.tables.filter(t => {
    const province = props.store.provinces.find(p => p.id === t.provinceId)
    const searchText = `${t.tableNumber} ${province?.name || ''} ${t.circuit}`.toLowerCase()
    return searchText.includes(searchFilter.value.toLowerCase())
  })
})

const getProvinceName = (id) => props.store.provinces.find(p => p.id === id)?.name || 'N/A'

const downloadTemplate = () => {
  const template = 'numero,provincia,circuito,domicilio\n1001,Buenos Aires,Central,Calle 1 y 2\n1002,Buenos Aires,Central,Calle 3 y 4\n'
  const element = document.createElement('a')
  element.setAttribute('href', 'data:text/csv;charset=utf-8,' + encodeURIComponent(template))
  element.setAttribute('download', 'template_mesas.csv')
  element.style.display = 'none'
  document.body.appendChild(element)
  element.click()
  document.body.removeChild(element)
}
</script>

<template>
  <div class="tables-manager">
    <h2>📍 Gestión de Mesas Electorales</h2>

    <div class="form-section">
      <div class="form-row">
        <div class="form-group">
          <label for="table-number">Número de Mesa:</label>
          <input
            id="table-number"
            v-model="tableNumber"
            type="text"
            placeholder="Ej: 1001"
          />
        </div>

        <div class="form-group">
          <label for="province-select">Provincia:</label>
          <select v-model="selectedProvinceId" id="province-select">
            <option value="">-- Seleccionar --</option>
            <option v-for="p in store.provinces" :key="p.id" :value="p.id">
              {{ p.name }}
            </option>
          </select>
        </div>

        <div class="form-group">
          <label for="circuit">Circuito:</label>
          <input
            id="circuit"
            v-model="selectedCircuit"
            type="text"
            placeholder="Ej: Central"
          />
        </div>

        <div class="form-group">
          <label for="address">Domicilio:</label>
          <input
            id="address"
            v-model="address"
            type="text"
            placeholder="Ej: Calle 1 y 2"
          />
        </div>
      </div>

      <div class="button-group">
        <button @click="addTable" class="btn btn-primary">Agregar Mesa</button>
      </div>
    </div>

    <div class="import-section">
      <h3>Importar Mesas</h3>
      <p>Formato CSV: numero, provincia, circuito, domicilio</p>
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

    <div class="search-section">
      <input
        v-model="searchFilter"
        type="text"
        placeholder="Buscar mesa..."
        class="search-input"
      />
    </div>

    <div v-if="filteredTables.length === 0" class="empty-state">
      <p>No hay mesas registradas</p>
    </div>

    <div v-else class="tables-table">
      <table>
        <thead>
          <tr>
            <th>Número Mesa</th>
            <th>Provincia</th>
            <th>Circuito</th>
            <th>Domicilio</th>
            <th>Votos</th>
            <th>Acciones</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="table in filteredTables" :key="table.id">
            <td><strong>{{ table.tableNumber }}</strong></td>
            <td>{{ getProvinceName(table.provinceId) }}</td>
            <td>{{ table.circuit || '-' }}</td>
            <td>{{ table.address || '-' }}</td>
            <td class="vote-count">
              {{ store.results.filter(r => r.tableId === table.id).reduce((sum, r) => sum + r.votes, 0) }}
            </td>
            <td>
              <button @click="deleteTable(table.id)" class="btn btn-danger btn-sm">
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
.tables-manager {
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
  margin: 0 0 10px 0;
}

.form-section {
  background: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 25px;
}

.form-row {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
  margin-bottom: 15px;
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

.button-group {
  display: flex;
  gap: 10px;
  justify-content: flex-end;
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

.tables-table {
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

.vote-count {
  font-weight: 600;
  color: #667eea;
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
