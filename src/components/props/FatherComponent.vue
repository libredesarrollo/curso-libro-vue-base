<template>
  <ChildComponent message="Andres"/>
  <hr>
  <ChildComponent :message="name"/>
  <ChildComponent/>
</template>

<script>
// import ChildComponent from './ChildComponent.vue';
import ChildComponent from '@/components/props/ChildComponent.vue';

  export default {
    components:{
      ChildComponent
    },
    data: function(){
      return {
        name:'Andres'
      }
    },
    methods: {
      
    }
  }
</script>