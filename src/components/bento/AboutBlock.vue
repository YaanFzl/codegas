<script setup lang="ts">
import DoodleElement from '../DoodleElement.vue'
</script>

<template>
  <div class="bg-warm-cream border-2 border-black p-8 flex flex-col justify-center min-h-[300px] rounded-3xl relative overflow-hidden hover:bg-white transition-colors duration-300">
    <div class="absolute top-4 right-4 w-8 h-8 animate-bounce">
      <DoodleElement type="circle" color="#000" />
    </div>

    <h3 class="text-4xl font-bold leading-tight mb-4">
      What is<br>
      <span class="text-bright-orange">Code Gas</span> at the<br>
      first place?
    </h3>
    
    <p class="font-mono text-sm text-gray-600 mt-4">
      It's truly just a study group with some ambitions.
    </p>
  </div>
</template>
