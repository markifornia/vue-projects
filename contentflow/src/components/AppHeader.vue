
<script setup>
const appName = 'ContentFlow'
const appDescription = 'Content Management Dashboard'
const appTooltip = 'ContentFlow Dashboard'
</script>

<template>
  <header class="app-header">
    <h1 :title="appTooltip">{{ appName }}</h1>
    <p>{{ appDescription }}</p>
  </header>
</template>

<style scoped>
.app-header {
  background-color: #111827;
  color: #ffffff;
  padding: 24px;
}

h1 {
  margin: 0;
  font-size: 24px;
}

p {
  margin: 4px 0 0;
  color: #9ca3af;
  font-size: 14px;
}
</style>
