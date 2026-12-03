
<script setup>
import { ref } from 'vue'

const articleCount = ref(0)

function addArticle() {
  articleCount.value++
}

function removeArticle() {
  if (articleCount.value > 0) {
    articleCount.value--
  }
}

function resetArticles() {
    articleCount.value = 0;
}

</script>

<template>
  <section class="article-counter">
    <h2>Total Articles</h2>

    <p class="count">{{ articleCount }}</p>

    <div class="actions">
      <button @click="addArticle">
        Add Article
      </button>

      <button @click="removeArticle">
        Remove Article
      </button>

      <button @click="resetArticles">
        Reset Articles
      </button>

    </div>
  </section>
</template>

<style scoped>
.article-counter {
  background-color: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 24px;
  margin: 24px 0 0;
}

h2 {
  margin: 0;
  font-size: 18px;
  color: #6b7280;
}

.count {
  font-size: 36px;
  font-weight: bold;
  margin: 16px 0;
}

.actions {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

button {
  background-color: #111827;
  color: #ffffff;
  border: none;
  border-radius: 4px;
  padding: 10px 16px;
  cursor: pointer;
}

button:hover {
  background-color: #374151;
}
</style>
