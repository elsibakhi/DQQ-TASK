<template>
  <div class="app-layout">
    <!-- <Header /> -->
    <div class="main-container">
      <Sidebar />
      <main class="main-content">
        <slot />
      </main>
    </div>
  </div>
</template>

<script setup>
// import Header from '../components/Header.vue'
import Sidebar from '../components/Sidebar.vue'
</script>

<style scoped>
.app-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.main-container {
  display: flex;
  flex: 1;
}

.main-content {
  flex: 1;
  background-color: #f8f9fa;
  overflow-x: auto;
  padding: 0;
}
</style>