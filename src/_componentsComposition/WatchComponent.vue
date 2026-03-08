<template>
  <div class="watch-container">
    <h2>Ejemplo de Watch</h2>
    <p>Cuenta actual: {{ count }}</p>
    <button @click="count++">Incrementar</button>
    <p><strong>Log:</strong> {{ message }}</p>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue';

const count = ref(0);
const message = ref('Esperando cambios...');

watch(count, (newValue, oldValue) => {
  message.value = `El valor cambió de ${oldValue} a ${newValue}`;
});
</script>