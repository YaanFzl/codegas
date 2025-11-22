<script setup lang="ts">
import DoodleElement from './DoodleElement.vue'
</script>

<template>
  <section class="min-h-screen flex flex-col justify-center items-center relative overflow-hidden pt-20">
    <!-- Background Doodles -->
    <div class="absolute top-20 left-10 w-32 h-32 opacity-20 rotate-12">
      <DoodleElement type="circle" color="#000" />
    </div>
    <div class="absolute bottom-20 right-10 w-48 h-24 opacity-20 -rotate-6">
      <DoodleElement type="scribble" color="#ff3b30" />
    </div>

    <!-- Main Content -->
    <div class="max-w-7xl mx-auto px-6 text-center relative z-10">
      <div class="relative inline-block">
        <h1 class="text-massive font-bold leading-none tracking-tighter mb-4">
          STEEP THE GAS <br />
          <span class="text-bright-orange relative inline-block transform -rotate-2">
            RUN THE CODE
            <div class="absolute -bottom-4 left-0 w-full h-6">
              <DoodleElement type="underline" color="#000" />
            </div>
          </span>
        </h1>
      </div>
      
      <p class="font-body text-dark-gray text-lg max-w-md mx-auto mt-8 mb-12 leading-relaxed">
        We’re a humble team that just loves to build. No fluff, just code.
      </p>

      <div class="flex justify-center gap-6">
        <a href="#team" class="doodle-box px-8 py-4 font-bold text-lg bg-bright-orange text-white border-black hover:bg-red-600 transform -rotate-1 inline-block">
          MEET THE TEAM
        </a>
      </div>
    </div>

    <!-- Floating Mockups (CSS only for now, placeholders) -->
    <div class="absolute top-1/3 right-[5%] w-64 h-96 bg-black rounded-[3rem] border-4 border-black shadow-2xl transform rotate-12 hidden lg:block animate-float">
      <div class="w-full h-full bg-gray-800 rounded-[2.5rem] overflow-hidden relative">
        <div class="absolute top-0 left-1/2 transform -translate-x-1/2 w-1/3 h-6 bg-black rounded-b-2xl"></div>
        <!-- Placeholder for app screen -->
        <div class="p-6 text-white font-mono text-xs">
          > initiating launch sequence...
          <br>> coffee levels: critical
          <br>> deploying to prod on friday
        </div>
      </div>
    </div>

    <div class="absolute bottom-20 left-[5%] w-96 h-64 bg-gray-200 rounded-xl border-4 border-black shadow-xl transform -rotate-6 hidden lg:block animate-float-delayed">
      <div class="w-full h-full bg-white rounded-lg p-4 flex flex-col">
        <div class="flex gap-2 mb-4">
          <div class="w-3 h-3 rounded-full bg-red-500"></div>
          <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
          <div class="w-3 h-3 rounded-full bg-green-500"></div>
        </div>
        <div class="font-mono text-xs text-gray-400">
          // hackathon_winner.js
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.animate-float {
  animation: float 6s ease-in-out infinite;
}

.animate-float-delayed {
  animation: float 6s ease-in-out infinite 3s;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(var(--tw-rotate)); }
  50% { transform: translateY(-20px) rotate(var(--tw-rotate)); }
}
</style>
