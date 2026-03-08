<template>
  <div class="slot-child">
    <h3>Componente Hijo (Define los Slots)</h3>
    
    <div class="header-area">
      <!-- Slot con nombre -->
      <slot name="header">
        <p>Contenido por defecto del Header</p>
      </slot>
    </div>

    <div class="content-area">
      <!-- Slot por defecto -->
      <slot>
        <p>Contenido por defecto del Body</p>
      </slot>
    </div>
  </div>
</template>

<style scoped>
.slot-child {
  border: 2px dashed #ccc;
  padding: 15px;
  margin: 10px 0;
}
.header-area {
  background-color: #f4f4f4;
  padding: 5px;
  margin-bottom: 10px;
}
</style>