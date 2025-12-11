<script setup>
import { ref, computed } from 'vue'

// recibir store opcional (si App.vue lo pasa)
const props = defineProps({ store: Object })

const legislatorsFormat = ref('csv')
const rankingProvince = ref('Buenos Aires')
const rankingFormat = ref('csv')
const loading = ref(false)
const message = ref('')
const messageType = ref('')

// Soporte para que el usuario pegue o suba un JSON de ranking
const jsonInput = ref('')
const jsonFormat = ref('csv')
const jsonFilename = ref('ranking_custom')
const uploadedFile = ref(null)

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

const downloadFile = (content, filename, format) => {
  const mimeType = format === 'csv' ? 'text/csv' : 'application/json'
  const element = document.createElement('a')
  element.setAttribute('href', `data:${mimeType};charset=utf-8,` + encodeURIComponent(content))
  element.setAttribute('download', filename)
  element.style.display = 'none'
  document.body.appendChild(element)
  element.click()
  document.body.removeChild(element)
}

const transformRankingToCSV = (data) => {
  // data: array de objetos { lista, provincia, cargo, alianza, votos }
  const listasMap = {}
  data.forEach(item => {
    if (!listasMap[item.lista]) {
      listasMap[item.lista] = {
        votos: 0,
        alianza: item.alianza || '',
        cargos: new Set()
      }
    }
    listasMap[item.lista].votos += Number(item.votos || 0)
    if (item.cargo) listasMap[item.lista].cargos.add(item.cargo)
  })

  const sorted = Object.entries(listasMap)
    .map(([nombre, info]) => ({ nombre, votos: info.votos, alianza: info.alianza, cargos: Array.from(info.cargos).join('; ') }))
    .sort((a, b) => b.votos - a.votos)

  const total = sorted.reduce((s, l) => s + l.votos, 0)

  let csv = 'Rank,Lista,Votos,Porcentaje,Alianza,Cargos\n'
  sorted.forEach((l, i) => {
    const pct = total > 0 ? ((l.votos / total) * 100).toFixed(2) + '%' : '0%'
    csv += `${i + 1},"${l.nombre}",${l.votos},${pct},"${l.alianza}","${l.cargos}"\n`
  })

  return csv
}

const handleJSONFileUpload = async (e) => {
  const f = e.target.files && e.target.files[0]
  if (!f) return
  uploadedFile.value = f
  try {
    const txt = await f.text()
    jsonInput.value = txt
    message.value = `Archivo cargado: ${f.name}`
    messageType.value = 'success'
  } catch (err) {
    message.value = 'No se pudo leer el archivo: ' + err.message
    messageType.value = 'error'
  }
}

const exportFromJSONInput = () => {
  if (!jsonInput.value) {
    message.value = 'Pega o sube un JSON válido primero.'
    messageType.value = 'error'
    return
  }

  let parsed
  try {
    parsed = JSON.parse(jsonInput.value)
    if (!Array.isArray(parsed)) throw new Error('Se esperaba un arreglo JSON')
  } catch (err) {
    message.value = 'JSON inválido: ' + err.message
    messageType.value = 'error'
    return
  }

  const fmt = jsonFormat.value
  const filename = `${jsonFilename.value}.${fmt}`

  if (fmt === 'csv') {
    const csv = transformRankingToCSV(parsed)
    downloadFile(csv, filename, 'csv')
  } else {
    downloadFile(JSON.stringify(parsed, null, 2), filename, 'json')
  }

  message.value = `Exportado como ${fmt.toUpperCase()}`
  messageType.value = 'success'
}

const exportLegislators = async () => {
  loading.value = true
  message.value = ''

  try {
    const response = await fetch('http://127.0.0.1:8000/api/resultados/legisladores/all')
    if (!response.ok) {
      throw new Error('Error al obtener legisladores')
    }

    const data = await response.json()
    let content = ''
    const filename = `legisladores_todas_provincias.${legislatorsFormat.value}`

    if (legislatorsFormat.value === 'csv') {
      // Generar CSV
      content = 'Nombre,Cargo,Lista,Alianza,Votos,Provincia\n'
      data.forEach(legislator => {
        content += `"${legislator.nombre}","${legislator.cargo}","${legislator.lista || ''}","${legislator.alianza || ''}",${legislator.votos || 0},"${legislator.provincia}"\n`
      })
    } else {
      // Generar JSON
      content = JSON.stringify(data, null, 2)
    }

    downloadFile(content, filename, legislatorsFormat.value)
    message.value = `Legisladores exportados correctamente como ${legislatorsFormat.value.toUpperCase()}`
    messageType.value = 'success'
  } catch (error) {
    message.value = 'Error al exportar legisladores: ' + error.message
    messageType.value = 'error'
    console.error('Error:', error)
  } finally {
    loading.value = false
  }
}

