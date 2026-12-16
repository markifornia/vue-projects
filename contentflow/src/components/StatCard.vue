
<script setup>
defineProps({
  title: {
    type: String,
    required: true
  },
  value: {
    type: Number,
    default: 0
  },
  variant: {
    type: String,
    default: 'default',
    validator: (value) => {
      return [
        'default',
        'success',
        'warning',
        'info'
      ].includes(value)
    }
  }
})
</script>

<template>
  <div class="stat-card" :class="variant">
    <h2>{{ title }}</h2>
    <p class="stat-value">{{ value }}</p>
  </div>
</template>

<style scoped>
.stat-card {
  background-color: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 24px;
  transition: box-shadow 0.2s;
}

.stat-card:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

h2 {
  margin: 0;
  font-size: 14px;
  font-weight: 500;
  color: #6b7280;
}

.stat-value {
  margin: 12px 0 0;
  font-size: 32px;
  font-weight: 700;
  color: #111827;
}

.success .stat-value {
  color: #059669;
}

.warning .stat-value {
  color: #d97706;
}

.info .stat-value {
  color: #2563eb;
}
</style>
