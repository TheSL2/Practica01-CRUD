<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  productoEditando: Object
})
const emit = defineEmits(['guardado', 'cancelar'])

const unProducto = ref({ id: null, nombre: '', descripcion: '', precio: 0, stock: 0 })

const limpiar = () => {
  unProducto.value = { id: null, nombre: '', descripcion: '', precio: 0, stock: 0 }
  emit('cancelar')
}

const enviarFormulario = () => {
  emit('guardado', unProducto.value)
}

watch(() => props.productoEditando, (nuevoVal) => {
  if (nuevoVal) {
    unProducto.value = { ...nuevoVal }
  } else {
    limpiar()
  }
}, { immediate: true })
</script>

<template>
  <div class="formulario-card">
    <h2>{{ unProducto.id ? 'Editar Producto' : 'Nuevo Producto' }}</h2>
    <form @submit.prevent="enviarFormulario">
      <div>
        <label>Nombre:</label>
        <input type="text" v-model="unProducto.nombre" required />
      </div>
      <div>
        <label>Descripción:</label>
        <textarea v-model="unProducto.descripcion"></textarea>
      </div>
      <div>
        <label>Precio:</label>
        <input type="number" step="0.01" v-model="unProducto.precio" required />
      </div>
      <div>
        <label>Stock:</label>
        <input type="number" v-model="unProducto.stock" required />
      </div>
      <div class="acciones">
        <button type="submit" class="btn-guardar">
          {{ unProducto.id ? 'Actualizar' : 'Guardar' }}
        </button>
        <button type="button" @click="limpiar" v-if="unProducto.id">Cancelar</button>
      </div>
    </form>
  </div>
</template>