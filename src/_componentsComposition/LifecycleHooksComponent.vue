<template>


</template>

<script>
  export default {
    beforeCreate(){
        console.log('beforeCreate');
    },
    created(){
        console.log('created');
    },
    mounted(){
        console.log('mounted');
    },
    beforeDestroy(){
        console.log('beforeDestroy');
    },
    destroyed(){
        console.log('destroyed');
    },
    data: function(){
      return {
      
      }
    },
    methods: {
      
    },
    
  }
</script>