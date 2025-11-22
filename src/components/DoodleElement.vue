<script setup lang="ts">
defineProps<{
  type: 'underline' | 'circle' | 'arrow' | 'star' | 'scribble'
  color?: string
}>()
</script>

<template>
  <svg
    v-if="type === 'underline'"
    viewBox="0 0 200 20"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    class="w-full h-full"
  >
    <path
      d="M2 15C40 5 150 5 198 12"
      :stroke="color || 'currentColor'"
      stroke-width="3"
      stroke-linecap="round"
      class="path-anim"
    />
  </svg>

  <svg
    v-else-if="type === 'circle'"
    viewBox="0 0 100 100"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    class="w-full h-full"
  >
    <path
      d="M50 5C25 5 5 25 5 50C5 75 25 95 50 95C75 95 95 75 95 50C95 25 75 5 50 5"
      :stroke="color || 'currentColor'"
      stroke-width="3"
      stroke-linecap="round"
      stroke-linejoin="round"
      class="path-anim"
    />
  </svg>

  <svg
    v-else-if="type === 'arrow'"
    viewBox="0 0 100 50"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    class="w-full h-full"
  >
    <path
      d="M5 25H90M90 25L70 5M90 25L70 45"
      :stroke="color || 'currentColor'"
      stroke-width="3"
      stroke-linecap="round"
      stroke-linejoin="round"
      class="path-anim"
    />
  </svg>

  <svg
    v-else-if="type === 'star'"
    viewBox="0 0 50 50"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    class="w-full h-full"
  >
    <path
      d="M25 2L31 18H48L34 28L39 44L25 34L11 44L16 28L2 18H19L25 2Z"
      :stroke="color || 'currentColor'"
      stroke-width="3"
      stroke-linecap="round"
      stroke-linejoin="round"
      class="path-anim"
    />
  </svg>

  <svg
    v-else-if="type === 'scribble'"
    viewBox="0 0 100 50"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    class="w-full h-full"
  >
    <path
      d="M5 25C20 10 30 40 45 25C60 10 70 40 85 25"
      :stroke="color || 'currentColor'"
      stroke-width="3"
      stroke-linecap="round"
      class="path-anim"
    />
  </svg>
</template>

<style scoped>
.path-anim {
  stroke-dasharray: 1000;
  stroke-dashoffset: 1000;
  animation: dash 2s ease-out forwards;
}

@keyframes dash {
  to {
    stroke-dashoffset: 0;
  }
}
</style>
