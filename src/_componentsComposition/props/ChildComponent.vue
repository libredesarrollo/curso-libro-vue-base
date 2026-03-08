<template>
  <h1>Soy un hijo</h1>
  <p>{{message}}</p>
</template>

<script>
  export default {
    data: function(){
      return {
      
      }
    },
    methods: {
      
    },
    // props:['message']
    // props:{
    //   message: String
    // }
    props:{
      message: {
        type: String,
        required: false,
        default: 'Hola Mundo'
      }
      // message: {
      //   type: String,
      //   required: true
      // }
    }
  }
</script>