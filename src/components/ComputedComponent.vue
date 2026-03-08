<template>

  {{ reversedMessage }}
  {{ reversedMessage }}
  {{ reversedMessage }}
  {{ reversedMessageMethod () }}
</template>

<script>
export default {
  data: function () {
    return {
      message: "Hola Mundo 1"
    }
  },
  methods: {
    reversedMessageMethod: function () {
      // console.log('reversedMessageMethod')
      setTimeout(()=>{
        this.message = 'Hola Mundo 2'
      }, 3000)
      return this.message.split('').reverse().join('')
    }
  },
  computed: {
    reversedMessage: function () {
      console.log('reversedMessage')
      return this.message.split('').reverse().join('')
    }
  }
}
</script>