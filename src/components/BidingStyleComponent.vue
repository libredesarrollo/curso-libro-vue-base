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

<script>
export default {
  data() {
    return {
      activeColor: 'red',
      fontSize: 20,
      styleObject: {
        color: 'blue',
        fontSize: '18px',
        border: '1px solid black',
        padding: '10px',
        marginTop: '10px'
      },
      baseStyles: {
        backgroundColor: '#eee',
        padding: '10px',
        marginTop: '10px'
      },
      overridingStyles: {
        fontWeight: 'bold',
        color: 'darkgreen',
        marginTop: '1000px'
      }
    }
  },
  methods: {
    toggleStyles() {
      this.activeColor = this.activeColor === 'red' ? 'purple' : 'red';
      this.fontSize = this.fontSize === 20 ? 24 : 20;
      this.styleObject.color = this.styleObject.color === 'blue' ? 'orange' : 'blue';
    }
  }
}
</script>