const exportRanking = async () => {
  loading.value = true
  message.value = ''

  try {
    const response = await fetch(`http://127.0.0.1:8000/api/resultados/ranking?provincia=${encodeURIComponent(rankingProvince.value)}`)
    if (!response.ok) {
      throw new Error('Error al obtener ranking')
    }

    const data = await response.json()
    let content = ''
    const filename = `ranking_${rankingProvince.value.replace(/\s+/g, '_').toLowerCase()}.${rankingFormat.value}`

    if (rankingFormat.value === 'csv') {
      // Generar CSV
      content = 'provincia,cargo,lista,alianza\n'
      
      // Agrupar y ordenar por votos
      const listasMap = {}
      data.forEach(item => {
        if (!listasMap[item.lista]) {
          listasMap[item.lista] = {
            votos: 0,
            alianza: item.alianza,
            cargos: new Set()
          }
        }
        listasMap[item.lista].votos += item.votos
        listasMap[item.lista].cargos.add(item.cargo)
      })

      const sortedListas = Object.entries(listasMap)
        .map(([nombre, info]) => ({
          nombre,
          votos: info.votos,
          alianza: info.alianza,
          cargos: Array.from(info.cargos).join('; ')
        }))
        .sort((a, b) => b.votos - a.votos)

      const totalVotos = sortedListas.reduce((sum, l) => sum + l.votos, 0)

      sortedListas.forEach((lista, index) => {
        const percentage = totalVotos > 0 ? ((lista.votos / totalVotos) * 100).toFixed(2) : 0
        content += `${index + 1},"${lista.nombre}",${lista.votos},${percentage}%,"${lista.alianza}","${lista.cargos}"\n`
      })
    } else {
      // Generar JSON
      content = JSON.stringify(data, null, 2)
    }

    downloadFile(content, filename, rankingFormat.value)
    message.value = `Ranking de ${rankingProvince.value} exportado correctamente como ${rankingFormat.value.toUpperCase()}`
    messageType.value = 'success'
  } catch (error) {
    message.value = 'Error al exportar ranking: ' + error.message
    messageType.value = 'error'
    console.error('Error:', error)
  } finally {
    loading.value = false
  }
}

const getTotalParticipation = computed(() => {
  if (!props || !props.store || !Array.isArray(props.store.results)) return 0
  return props.store.results.reduce((sum, r) => sum + (Number(r.votes) || 0), 0)
})

const getParticipationByProvince = computed(() => {
  const participation = {}
  if (!props || !props.store) return participation

  (props.store.provinces || []).forEach(province => {
    const mesas = (props.store.tables || []).filter(t => t.provinceId === province.id)
    const votes = (props.store.results || []).filter(r => {
      const mesa = (props.store.tables || []).find(t => t.id === r.tableId)
      return mesa && mesa.provinceId === province.id
    }).reduce((sum, r) => sum + (Number(r.votes) || 0), 0)

    participation[province.id] = {
      name: province.name,
      mesas: mesas.length,
      votes: votes,
      mesasWithVotes: new Set(
        (props.store.results || [])
          .filter(r => {
            const mesa = (props.store.tables || []).find(t => t.id === r.tableId)
            return mesa && mesa.provinceId === province.id
          })
          .map(r => r.tableId)
      ).size
    }
  })

  return participation
})

const getListStats = computed(() => {
  const map = {}
  if (!props || !props.store) return map

  (props.store.lists || []).forEach(l => {
    map[l.id] = { name: l.name || l.title || 'Lista', votes: 0 }
  })

  ;(props.store.results || []).forEach(r => {
    const cand = (props.store.candidates || []).find(c => c.id === r.candidateId)
    if (!cand) return
    const list = (props.store.lists || []).find(l => l.id === cand.listId)
    if (!list) return
    if (!map[list.id]) map[list.id] = { name: list.name || 'Lista', votes: 0 }
    map[list.id].votes += Number(r.votes) || 0
  })

  return map
})

