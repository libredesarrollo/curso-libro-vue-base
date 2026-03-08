<template>
  <table >
    <thead>
      <tr>
        <th>Id</th>
        <th>Title</th>
        <th>Actions</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(d, index) in data" :key="d.id">
        <td>{{ d.id }}</td>
        <td>{{ d.title }}</td>
        <td>
          <button @click="remove(index)">Delete</button>
        </td>
      </tr>
    </tbody>
  </table>
</template>
<script setup>
import { ref } from 'vue';

const data = ref([
  {
    id: 1,
    title: 'Test 1'
  },
  {
    id: 2,
    title: 'Test 2'
  }
]);

const remove = (index) => {
  // data.value.push(data.value[index])
  data.value.splice(index, 1);
};
</script>