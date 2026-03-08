<template>
  <form @submit.prevent="send">
    <input type="text" v-model="name">

    <!-- <button @click="send">Send</button> -->
    <button>Send</button>
  </form>

</template>

<script>
export default {
  data: function () {
    return {
      name: ''
    }
  },
  methods: {
    send() {
      console.log(this.name);
    }
  }
}
</script>