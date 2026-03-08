<template>
  <h1>{{ counter }}</h1>
  <!-- <button @click="addOne()">Click</button> -->
  <button @click="addOne">Click</button>
  <button v-on:click="addOne">Click v-on</button>
</template>

<script>
  export default {
    data: function(){
      return {
        counter: 0
      }
    },
    methods: {
        addOne(){
            this.counter++
        }
    }
  }
</script>