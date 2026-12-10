<template>
    <div>
        <h1>文章详情页</h1>
        <p>当前文章 id：{{ route.params.id }}</p>
    </div>
</template>

<script setup>
import { useRoute } from "vue-router";
const route = useRoute();
</script>