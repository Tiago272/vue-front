<script setup>
import { ref } from 'vue'

const file = ref(null)
const loading = ref(false)
const message = ref('')
const messageType = ref('') // 'success' o 'error'

const handleFileSelect = (event) => {
  const selectedFile = event.target.files[0]
  if (selectedFile) {
    const extension = selectedFile.name.split('.').pop().toLowerCase()
    if (extension === 'csv' || extension === 'json') {
      file.value = selectedFile
      message.value = ''
    } else {
      message.value = 'Por favor selecciona un archivo CSV o JSON'
      messageType.value = 'error'
      file.value = null
    }
  }
}

const uploadFile = async () => {
  if (!file.value) {
    message.value = 'Por favor selecciona un archivo'
    messageType.value = 'error'
    return
  }

  loading.value = true
  message.value = ''

  try {
    const formData = new FormData()
    formData.append('archivo', file.value)

    const response = await fetch('http://127.0.0.1:8000/api/import', {
      method: 'POST',
      body: formData
    })

    const result = await response.json()

    if (response.ok) {
      message.value = result.message || 'Archivo importado exitosamente'
      messageType.value = 'success'
      file.value = null
      // Limpiar el input
      const fileInput = document.getElementById('file-input')
      if (fileInput) {
        fileInput.value = ''
      }
    } else {
      message.value = result.message || 'Error al importar el archivo'
      messageType.value = 'error'
    }
  } catch (error) {
    message.value = 'Error al importar: ' + error.message
    messageType.value = 'error'
    console.error('Error:', error)
  } finally {
    loading.value = false
  }
}

const getFileExtension = () => {
  if (!file.value) return ''
  return file.value.name.split('.').pop().toUpperCase()
}
</script>

<template>
  <div class="import-section">
    <h3>📥 Importar Datos</h3>
    
    <div class="import-container">
      <div class="file-input-wrapper">
        <input
          id="file-input"
          type="file"
          accept=".csv,.json"
          @change="handleFileSelect"
          class="file-input"
        />
        <label for="file-input" class="file-label">
          <span class="file-icon">📎</span>
          <span class="file-text">Selecciona un archivo CSV o JSON</span>
        </label>
      </div>

      <div v-if="file" class="file-selected">
        <div class="file-info">
          <span class="file-name-icon">
            {{ getFileExtension() === 'CSV' ? '📊' : '📋' }}
          </span>
          <div class="file-details">
            <span class="file-name">{{ file.name }}</span>
            <span class="file-size">{{ (file.size / 1024).toFixed(2) }} KB</span>
          </div>
        </div>

        <button
          @click="uploadFile"
          :disabled="loading"
          class="upload-button"
          :class="{ 'loading': loading }"
        >
          {{ loading ? 'Importando...' : 'Importar' }}
        </button>
      </div>

      <div v-if="message" :class="['message', messageType]">
        <span class="message-icon">
          {{ messageType === 'success' ? '✓' : '✕' }}
        </span>
        {{ message }}
      </div>
    </div>

    <div class="import-info">
      <div class="info-item">
        <span class="info-icon">📊</span>
        <div class="info-content">
          <h4>Formato CSV</h4>
          <p>Importa datos en formato CSV. Asegúrate de que el archivo tenga las columnas correctas.</p>
        </div>
      </div>

      <div class="info-item">
        <span class="info-icon">📋</span>
        <div class="info-content">
          <h4>Formato JSON</h4>
          <p>Importa datos en formato JSON con la estructura esperada por el servidor.</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.import-section {
  background: white;
  border-radius: 10px;
  padding: 25px;
  margin-bottom: 30px;
}

.import-section h3 {
  margin-top: 0;
  margin-bottom: 20px;
  color: #333;
  font-size: 1.3em;
  border-bottom: 2px solid #667eea;
  padding-bottom: 10px;
}

.import-container {
  background: #f9f9f9;
  border: 2px dashed #667eea;
  border-radius: 8px;
  padding: 30px;
  margin-bottom: 20px;
  transition: all 0.3s ease;
}

.file-input-wrapper {
  position: relative;
  margin-bottom: 20px;
}

.file-input {
  display: none;
}

.file-label {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  padding: 30px;
  background: white;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.file-label:hover {
  border-color: #667eea;
  background: #f5f5ff;
}

.file-input:focus + .file-label {
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.file-icon {
  font-size: 2em;
}

.file-text {
  color: #666;
  font-weight: 500;
}

.file-selected {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  padding: 20px;
  background: white;
  border-radius: 8px;
  border: 2px solid #667eea;
}

.file-info {
  display: flex;
  align-items: center;
  gap: 15px;
  flex: 1;
}

.file-name-icon {
  font-size: 2em;
  flex-shrink: 0;
}

.file-details {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.file-name {
  font-weight: 600;
  color: #333;
  word-break: break-all;
}

.file-size {
  font-size: 0.85em;
  color: #999;
}

.upload-button {
  padding: 12px 30px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 6px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  flex-shrink: 0;
}

.upload-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
}

.upload-button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.upload-button.loading {
  position: relative;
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

.import-info {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.info-item {
  display: flex;
  gap: 15px;
  padding: 20px;
  background: #f5f5ff;
  border-radius: 8px;
  border-left: 4px solid #667eea;
}

.info-icon {
  font-size: 2em;
  flex-shrink: 0;
}

.info-content h4 {
  margin: 0 0 8px 0;
  color: #333;
  font-size: 1em;
}

.info-content p {
  margin: 0;
  color: #666;
  font-size: 0.9em;
  line-height: 1.4;
}

@media (max-width: 768px) {
  .import-container {
    padding: 20px;
  }

  .file-selected {
    flex-direction: column;
    align-items: flex-start;
  }

  .upload-button {
    width: 100%;
  }

  .file-label {
    flex-direction: column;
  }
}
</style>
