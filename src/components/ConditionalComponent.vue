<template>
    <h4 v-if="true">Is True</h4>
    <h4 v-else-if="false">Is False</h4>
    <h4 v-else>Is True</h4>

    <h4 v-if="counter > 10">Counter is greater than {{ counter }}</h4>
    <h4 v-show="counter > 10">Counter is greater than {{ counter }}</h4>
    <button @click="counter++">++</button>
    <button @click="counter--">--</button>
</template>
<script>
export default {
    data: function(){
        return {
            counter: 11
        }
    },
}
</script>