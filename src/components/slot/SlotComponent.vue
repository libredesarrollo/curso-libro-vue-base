<template>
  <div>
    <h2>Ejemplo de Slots (Padre)</h2>

        
    <div class="header-area">
      <!-- Slot con nombre -->
   
        <p>Contenido por defecto del Header</p>

    </div>
<hr>
    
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

<script>
import SlotChild from './SlotChild.vue';

export default {
  components: {
    SlotChild
  }
}
</script>
