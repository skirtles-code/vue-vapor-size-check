<script setup vapor>
import { ref } from 'vue'
import ChildComponent from './ChildComponent.vue'

const value = ref(10)
</script>

<template>
  <TransitionGroup>
    <div v-for="n in value" :key="n">
      Hello world {{ n }}
    </div>
  </TransitionGroup>
  <ChildComponent v-model="value" v-if="value">{{ value }}</ChildComponent>
</template>

<style scoped>
div {
  line-height: v-bind(value);
}
</style>