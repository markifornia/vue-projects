
<script setup>
import DashboardLayout from './layouts/DashboardLayout.vue'
import ArticleCounter from './components/ArticleCounter.vue'
import StatCard from './components/StatCard.vue'

const stats = [
  {
    id: 1,
    title: 'Total Articles',
    value: 24,
    variant: 'default'
  },
  {
    id: 2,
    title: 'Published',
    value: 16,
    variant: 'success'
  },
  {
    id: 3,
    title: 'Drafts',
    value: 5,
    variant: 'warning'
  },
  {
    id: 4,
    title: 'In Review',
    value: 3,
    variant: 'info'
  }
]
</script>

<template>
  <DashboardLayout>

    <h1>Dashboard</h1>

    <p>Overview of your content workspace.</p>

    <section class="stats-grid" aria-label="Content statistics">

      <StatCard
        v-for="stat in stats"
        :key="stat.id"
        :title="stat.title"
        :value="stat.value"
        :variant="stat.variant"
      />

    </section>

    <ArticleCounter />

  </DashboardLayout>
</template>

<style scoped>
.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 16px;
  margin-top: 24px;
}

@media (max-width: 1200px) {
  .stats-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 480px) {
  .stats-grid {
    grid-template-columns: 1fr;
  }
}
</style>
