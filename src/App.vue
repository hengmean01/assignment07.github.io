<script setup>
import Sidebar from './components/Sidebar.vue'
import Searchbar from './components/Searchbar.vue'
import Icon from './components/Icon.vue' 
import Content from './components/Content.vue'
import './assets/style/cinestream.css'
</script>
<template>
  <div class="app-container">
    <Sidebar />
    
    <div class="main">
      <div class="topbar">
        <Searchbar />
        <Icon />
      </div>

      <Content />
    </div>
  </div>
   
</template>

<style scoped></style>
