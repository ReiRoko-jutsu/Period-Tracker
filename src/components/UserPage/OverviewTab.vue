<template>
  <div class="space-y-6 animate-fade-in-up pb-10">
    
    <div class="bg-gradient-to-br from-white to-rose-50/30 rounded-3xl p-6 sm:p-10 shadow-sm border border-rose-100/60 flex flex-col md:flex-row items-center gap-10 relative overflow-hidden group hover:shadow-md transition-all duration-500">
      <div class="absolute top-0 right-0 w-72 h-72 bg-gradient-to-bl from-rose-100 to-orange-50 rounded-full blur-3xl opacity-50 -mr-20 -mt-20 z-0 transition-transform duration-700 group-hover:scale-110 group-hover:rotate-12"></div>
      
      <div class="relative w-48 h-48 flex-shrink-0 z-10">
        <svg class="w-full h-full transform -rotate-90 drop-shadow-lg" viewBox="0 0 100 100">
          <circle cx="50" cy="50" r="45" fill="none" stroke="#fef1f2" stroke-width="6" />
          <circle 
            cx="50" cy="50" r="45" fill="none" stroke="#f43f5e" stroke-width="6" stroke-linecap="round"
            :stroke-dasharray="283" 
            :stroke-dashoffset="dashOffset" 
            class="transition-all duration-1500 ease-out animate-draw-circle" 
          />
        </svg>
        <div class="absolute inset-0 flex flex-col items-center justify-center">
          <span class="text-sm font-bold text-gray-400 uppercase tracking-widest mb-1">Day</span>
          <span class="text-5xl font-extrabold text-gray-900 tracking-tighter">{{ cycleData.selectedDate }}</span>
          <span v-if="isOvulation" class="mt-2 text-[10px] font-bold uppercase tracking-wider bg-indigo-100 text-indigo-600 px-3 py-1 rounded-full animate-pulse-glow shadow-sm">
            Ovulation
          </span>
        </div>
      </div>

      <div class="z-10 text-center md:text-left flex-1">
        <div class="inline-flex items-center gap-2 px-3 py-1.5 bg-white rounded-full shadow-sm border border-gray-100 text-xs font-bold text-rose-500 uppercase tracking-wider mb-4">
          <span class="w-2 h-2 rounded-full" :class="phaseDotColor"></span>
          {{ currentPhaseName }} Phase
        </div>
        
        <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 mb-3 tracking-tight">
          {{ phaseHeadline }}
        </h2>
        <p class="text-gray-600 mb-6 text-lg">
          Your next period is expected in <strong class="text-rose-600 font-bold">{{ daysUntilNextPeriod }} days</strong>.
        </p>
        
        <div class="flex flex-wrap justify-center md:justify-start gap-3">
          <button @click="navigateTo('calendar')" class="bg-gray-900 hover:bg-rose-600 text-white px-6 py-2.5 rounded-xl text-sm font-bold shadow-md hover:shadow-lg transition-all transform hover:-translate-y-0.5">
            View Calendar
          </button>
          <button @click="navigateTo('settings')" class="bg-white hover:bg-gray-50 text-gray-700 px-6 py-2.5 rounded-xl text-sm font-bold border border-gray-200 shadow-sm transition-all">
            Edit Cycle
          </button>
        </div>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      
      <div class="bg-white rounded-3xl p-6 shadow-sm border border-gray-100 hover:shadow-md transition-shadow duration-300 flex flex-col justify-between">
        <div>
          <h3 class="text-lg font-bold text-gray-900 mb-1">Quick Check-in</h3>
          <p class="text-gray-500 text-sm mb-5">How are you feeling today?</p>
          
          <div class="flex justify-between mb-4">
            <button v-for="mood in ['😊', '😴', '😖', '🔥']" :key="mood" class="w-12 h-12 rounded-2xl bg-gray-50 hover:bg-rose-50 border border-gray-100 text-2xl flex items-center justify-center transition-all transform hover:scale-110 hover:shadow-sm">
              {{ mood }}
            </button>
          </div>
        </div>
        <button class="w-full text-center text-sm font-bold text-rose-600 hover:text-rose-500 transition py-2 bg-rose-50 rounded-xl mt-2">
          Add Full Log +
        </button>
      </div>

      <div class="bg-white rounded-3xl p-6 shadow-sm border border-gray-100 hover:shadow-md transition-shadow duration-300">
        <h3 class="text-lg font-bold text-gray-900 mb-1">Body Status</h3>
        <p class="text-gray-500 text-sm mb-5">Based on your current phase</p>
        
        <div class="space-y-4">
          <div class="flex items-center justify-between">
            <span class="text-sm font-semibold text-gray-600 flex items-center gap-2">🩸 Energy Level</span>
            <span class="text-sm font-bold text-gray-900">Moderate</span>
          </div>
          <div class="w-full h-2 bg-gray-100 rounded-full overflow-hidden">
            <div class="h-full bg-yellow-400 w-3/5 rounded-full"></div>
          </div>
          
          <div class="flex items-center justify-between mt-4">
            <span class="text-sm font-semibold text-gray-600 flex items-center gap-2">💧 Hydration Need</span>
            <span class="text-sm font-bold text-gray-900">High</span>
          </div>
          <div class="w-full h-2 bg-gray-100 rounded-full overflow-hidden">
            <div class="h-full bg-blue-400 w-4/5 rounded-full"></div>
          </div>
        </div>
      </div>

      <div class="bg-gray-900 rounded-3xl p-6 shadow-md border border-gray-800 hover:shadow-lg transition-shadow duration-300 text-white lg:col-span-1 md:col-span-2">
        <h3 class="text-lg font-bold mb-1">Up Next</h3>
        <p class="text-gray-400 text-sm mb-5">Upcoming cycle events</p>
        
        <div class="space-y-5 relative before:absolute before:inset-0 before:ml-2 before:-translate-x-px md:before:mx-auto md:before:translate-x-0 before:h-full before:w-0.5 before:bg-gradient-to-b before:from-transparent before:via-gray-700 before:to-transparent pl-6">
          
          <div class="relative flex items-center justify-between">
            <div class="absolute w-3 h-3 bg-indigo-400 rounded-full -left-[1.65rem] border-2 border-gray-900"></div>
            <div>
              <p class="text-sm font-bold text-indigo-300">Fertile Window</p>
              <p class="text-xs text-gray-400">In 2 days</p>
            </div>
          </div>

          <div class="relative flex items-center justify-between">
            <div class="absolute w-3 h-3 bg-rose-500 rounded-full -left-[1.65rem] border-2 border-gray-900"></div>
            <div>
              <p class="text-sm font-bold text-rose-400">Next Period</p>
              <p class="text-xs text-gray-400">In {{ daysUntilNextPeriod }} days</p>
            </div>
          </div>

        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { inject, computed } from 'vue';

