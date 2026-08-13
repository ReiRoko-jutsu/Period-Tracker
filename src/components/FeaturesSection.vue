<template>
  <section id="features" class="min-h-screen flex items-center py-20 bg-gradient-to-br from-rose-50 via-[#fefafb] to-rose-100 overflow-hidden w-full">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full">
      
      <div class="text-center mb-20">
        <h2 class="text-4xl md:text-5xl font-extrabold text-gray-900 tracking-tight mb-4">
          Everything You Need
        </h2>
        <p class="text-lg text-gray-600 max-w-2xl mx-auto">
          Track your cycle with precision and get insights that matter, all in one beautifully simple interface.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        <div
          v-for="(feature, index) in features"
          :key="feature.id"
          class="group relative bg-white/80 backdrop-blur-sm rounded-3xl p-8 shadow-sm hover:shadow-2xl hover:shadow-rose-200/50 transition-all duration-500 ease-out transform hover:-translate-y-2 border border-rose-100/50 overflow-hidden cursor-pointer"
          @mouseenter="activeCard = index"
          @mouseleave="activeCard = null"
        >
          <div class="absolute inset-0 bg-gradient-to-br from-rose-50/80 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500 z-0"></div>

          <div class="relative z-10">
            <div class="w-16 h-16 mb-8 rounded-2xl bg-rose-100/50 flex items-center justify-center text-3xl text-rose-500 group-hover:bg-rose-500 group-hover:text-white group-hover:scale-110 group-hover:rotate-3 transition-all duration-300 shadow-sm border border-rose-100 group-hover:border-transparent">
              {{ feature.icon }}
            </div>

            <h3 class="text-2xl font-bold text-gray-900 mb-4 group-hover:text-rose-600 transition-colors duration-300">
              {{ feature.title }}
            </h3>
            <p class="text-gray-600 leading-relaxed">
              {{ feature.desc }}
            </p>
          </div>

          <div class="absolute bottom-0 left-0 h-1 bg-rose-500 w-0 group-hover:w-full transition-all duration-500 ease-out"></div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

// Tracks which card is currently being hovered
const activeCard = ref(null);

// Data array keeps the template DRY and clean
const features = [
  { 
    id: 1, 
    icon: '📅', 
    title: 'Period Predictions', 
    desc: 'Accurately forecast your next period based on your unique cycle history, so you\'re never caught off guard.' 
  },
  { 
    id: 2, 
    icon: '✨', 
    title: 'Fertility Window', 
    desc: 'Identify your estimated ovulation day and fertile window, whether you are trying to conceive or just tracking.' 
  },
  { 
    id: 3, 
    icon: '🔒', 
    title: 'Privacy First', 
    desc: 'Your health data belongs to you. We prioritize local tracking and secure data handling for your peace of mind.' 
  }
];
</script>