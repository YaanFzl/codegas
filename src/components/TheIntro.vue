<script setup lang="ts">
import { onMounted, ref } from 'vue'
import gsap from 'gsap'

const emit = defineEmits(['start'])
const showText = ref(false)
const root = ref<HTMLElement | null>(null)
const bracketL = ref<SVGPathElement | null>(null)
const bracket7 = ref<SVGPathElement | null>(null)
const letterG = ref<HTMLElement | null>(null)

onMounted(() => {
  setTimeout(() => {
    showText.value = true
  }, 2000)
})

// Hover Effects
const onEnter = () => {
  gsap.to(bracketL.value, { x: -6, y: 6, duration: 0.4, ease: 'power2.out' })
  gsap.to(bracket7.value, { x: 6, y: -6, duration: 0.4, ease: 'power2.out' })
  gsap.to(letterG.value, { 
    scale: 1.1, 
    rotation: 5, 
    duration: 0.5, 
    ease: 'elastic.out(1, 0.3)' 
  })
}

const onLeave = () => {
  gsap.to(bracketL.value, { x: 0, y: 0, duration: 0.4, ease: 'power2.out' })
  gsap.to(bracket7.value, { x: 0, y: 0, duration: 0.4, ease: 'power2.out' })
  gsap.to(letterG.value, { 
    scale: 1, 
    rotation: 0, 
    duration: 0.5, 
    ease: 'power2.out' 
  })
}

// Exit Animation - Simple Fade
const handleClick = () => {
  showText.value = false
  
  const tl = gsap.timeline({
    onComplete: () => emit('start')
  })

  // Simple fade out everything
  tl.to(root.value, { 
    opacity: 0, 
    duration: 0.8,
    ease: 'power2.inOut' 
  })
}
</script>

<template>
  <div 
    ref="root"
    class="fixed inset-0 z-[100] bg-warm-cream flex flex-col items-center justify-center cursor-pointer"
    @click="handleClick"
    @mouseenter="onEnter"
    @mouseleave="onLeave"
  >
    <div class="relative w-64 h-64 flex items-center justify-center">
      <svg viewBox="0 0 100 100" class="w-full h-full overflow-visible">
        <!-- L (Bottom Left) -->
        <path
          ref="bracketL"
          d="M 15 42 L 15 85 L 55 85"
          fill="transparent"
          stroke="#000"
          stroke-width="6"
          stroke-linecap="square"
          class="draw-anim delay-1"
        />

        <!-- 7 / Inverted L (Top Right) -->
        <path
          ref="bracket7"
          d="M 85 58 L 85 15 L 45 15"
          fill="transparent"
          stroke="#000"
          stroke-width="6"
          stroke-linecap="square"
          class="draw-anim delay-2"
        />
      </svg>

      <!-- g (Center) -->
      <div 
        ref="letterG"
        class="absolute inset-0 flex items-center justify-center pointer-events-none"
      >
        <span class="font-bold text-6xl pb-1 pr-1 pop-anim delay-3 font-body">g</span>
      </div>
    </div>

    <div 
      class="mt-8 text-sm font-mono tracking-widest transition-opacity duration-1000"
      :class="showText ? 'opacity-100' : 'opacity-0'"
    >
      [ CLICK TO START ]
    </div>
  </div>
</template>

<style scoped>
.draw-anim {
  stroke-dasharray: 100;
  stroke-dashoffset: 100;
  animation: draw 1.2s cubic-bezier(0.4, 0, 0.2, 1) forwards;
}

.pop-anim {
  opacity: 0;
  transform: scale(0.5) translateY(10px);
  animation: pop 0.6s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
}

.delay-1 { animation-delay: 0.2s; }
.delay-2 { animation-delay: 0.5s; }
.delay-3 { animation-delay: 1.0s; }

@keyframes draw {
  to { stroke-dashoffset: 0; }
}

@keyframes pop {
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}
</style>
