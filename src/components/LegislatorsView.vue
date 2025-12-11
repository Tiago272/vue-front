<script setup>
import { ref, onMounted } from 'vue'

const provinces = ref([])
const loading = ref(false)
const expandedProvince = ref(null)
const legislatorsByProvince = ref({})

// Lista de 24 provincias de Argentina
const argentineProvinces = [
  'Buenos Aires',
  'Catamarca',
  'Chaco',
  'Chubut',
  'Ciudad Autónoma de Buenos Aires',
  'Córdoba',
  'Corrientes',
  'Entre Ríos',
  'Formosa',
  'Jujuy',
  'La Pampa',
  'La Rioja',
  'Mendoza',
  'Misiones',
  'Neuquén',
  'Río Negro',
  'Salta',
  'San Juan',
  'San Luis',
  'Santa Cruz',
  'Santa Fe',
  'Santiago del Estero',
  'Tierra del Fuego',
  'Tucumán'
]

onMounted(() => {
  provinces.value = argentineProvinces
})

const toggleProvince = async (provinceName) => {
  if (expandedProvince.value === provinceName) {
    expandedProvince.value = null
    return
  }

  expandedProvince.value = provinceName

  // Si ya tenemos datos cargados, no hacer otra petición
  if (legislatorsByProvince.value[provinceName]) {
    return
  }

  loading.value = true
  try {
    const response = await fetch(`http://127.0.0.1:8000/api/resultados/legisladores?provincia=${encodeURIComponent(provinceName)}`)
    if (response.ok) {
      legislatorsByProvince.value[provinceName] = await response.json()
    } else {
      legislatorsByProvince.value[provinceName] = []
    }
  } catch (error) {
    console.error('Error cargando legisladores:', error)
    legislatorsByProvince.value[provinceName] = []
  } finally {
    loading.value = false
  }
}

const getLegislators = (provinceName) => {
  return legislatorsByProvince.value[provinceName] || []
}
</script>

<template>
  <div class="legislators-view">
    <h2>👨‍⚖️ Legisladores</h2>

    <div class="provinces-container">
      <div v-for="province in provinces" :key="province" class="province-item">
        <button
          @click="toggleProvince(province)"
          :class="{ 'expanded': expandedProvince === province }"
          class="province-button"
        >
          <span class="province-name">{{ province }}</span>
          <span class="expand-icon">{{ expandedProvince === province ? '▼' : '▶' }}</span>
        </button>

        <div v-if="expandedProvince === province" class="legislators-list">
          <div v-if="loading && !legislatorsByProvince[province]" class="loading-state">
            <p>Cargando legisladores...</p>
          </div>

          <div v-else-if="getLegislators(province).length === 0" class="empty-state">
            <p>No hay legisladores disponibles</p>
          </div>

          <div v-else>
            <div v-for="legislator in getLegislators(province)" :key="legislator.id" class="legislator-card">
              <div class="legislator-header">
                <span class="legislator-name">{{ legislator.nombre }}</span>
                <span class="legislator-cargo">{{ legislator.cargo }}</span>
              </div>
              <div class="legislator-details">
                <span v-if="legislator.lista" class="legislator-list">📋 {{ legislator.lista }}</span>
                <span v-if="legislator.alianza" class="legislator-alliance">🤝 {{ legislator.alianza }}</span>
                <span v-if="legislator.votos" class="legislator-votes">🗳️ {{ legislator.votos.toLocaleString() }} votos</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.legislators-view {
  background: white;
  border-radius: 10px;
  padding: 30px;
}

.legislators-view h2 {
  margin-top: 0;
  margin-bottom: 30px;
  color: #333;
  font-size: 1.5em;
  border-bottom: 2px solid #667eea;
  padding-bottom: 15px;
}

.provinces-container {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.province-item {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  transition: all 0.3s ease;
}

.province-item:hover {
  border-color: #667eea;
  box-shadow: 0 2px 8px rgba(102, 126, 234, 0.1);
}

.province-button {
  width: 100%;
  padding: 16px 20px;
  background: linear-gradient(135deg, #f5f5f5 0%, #ffffff 100%);
  border: none;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.3s ease;
  font-size: 1em;
  font-weight: 500;
  color: #333;
}

.province-button:hover {
  background: linear-gradient(135deg, #efefef 0%, #f9f9f9 100%);
}

.province-button.expanded {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.province-name {
  flex: 1;
  text-align: left;
}

.expand-icon {
  margin-left: 15px;
  transition: transform 0.3s ease;
  font-size: 0.9em;
}

.province-button.expanded .expand-icon {
  transform: rotate(180deg);
}

.legislators-list {
  background: #f9f9f9;
  padding: 20px;
  border-top: 1px solid #e0e0e0;
  animation: slideDown 0.3s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    max-height: 0;
    overflow: hidden;
  }
  to {
    opacity: 1;
    max-height: 1000px;
    overflow: visible;
  }
}

.loading-state {
  text-align: center;
  padding: 30px 20px;
  color: #667eea;
  font-weight: 500;
}

.empty-state {
  text-align: center;
  padding: 30px 20px;
  color: #999;
}

.legislator-card {
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  padding: 15px;
  margin-bottom: 12px;
  transition: all 0.3s ease;
}

.legislator-card:last-child {
  margin-bottom: 0;
}

.legislator-card:hover {
  border-color: #667eea;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.15);
  transform: translateX(5px);
}

.legislator-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  gap: 15px;
}

.legislator-name {
  font-weight: 600;
  color: #333;
  font-size: 1em;
  flex: 1;
}

.legislator-cargo {
  background: #667eea;
  color: white;
  padding: 4px 10px;
  border-radius: 4px;
  font-size: 0.8em;
  font-weight: 500;
  white-space: nowrap;
}

.legislator-details {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  font-size: 0.9em;
}

.legislator-list,
.legislator-alliance,
.legislator-votes {
  padding: 4px 8px;
  background: #f0f0f0;
  border-radius: 4px;
  color: #666;
}

.legislator-votes {
  background: #e8f5e9;
  color: #2e7d32;
  font-weight: 600;
}

@media (max-width: 768px) {
  .legislators-view {
    padding: 20px;
  }

  .legislator-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .legislator-cargo {
    align-self: flex-start;
  }

  .province-button {
    padding: 12px 15px;
    font-size: 0.95em;
  }

  .legislators-list {
    padding: 15px;
  }

  .legislator-card {
    padding: 12px;
  }
}
</style>
