<script setup vapor>
const model = defineModel()
</script>

<template>
  <div>
    Child {{ model }} <slot />
  </div>
</template>
