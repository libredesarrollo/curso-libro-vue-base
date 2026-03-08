<template>
  <div>
    <h2>Binding de Estilos</h2>

    <!-- 1. Objeto en línea -->
    <div :style="{ color: activeColor, fontSize: fontSize + 'px' }">
      Estilo con objeto en línea (Color y Tamaño)
    </div>

    <!-- 2. Objeto en data -->
    <div :style="styleObject">
      Estilo vinculado a un objeto en data
    </div>

    <!-- 3. Array de estilos -->
    <div :style="[baseStyles, overridingStyles]">
      Estilo vinculado a un array de objetos
    </div>

    <button @click="toggleStyles">Cambiar Estilos</button>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';

const activeColor = ref('red');
const fontSize = ref(20);
const styleObject = reactive({
  color: 'blue',
  fontSize: '18px',
  border: '1px solid black',
  padding: '10px',
  marginTop: '10px'
});
const baseStyles = reactive({
  backgroundColor: '#eee',
  padding: '10px',
  marginTop: '10px'
});
const overridingStyles = reactive({
  fontWeight: 'bold',
  color: 'darkgreen',
  marginTop: '1000px'
});

const toggleStyles = () => {
  activeColor.value = activeColor.value === 'red' ? 'purple' : 'red';
  fontSize.value = fontSize.value === 20 ? 24 : 20;
  styleObject.color = styleObject.color === 'blue' ? 'orange' : 'blue';
};
</script>