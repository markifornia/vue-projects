<script setup>
import { ref } from 'vue'
import AppHeader from '../components/AppHeader.vue'
import AppSidebar from '../components/AppSidebar.vue'

const activePage = ref('Dashboard')

function handleNavigation(page) {
  activePage.value = page
}
</script>

<template>
  <div class="dashboard-layout">

    <AppHeader />

    <div class="dashboard-body">

      <AppSidebar
        :active-page="activePage"
        @navigate="handleNavigation"
      />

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
}
</style>
