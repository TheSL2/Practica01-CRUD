<script setup>
import { ref, onMounted } from 'vue'
import { getProductos, createProducto, updateProducto, deleteProducto } from './services/productoService'
import ProductoForm from './components/ProductoForm.vue'
import ProductosList from './components/ProductosList.vue'

const productos = ref([])
const productoAEditar = ref(null)
const mensaje = ref({ texto: '', tipo: '' })

onMounted(async () => {
  await cargarProductos()
})

const cargarProductos = async () => {
  try {
    const response = await getProductos()
    productos.value = response.data
  } catch (error) {
    notificar('Error al conectar con la API del servidor', 'error')
  }
}

const procesarGuardado = async (datosProducto) => {
  try {
    if (datosProducto.id) {
      await updateProducto(datosProducto.id, datosProducto)
      notificar('Producto actualizado con éxito', 'exito')
    } else {
      await createProducto(datosProducto)
      notificar('Producto guardado con éxito', 'exito')
    }
    productoAEditar.value = null
    await cargarProductos()
  } catch (error) {
    notificar('Error al procesar la solicitud', 'error')
  }
}

const procesarEliminar = async (id) => {
  // Botón eliminar con confirmación 
  if (confirm('¿De verdad deseas eliminar este producto?')) {
    try {
      await deleteProducto(id)
      notificar('Producto eliminado', 'exito')
      await cargarProductos()
    } catch (error) {
      notificar('No se pudo eliminar el producto', 'error')
    }
  }
}

const notificar = (texto, tipo) => {
  mensaje.value = { texto, tipo }
  setTimeout(() => { mensaje.value = { texto: '', tipo: '' } }, 3500)
}
</script>

<template>
  <main class="container">
    <h1>Gestión de Catálogo</h1>

    <div v-if="mensaje.texto" :class="['alerta', mensaje.tipo]">
      {{ mensaje.texto }}
    </div>

    <ProductoForm 
      :productoEditando="productoAEditar" 
      @guardado="procesarGuardado" 
      @cancelar="productoAEditar = null" 
    />

    <ProductosList 
      :lista="productos" 
      @editar="prod => productoAEditar = prod" 
      @eliminar="procesarEliminar" 
    />
  </main>
</template>

<style>
.container { max-width: 850px; margin: 0 auto; padding: 20px; font-family: Arial, sans-serif; }
.alerta { padding: 12px; margin-bottom: 15px; border-radius: 5px; font-weight: bold; }
.exito { background-color: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
.error { background-color: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }
.formulario-card, .tabla-card { background: #f8fafc; padding: 20px; margin-bottom: 25px; border-radius: 6px; border: 1px solid #e2e8f0; }
form div { margin-bottom: 12px; }
label { display: block; margin-bottom: 4px; font-weight: 600; color: #4a5568; }
input, textarea { width: 100%; padding: 8px; border: 1px solid #cbd5e1; border-radius: 4px; box-sizing: border-box; }
table { width: 100%; border-collapse: collapse; margin-top: 10px; }
th, td { border-bottom: 1px solid #e2e8f0; padding: 12px; text-align: left; }
th { background-color: #edf2f7; color: #4a5568; }
button { padding: 7px 14px; margin-right: 5px; cursor: pointer; border: none; border-radius: 4px; font-weight: 500; }
.btn-guardar { background-color: #10b981; color: white; }
.btn-editar { background-color: #3b82f6; color: white; }
.btn-eliminar { background-color: #ef4444; color: white; }
</style>