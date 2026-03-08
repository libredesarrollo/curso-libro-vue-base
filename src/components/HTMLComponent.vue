<template>
  <div>
    <h3>Imprimir HTML (v-html)</h3>
    <!-- La directiva v-html interpreta el string como HTML real -->
     {{ htmlContent }}
    <div v-html="htmlContent"></div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      htmlContent: '<p style="color: blue; font-weight: bold;">Este es un texto renderizado dinámicamente con etiquetas HTML.</p>'
    }
  }
}
</script>