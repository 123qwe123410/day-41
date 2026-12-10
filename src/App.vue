<template>
  <div>
    <h2>我的路由导航</h2>
    <nav>
      <router-link to="/">首页</router-link> | 
      <router-link to="/about">关于</router-link> |
      <router-link to="/article/1">文章 1</router-link> |
      <router-link to="/article/2">文章 2</router-link>
    </nav>
    <hr />
    <router-view></router-view>
  </div>
</template>

<script setup>
</script>