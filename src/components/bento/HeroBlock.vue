<script setup lang="ts">
import DoodleElement from '../DoodleElement.vue'
</script>

<template>
  <div class="bg-white border-2 border-black p-8 md:p-12 flex flex-col justify-between min-h-[400px] lg:col-span-2 lg:row-span-2 rounded-3xl relative overflow-hidden group hover:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] transition-all duration-300">
    
    <div class="relative z-10">
      <h2 class="font-mono text-sm font-bold tracking-widest mb-4 text-gray-500">EST. 2024</h2>
      
      <h1 class="text-6xl md:text-7xl font-bold leading-[0.9] tracking-tighter mb-6">
        STEEP<br>THE GAS,<br>
        <span class="text-bright-orange">RUN THE<br>CODE.</span>
      </h1>
    </div>

    <div class="relative z-10 flex justify-between items-end">
      <div class="flex flex-col gap-4">
        <p class="font-mono text-xs max-w-[200px] text-gray-500">
          // A humble team that just loves to build. No fluff, just code.
        </p>
        <a href="#team" class="inline-flex items-center gap-2 font-bold text-lg hover:text-bright-orange transition-colors group/link">
          SEE OUR WORKS
          <span class="group-hover/link:translate-x-1 transition-transform">-></span>
        </a>
      </div>
      
      <div class="w-12 h-12 border border-black rounded-full flex items-center justify-center group-hover:bg-black group-hover:text-white transition-colors">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path d="M2 14L14 2M14 2H4M14 2V12" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
    </div>

    <!-- Background decoration -->
    <div class="absolute -right-20 -bottom-20 w-64 h-64 opacity-5 rotate-12">
      <DoodleElement type="scribble" color="#000" />
    </div>
  </div>
</template>

<style scoped>
.animate-spin-slow {
  animation: spin 10s linear infinite;
}
@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
</style>
