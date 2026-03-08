<template>
  <!-- <CounterComponent /> -->
  <!-- <counter-component />
  <CounterComponent>
  </CounterComponent> -->

  <!-- <TextFieldComponent/> -->

  <!-- <FormComponent/> -->
  <!-- <ComputedComponent/> -->
 <!-- <FatherComponentEvents/> -->
  <!-- <LifecycleHooksComponent/> -->

  <!-- <ArrayComponent/>
  <ConditionalComponent/> -->

  <!-- <WatchComponent /> -->
  <!-- <SlotComponent /> -->
  <!-- <BidingStyleComponent />  -->
  <HTMLComponent />

</template>

<script>
import ComputedComponent from '@/components/ComputedComponent.vue';
import CounterComponent from '@/components/CounterComponent.vue';
import FormComponent from '@/components/FormComponent.vue';
import FatherComponent from '@/components/props/FatherComponent.vue';
import FatherComponentEvents from '@/components/props/events/FatherComponent.vue';
import TextFieldComponent from '@/components/TextFieldComponent.vue';
import LifecycleHooksComponent from '@/components/LifecycleHooksComponent.vue';
import ArrayComponent from './components/ArrayComponent.vue';
import ConditionalComponent from './components/ConditionalComponent.vue';
import WatchComponent from '@/components/WatchComponent.vue';
import SlotComponent from '@/components/slot/SlotComponent.vue';
import BidingStyleComponent from '@/components/BidingStyleComponent.vue';
import HTMLComponent from '@/components/HTMLComponent.vue';


  export default {
    components:{
      CounterComponent,
      TextFieldComponent,
      FormComponent,
      ComputedComponent,
      FatherComponent,
      FatherComponentEvents,
      LifecycleHooksComponent,
      ArrayComponent,
      ConditionalComponent,
      WatchComponent,
      SlotComponent,
      BidingStyleComponent,
      HTMLComponent
    }
   
  }
</script>

<style scoped>

</style>
