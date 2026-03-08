<template>
  <input type="text" v-model="name">
  <h3>{{ name }}</h3>
  <button @click="print">console log</button>
</template>

<script>
  export default {
    data: function(){
      return {
       name:''
      }
    },
    methods: {
        print(){
          this.name = 'patata'
          console.log(this.name);
        }
    }
  }
</script>