const exportToCSV = (filename, content) => {
  const element = document.createElement('a')
  element.setAttribute('href', 'data:text/csv;charset=utf-8,' + encodeURIComponent(content))
  element.setAttribute('download', filename)
  element.style.display = 'none'
  document.body.appendChild(element)
  element.click()
  document.body.removeChild(element)
}

const exportProvincialTable = () => {
  let csv = 'Provincia,Mesas,Mesas con Votos,Total Votos,% Participación\n'

  Object.values(getParticipationByProvince.value).forEach(p => {
    const participation = p.mesas > 0 ? ((p.mesasWithVotes / p.mesas) * 100).toFixed(2) : 0
    csv += `"${p.name}",${p.mesas},${p.mesasWithVotes},${p.votes},${participation}\n`
  })

  exportToCSV('tabla_provincial.csv', csv)
}

const exportNationalSummary = () => {
  let csv = 'Lista,Votos,%\n'

  Object.values(getListStats.value).forEach(stats => {
    const percentage =
      getTotalParticipation.value > 0
        ? ((stats.votes / getTotalParticipation.value) * 100).toFixed(2)
        : 0
    csv += `"${stats.name}",${stats.votes},${percentage}\n`
  })

  csv += '\n'
  csv += 'RESUMEN NACIONAL\n'
  csv += `Total Votos,${getTotalParticipation.value}\n`
  csv += `Total Mesas,${props.store.tables.length}\n`
  csv += `Mesas con Votos,${new Set(props.store.results.map(r => r.tableId)).size}\n`

  exportToCSV('resumen_nacional.csv', csv)
}

const exportDetailedResults = () => {
  let csv = 'Candidato,Lista,Provincia,Cargo,Votos,Porcentaje Provincia\n'

  props.store.candidates.forEach(candidate => {
    const province = props.store.provinces.find(p => p.id === candidate.provinceId)
    const list = props.store.lists.find(l => l.id === candidate.listId)

    const results = props.store.results.filter(r => r.candidateId === candidate.id)
    const totalVotes = results.reduce((sum, r) => sum + r.votes, 0)

    const totalVotesInProvince = props.store.results
      .filter(r => {
        const cand = props.store.candidates.find(c => c.id === r.candidateId)
        return cand && cand.provinceId === candidate.provinceId
      })
      .reduce((sum, r) => sum + r.votes, 0)

    const percentage = totalVotesInProvince ? ((totalVotes / totalVotesInProvince) * 100).toFixed(2) : 0

    csv += `"${candidate.name}","${list?.name}","${province?.name}","${candidate.position}",${totalVotes},${percentage}\n`
  })

  exportToCSV('resultados_detallados.csv', csv)
}

const exportAllData = () => {
}
</script>

