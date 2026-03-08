<template>
  <div class="watch-container">
    <h2>Ejemplo de Watch</h2>
    <p>Cuenta actual: {{ count }}</p>
    <button @click="count++">Incrementar</button>
    <p><strong>Log:</strong> {{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      count: 0,
      message: 'Esperando cambios...'
    }
  },
  watch: {
    count(newValue, oldValue) {
      this.message = `El valor cambió de ${oldValue} a ${newValue}`;
    }
  }
}
</script>