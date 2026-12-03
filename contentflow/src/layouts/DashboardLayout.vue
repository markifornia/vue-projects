<script setup>
import AppHeader from '../components/AppHeader.vue'
</script>

<template>
  <div class="dashboard-layout">
    <AppHeader />

    <div class="dashboard-body">

      <aside class="dashboard-sidebar">
        <h2>Workspace</h2>
        <p>Navigation coming soon.</p>
      </aside>

      <main class="dashboard-main">
        <slot />
      </main>

    </div>
  </div>
</template>


<style scoped>
.dashboard-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.dashboard-body {
  display: flex;
  flex: 1;
}

.dashboard-sidebar {
  width: 240px;
  flex-shrink: 0;
  background-color: #1e293b;
  color: #ffffff;
  padding: 24px;
}

.dashboard-sidebar h2 {
  margin: 0 0 16px;
  font-size: 18px;
}

.dashboard-sidebar p {
  color: #94a3b8;
  font-size: 14px;
}

.dashboard-main {
  flex: 1;
  min-width: 0;
  padding: 24px;
  background-color: #f3f4f6;
}

@media (max-width: 768px) {
  .dashboard-body {
    flex-direction: column;
  }

  .dashboard-sidebar {
    width: 100%;
  }
}
</style>
