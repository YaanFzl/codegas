<script setup lang="ts">
defineProps<{
  title: string
  category: string
  color: string
  rotate?: string
}>()
</script>

<template>
  <div 
    class="relative group cursor-pointer"
    :class="rotate || 'rotate-0'"
  >
    <!-- Card Container -->
    <div class="bg-white border-2 border-black p-8 h-[500px] flex flex-col justify-between transition-transform duration-300 hover:-translate-y-2 hover:shadow-[8px_8px_0px_0px_rgba(0,0,0,1)] shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]">
      
      <!-- Header -->
      <div class="flex justify-between items-start">
        <div>
          <span class="inline-block px-3 py-1 border border-black rounded-full text-xs font-bold mb-2" :style="{ backgroundColor: color }">
            {{ category }}
          </span>
          <h3 class="text-4xl font-bold leading-none">{{ title }}</h3>
        </div>
        <div class="w-8 h-8 rounded-full border border-black flex items-center justify-center group-hover:bg-black group-hover:text-white transition-colors">
          <svg width="12" height="12" viewBox="0 0 12 12" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M1 11L11 1M11 1H3M11 1V9" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
      </div>

      <!-- Mockup Placeholder -->
      <div class="flex-1 mt-8 relative overflow-hidden bg-gray-50 border border-gray-200 rounded-lg group-hover:scale-[1.02] transition-transform duration-500">
        <div class="absolute inset-0 flex items-center justify-center text-gray-300 font-bold text-6xl opacity-20 rotate-45">
          UI
        </div>
      </div>

    </div>
  </div>
</template>
