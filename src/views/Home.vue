<template>
  <div>
    <h2>迷你新闻网</h2>
    <div v-if="loading">加载中...</div>
    <ul v-else>
      <li v-for="post in posts" :key="post.id" style="margin-bottom: 10px;">
        <router-link :to="`/post/${post.id}`">{{ post.title }}</router-link>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const posts = ref([])
const loading = ref(true)

onMounted(async () => {
  try {
    const res = await fetch('https://jsonplaceholder.typicode.com/posts')
    posts.value = await res.json()
  } catch (err) {
    console.error('获取列表失败', err)
  } finally {
    loading.value = false
  }
})
</script>