<template>
  <div class="export-data">
    <h2>💾 Exportar Datos</h2>

    <!-- Export Legislators -->
    <div class="export-section">
      <div class="section-header">
        <h3>👨‍⚖️ Exportar Legisladores</h3>
        <p>Descargar legisladores de todas las provincias</p>
      </div>

      <div class="export-controls">
        <div class="control-group">
          <label>Formato:</label>
          <div class="format-options">
            <label class="radio-label">
              <input v-model="legislatorsFormat" type="radio" value="csv" />
              <span>CSV (📊 Tabla)</span>
            </label>
            <label class="radio-label">
              <input v-model="legislatorsFormat" type="radio" value="json" />
              <span>JSON (📋 Datos)</span>
            </label>
          </div>
        </div>

        <button @click="exportLegislators" :disabled="loading" class="export-btn export-btn-primary">
          {{ loading ? 'Exportando...' : '📥 Exportar Legisladores' }}
        </button>
      </div>
    </div>

    <!-- Export Ranking -->
    <div class="export-section">
      <div class="section-header">
        <h3>🏆 Exportar Ranking de Listas</h3>
        <p>Descargar ranking de listas por provincia</p>
      </div>

      <div class="export-controls">
        <div class="control-group">
          <label>Provincia:</label>
          <select v-model="rankingProvince" class="province-select">
            <option v-for="province in argentineProvinces" :key="province" :value="province">
              {{ province }}
            </option>
          </select>
        </div>

        <div class="control-group">
          <label>Formato:</label>
          <div class="format-options">
            <label class="radio-label">
              <input v-model="rankingFormat" type="radio" value="csv" />
              <span>CSV (📊 Tabla)</span>
            </label>
            <label class="radio-label">
              <input v-model="rankingFormat" type="radio" value="json" />
              <span>JSON (📋 Datos)</span>
            </label>
          </div>
        </div>

        <button @click="exportRanking" :disabled="loading" class="export-btn export-btn-success">
          {{ loading ? 'Exportando...' : '📥 Exportar Ranking' }}
        </button>
      </div>
    </div>

    <!-- Message -->
    <!-- Export desde JSON (pegar o subir) -->
    <div class="export-section">
      <div class="section-header">
        <h3>🧩 Exportar desde JSON</h3>
        <p>Pega aquí el JSON de ranking (o sube un archivo .json) y elige formato</p>
      </div>

      <div class="export-controls">
        <div class="control-group">
          <label>JSON (pegar o subir):</label>
          <textarea v-model="jsonInput" rows="6" placeholder='Pega aquí el JSON del ranking...'></textarea>
          <input type="file" accept="application/json" @change="handleJSONFileUpload" />
        </div>

        <div class="control-group">
          <label>Nombre de archivo:</label>
          <input v-model="jsonFilename" placeholder="ranking_custom" />
        </div>

        <div class="control-group">
          <label>Formato de exportación:</label>
          <div class="format-options">
            <label class="radio-label">
              <input v-model="jsonFormat" type="radio" value="csv" />
              <span>CSV (📊 Tabla)</span>
            </label>
            <label class="radio-label">
              <input v-model="jsonFormat" type="radio" value="json" />
              <span>JSON (📋 Datos)</span>
            </label>
          </div>
        </div>

        <button @click="exportFromJSONInput" :disabled="loading" class="export-btn export-btn-primary">
          {{ loading ? 'Exportando...' : '📥 Exportar desde JSON' }}
        </button>
      </div>
    </div>
    <div v-if="message" :class="['message', messageType]">
      <span class="message-icon">
        {{ messageType === 'success' ? '✓' : '✕' }}
      </span>
      {{ message }}
    </div>
  </div>
</template>

<style scoped>
.export-data {
  animation: fadeIn 0.3s ease;
}

h2 {
  color: #333;
  margin-bottom: 30px;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
  font-size: 1.5em;
}

.export-section {
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 10px;
  padding: 25px;
  margin-bottom: 25px;
  transition: all 0.3s ease;
}

.export-section:hover {
  border-color: #667eea;
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.1);
}

.section-header {
  margin-bottom: 20px;
  border-bottom: 2px solid #f0f0f0;
  padding-bottom: 15px;
}

.section-header h3 {
  margin: 0 0 5px 0;
  color: #333;
  font-size: 1.2em;
}

.section-header p {
  margin: 0;
  color: #999;
  font-size: 0.9em;
}

.export-controls {
  display: flex;
  flex-direction: column;
  gap: 15px;
  flex-wrap: wrap;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.control-group label {
  font-weight: 600;
  color: #333;
}

.format-options {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.radio-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-weight: 500;
  color: #666;
}

.radio-label input[type="radio"] {
  cursor: pointer;
}

.radio-label span {
  user-select: none;
}

.province-select {
  padding: 10px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 1em;
  color: #333;
  cursor: pointer;
  transition: all 0.3s ease;
  background: white;
}

.province-select:hover {
  border-color: #667eea;
}

.province-select:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.export-btn {
  padding: 12px 24px;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  color: white;
  font-size: 1em;
  align-self: flex-start;
}

.export-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.export-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.export-btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.export-btn-success {
  background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
}

.message {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 15px;
  border-radius: 6px;
  font-weight: 500;
  animation: slideIn 0.3s ease;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.message.success {
  background: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.message.error {
  background: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

.message-icon {
  font-weight: bold;
  font-size: 1.2em;
}

@media (max-width: 768px) {
  .export-controls {
    flex-direction: column;
  }

  .control-group {
    width: 100%;
  }

  .export-btn {
    width: 100%;
  }

  .format-options {
    flex-direction: column;
  }

  .radio-label {
    margin-bottom: 5px;
  }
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
