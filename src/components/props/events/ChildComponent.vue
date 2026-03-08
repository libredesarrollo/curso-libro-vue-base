<template>
  <div>
    <p>{{ item.id }}</p>
    <p>{{ item.title }}</p>
    <button @click="$emit('event-remove', item.id)">Delete</button>
    <!-- <button @click="remove">Delete</button> -->
    <hr>
  </div>
</template>

<script>
export default {
  data: function () {
    return {

    }
  },
  methods: {
    // remove(){
    //   this.item.title = 'Eliminado'
    //   // this.$emit('remove', this.item.id)
    // }
    callFromFather(index){
      console.log('Llamada desde el Padre '+index)
    }
  },
  props: {
    item: {
      type: Object,
      required: true,
    }
  }
}
</script>