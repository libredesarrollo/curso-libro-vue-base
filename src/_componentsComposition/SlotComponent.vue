<template>
  <div>
    <h2>Ejemplo de Slots (Padre)</h2>
    
    <SlotChild>
      <!-- Usando slot con nombre 'header' -->
      <template v-slot:header>
        <h4>Título personalizado desde el Padre</h4>
      </template>

      <!-- Contenido para el slot por defecto -->
      <p>Este párrafo se inyecta en el slot principal del hijo.</p>
      <button>Acción inyectada</button>
    </SlotChild>
  </div>
</template>

<script setup>
import SlotChild from './SlotChild.vue';
</script>