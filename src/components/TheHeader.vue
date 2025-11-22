<script setup lang="ts">
import { RouterLink } from 'vue-router'
</script>

<template>
  <header class="fixed top-0 left-0 w-full z-50 p-6 text-black">
    <nav class="flex justify-between items-center max-w-7xl mx-auto">
      <RouterLink to="/" class="text-2xl font-bold tracking-tighter hover:rotate-3 transition-transform duration-300">
        
      </RouterLink>
      
      <div class="flex gap-8 font-body text-sm font-semibold">
        <a href="#team" class="hover:-translate-y-1 transition-transform duration-200">TEAM</a>
        <a href="#work" class="hover:translate-y-1 transition-transform duration-200">WORK</a>
        <a href="#contact" class="hover:rotate-6 transition-transform duration-200">SAY HI</a>
      </div>
    </nav>
  </header>
</template>
