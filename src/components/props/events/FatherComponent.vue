<template>
  <ChildComponent v-for="d in data" :key="d.id" ref="childComponent" @event-remove="remove" :item="d" />
  <br>
  <ChildComponent v-for="d in [{id:10, title: new Date().getTime()} ]" :key="dateKey" :item="d" />
  <button @click="dateKey=new Date().getTime()">Reload By Key</button>
</template>

<script>
// import ChildComponent from './ChildComponent.vue';
import ChildComponent from '@/components/props/events/ChildComponent.vue';

export default {
  components: {
    ChildComponent
  },

  data() {
    return {
      dateKey: new Date().getTime(),
      data: [
        {
          id: 1,
          title: 'Test 1'
        },
        {
          id: 2,
          title: 'Test 2'
        }
      ],
    };
  },
  methods: {
    remove(id) {
      const index = this.data.findIndex(item => item.id === id);
      this.$refs.childComponent[index].callFromFather(index);
      this.data = this.data.filter(item => item.id !== id);
    }
  },
};

</script>
