<script setup>
defineProps({
  lista: Array
})
defineEmits(['editar', 'eliminar'])
</script>

<template>
  <div class="tabla-card">
    <h2>Lista de Productos</h2>
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Nombre</th>
          <th>Descripción</th>
          <th>Precio</th>
          <th>Stock</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="prod in lista" :key="prod.id">
          <td>{{ prod.id }}</td>
          <td>{{ prod.nombre }}</td>
          <td>{{ prod.descripcion }}</td>
          <td>${{ prod.precio }}</td>
          <td>{{ prod.stock }}</td>
          <td>
            <button @click="$emit('editar', prod)" class="btn-editar">Editar</button>
            <button @click="$emit('eliminar', prod.id)" class="btn-eliminar">Eliminar</button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>