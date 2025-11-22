<script setup lang="ts">
import { ref } from 'vue'
import DoodleElement from './DoodleElement.vue'

interface Work {
  title: string
  category: string
}

interface Member {
  name: string
  role: string
  rotate: string
  works: Work[]
}

const team: Member[] = [
  { 
    name: 'ALEX', 
    role: 'FULL STACK', 
    rotate: 'rotate-2',
    works: [{ title: 'CHAOS ENGINE', category: 'AI/ML' }, { title: 'NEON SYNC', category: 'WEB3' }]
  },
  { 
    name: 'SAM', 
    role: 'DESIGN', 
    rotate: '-rotate-1',
    works: [{ title: 'PIXEL DUST', category: 'UI/UX' }, { title: 'BRAND X', category: 'IDENTITY' }]
  },
  { 
    name: 'JORDAN', 
    role: 'BACKEND', 
    rotate: 'rotate-3',
    works: [{ title: 'DATA CORE', category: 'INFRA' }, { title: 'API GATE', category: 'SERVER' }]
  },
  { 
    name: 'CASEY', 
    role: 'VIBES', 
    rotate: '-rotate-2',
    works: [{ title: 'COMMUNITY', category: 'SOCIAL' }, { title: 'EVENTS', category: 'IRL' }]
  },
  { 
    name: 'TAYLOR', 
    role: 'FRONTEND', 
    rotate: 'rotate-1',
    works: [{ title: 'GLITCH.IO', category: 'MOBILE' }, { title: 'DASH', category: 'WEB' }]
  },
  { 
    name: 'MORGAN', 
    role: 'DEVOPS', 
    rotate: '-rotate-3',
    works: [{ title: 'CLOUD NET', category: 'AWS' }, { title: 'PIPELINE', category: 'CI/CD' }]
  },
  { 
    name: 'RILEY', 
    role: 'PRODUCT', 
    rotate: 'rotate-2',
    works: [{ title: 'ROADMAP', category: 'STRATEGY' }, { title: 'USER FLOW', category: 'UX' }]
  },
  { 
    name: 'QUINN', 
    role: 'QA', 
    rotate: '-rotate-1',
    works: [{ title: 'BUG HUNT', category: 'TESTING' }, { title: 'AUTO BOT', category: 'SCRIPTS' }]
  },
  { 
    name: 'AVERY', 
    role: 'SECURITY', 
    rotate: 'rotate-3',
    works: [{ title: 'FIREWALL', category: 'SEC' }, { title: 'AUDIT', category: 'COMPLIANCE' }]
  },
]

const activeMember = ref<Member | null>(null)

const showWorks = (member: Member) => {
  activeMember.value = member
}

const hideWorks = () => {
  activeMember.value = null
}
</script>

<template>
  <section id="team" class="py-32 relative min-h-screen">
    <div class="max-w-7xl mx-auto px-6">
      <div class="flex items-end gap-4 mb-20">
        <h2 class="text-6xl font-bold tracking-tighter">THE SQUAD</h2>
        <div class="w-12 h-12 mb-4">
          <DoodleElement type="star" color="#ff3b30" />
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-16">
        <div 
          v-for="(member, index) in team" 
          :key="member.name"
          class="group relative cursor-pointer"
          :class="member.rotate"
          @mouseenter="showWorks(member)"
          @mouseleave="hideWorks"
          @click="showWorks(member)"
        >
          <!-- Member Card -->
          <div class="aspect-[3/4] bg-gray-200 border-2 border-black overflow-hidden relative grayscale group-hover:grayscale-0 transition-all duration-500 z-10">
            <!-- Placeholder for team photo -->
            <img 
              :src="`https://i.pravatar.cc/400?img=${index + 1}`" 
              :alt="member.name"
              class="w-full h-full object-cover"
            />
            
            <!-- Works Overlay -->
            <div 
              class="absolute inset-0 bg-black/90 text-white p-6 flex flex-col justify-center items-center transition-opacity duration-300"
              :class="activeMember?.name === member.name ? 'opacity-100' : 'opacity-0 pointer-events-none'"
            >
              <h4 class="text-xl font-bold mb-4 text-bright-orange">LATEST WORKS</h4>
              <ul class="space-y-4 text-center">
                <li v-for="work in member.works" :key="work.title">
                  <div class="font-bold text-2xl">{{ work.title }}</div>
                  <div class="text-xs font-mono text-gray-400">{{ work.category }}</div>
                </li>
              </ul>
            </div>
          </div>

          <div class="mt-4 text-center relative z-20 bg-warm-cream">
            <h3 class="text-2xl font-bold">{{ member.name }}</h3>
            <p class="font-mono text-sm text-gray-500">{{ member.role }}</p>
          </div>

          <!-- Random doodle decoration -->
          <div v-if="index === 0" class="absolute -top-6 -left-6 w-12 h-12 z-0">
            <DoodleElement type="circle" color="#007aff" />
          </div>
          <div v-if="index === 4" class="absolute -bottom-6 -right-6 w-16 h-16 z-0 rotate-12">
            <DoodleElement type="scribble" color="#ff3b30" />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
