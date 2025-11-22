<script setup lang="ts">
import { RouterView } from 'vue-router'
import { ref } from 'vue'
import TheHeader from './components/TheHeader.vue'
import TheIntro from './components/TheIntro.vue'

const showIntro = ref(true)

const handleStart = () => {
  showIntro.value = false
}
</script>

<template>
  <Transition name="fade">
    <TheIntro v-if="showIntro" @start="handleStart" />
  </Transition>

  <div v-show="!showIntro">
    <TheHeader />
    <RouterView />
  </div>
</template>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>

<style>
/* Global styles are imported in main.css */
</style>