// 1. Inject shared data and navigation from UserDashboard.vue
const cycleData = inject('cycleData');
const navigateTo = inject('navigateTo');

// 2. Computed Logic for the UI
const nextPeriodDay = computed(() => cycleData.cycleStartDay + cycleData.cycleLength);
const ovulationDay = computed(() => nextPeriodDay.value - 14);

// Handle edge cases for 30 day visual demo wrap
const wrappedOvulation = computed(() => ovulationDay.value > 30 ? ovulationDay.value - 30 : ovulationDay.value);
const wrappedNextPeriod = computed(() => nextPeriodDay.value > 30 ? nextPeriodDay.value - 30 : nextPeriodDay.value);

const isOvulation = computed(() => cycleData.selectedDate === wrappedOvulation.value);

const daysUntilNextPeriod = computed(() => {
  let diff = wrappedNextPeriod.value - cycleData.selectedDate;
  if (diff < 0) diff += 30; // Handle month wrap
  return diff;
});

// Calculate SVG Dash Offset for the progress circle (0 to 283)
const dashOffset = computed(() => {
  const percentage = cycleData.selectedDate / cycleData.cycleLength;
  const maxDash = 283;
  return maxDash - (maxDash * percentage);
});

// Determine Phase Name
const currentPhaseName = computed(() => {
  const day = cycleData.selectedDate;
  const start = cycleData.cycleStartDay;
  const pLen = cycleData.periodLength;
  
  if (day >= start && day < start + pLen) return 'Menstrual';
  if (day === wrappedOvulation.value) return 'Ovulation';
  if (day > start + pLen && day < wrappedOvulation.value) return 'Follicular';
  return 'Luteal';
});

// Determine Phase Dot Color
const phaseDotColor = computed(() => {
  const phase = currentPhaseName.value;
  if (phase === 'Menstrual') return 'bg-rose-500 animate-pulse';
  if (phase === 'Ovulation') return 'bg-indigo-500 animate-pulse';
  if (phase === 'Follicular') return 'bg-orange-400';
  return 'bg-teal-400';
});

// Dynamic Headline based on Phase
const phaseHeadline = computed(() => {
  const phase = currentPhaseName.value;
  if (phase === 'Menstrual') return 'Take it easy today. 🩸';
  if (phase === 'Ovulation') return 'High chance of pregnancy! ✨';
  if (phase === 'Follicular') return 'Your energy is rising. 🌱';
  return 'Winding down. ☁️';
});
</script>

<style scoped>
/* Staggered slide up animation for the whole page */
.animate-fade-in-up {
  animation: fadeInUp 0.6s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(15px); }
  to { opacity: 1; transform: translateY(0); }
}

/* SVG Circle Drawing Animation */
.animate-draw-circle {
  transition: stroke-dashoffset 1s ease-out;
}

/* The Heartbeat Pulse Glow for Ovulation Day */
.animate-pulse-glow {
  animation: pulseGlow 2s infinite;
}
@keyframes pulseGlow {
  0% { box-shadow: 0 0 0 0 rgba(99, 102, 241, 0.4); }
  70% { box-shadow: 0 0 0 6px rgba(99, 102, 241, 0); }
  100% { box-shadow: 0 0 0 0 rgba(99, 102, 241, 0); }
}
</style>