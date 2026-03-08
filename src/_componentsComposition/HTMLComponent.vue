<template>
  <div>
    <h3>Imprimir HTML (v-html)</h3>
    <!-- La directiva v-html interpreta el string como HTML real -->
     {{ htmlContent }}
    <div v-html="htmlContent"></div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const htmlContent = ref('<p style="color: blue; font-weight: bold;">Este es un texto renderizado dinámicamente con etiquetas HTML.</p>');
</script>