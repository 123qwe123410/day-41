<template>
  <div>
    <button @click="$router.back()">⬅ 返回列表</button>
    
    <div v-if="loading">加载中...</div>
    <div v-else-if="post">
      <h2>{{ post.title }}</h2>
      <p>{{ post.body }}</p >
    </div>
    <div v-else>未找到文章</div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const post = ref(null)
const loading = ref(true)

onMounted(async () => {
  try {
    const res = await fetch(`https://jsonplaceholder.typicode.com/posts/${route.params.id}`)
    post.value = await res.json()
  } catch (err) {
    console.error('获取详情失败', err)
  } finally {
    loading.value = false
  }
})
</script>