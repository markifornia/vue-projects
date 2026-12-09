
<script setup>
defineProps({
  activePage: {
    type: String,
    default: 'Dashboard'
  }
})

const emit = defineEmits(['navigate'])
</script>

<template>
  <aside class="app-sidebar">
    <h2>Workspace</h2>

    <nav aria-label="Workspace navigation">

      <button
        :class="{ active: activePage === 'Dashboard' }"
        @click="emit('navigate', 'Dashboard')"
      >
        Dashboard
      </button>

      <button
        :class="{ active: activePage === 'Content' }"
        @click="emit('navigate', 'Content')"
      >
        Content
      </button>

      <button
        :class="{ active: activePage === 'Categories' }"
        @click="emit('navigate', 'Categories')"
      >
        Categories
      </button>

      <button
        :class="{ active: activePage === 'Media' }"
        @click="emit('navigate', 'Media')"
      >
        Media
      </button>

      <button
        :class="{ active: activePage === 'Settings' }"
        @click="emit('navigate', 'Settings')"
      >
        Settings
      </button>

      <button
        :class="{ active: activePage === 'Users' }"
        @click="emit('navigate', 'Users')"
      >
        Users
      </button>

    </nav>
  </aside>
</template>

<style scoped>
.app-sidebar {
  width: 240px;
  flex-shrink: 0;
  background-color: #1e293b;
  color: #ffffff;
  padding: 24px;
}

h2 {
  margin: 0 0 20px;
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #94a3b8;
}

nav {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

button {
  width: 100%;
  padding: 12px 16px;
  border: none;
  border-radius: 6px;
  background-color: transparent;
  color: #cbd5e1;
  font: inherit;
  font-size: 14px;
  text-align: left;
  cursor: pointer;
  transition: background-color 0.2s,
              color 0.2s;
}

button:hover {
  background-color: #334155;
  color: #ffffff;
}

button.active {
  background-color: #334155;
  color: #42b883;
  font-weight: 600;
}

@media (max-width: 768px) {
  .app-sidebar {
    width: 100%;
  }
}
</style>
