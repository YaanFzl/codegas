<script setup lang="ts">
import BentoLayout from '../components/bento/BentoLayout.vue'
import HeroBlock from '../components/bento/HeroBlock.vue'
import AboutBlock from '../components/bento/AboutBlock.vue'
import TeamGrid from '../components/TeamGrid.vue'
</script>

<template>
  <main class="overflow-hidden bg-warm-cream min-h-screen pb-20">
    <BentoLayout>
      <HeroBlock />
      <AboutBlock />
    </BentoLayout>

    <!-- Keep Team Grid below for now, or integrate it later -->
    <TeamGrid />
  </main>
</template>
