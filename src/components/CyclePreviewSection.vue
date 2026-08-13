<template>
  <section class="py-20 bg-white overflow-hidden">
    <div class="max-w-7xl mx-auto px-6">
      
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
        
        <div class="space-y-8 animate-on-scroll">
          <div>
            <span class="text-rose-600 font-bold tracking-widest uppercase text-sm">Interactive Preview</span>
            <h2 class="text-4xl md:text-5xl font-extrabold text-gray-900 mt-2 leading-tight">
              Experience your cycle in <span class="text-rose-500">full color.</span>
            </h2>
            <p class="text-gray-600 text-lg mt-4 leading-relaxed">
              AuraTrack doesn't just give you dates; it gives you context. Explore how our interface adapts to your body's hormonal shifts.
            </p>
          </div>

          <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
            <button 
              v-for="(data, phase) in phasePreviews" 
              :key="phase"
              @click="activePhase = phase"
              class="flex flex-col items-center p-4 rounded-2xl border-2 transition-all duration-300"
              :class="activePhase === phase ? data.borderClass + ' ' + data.bgClass : 'border-gray-100 hover:border-gray-200'"
            >
              <span class="text-2xl mb-2">{{ data.icon }}</span>
              <span class="text-xs font-bold uppercase tracking-tighter" :class="activePhase === phase ? data.textClass : 'text-gray-400'">
                {{ phase }}
              </span>
            </button>
          </div>

          <div class="p-6 bg-gray-50 rounded-3xl border border-gray-100">
            <h4 class="font-bold text-gray-900 flex items-center gap-2">
              <span class="text-xl">💡</span> {{ phasePreviews[activePhase].insightTitle }}
            </h4>
            <p class="text-gray-600 text-sm mt-2 leading-relaxed">
              {{ phasePreviews[activePhase].insightText }}
            </p>
          </div>
        </div>

        <div class="relative">
          <div class="absolute -top-10 -right-10 w-64 h-64 bg-rose-100 rounded-full blur-3xl opacity-50"></div>
          <div class="absolute -bottom-10 -left-10 w-64 h-64 bg-indigo-100 rounded-full blur-3xl opacity-50"></div>

          <div class="relative z-10 bg-white rounded-[2.5rem] shadow-2xl border border-gray-100 p-2 overflow-hidden transform hover:rotate-1 transition-transform duration-500">
            <div class="bg-gray-50 rounded-[2rem] p-6 sm:p-8 min-h-[450px] transition-colors duration-500" :class="phasePreviews[activePhase].mockupBg">
              
              <div class="flex justify-between items-center mb-8">
                <div class="w-8 h-8 rounded-full bg-white shadow-sm flex items-center justify-center text-xs">👤</div>
                <div class="px-4 py-1 bg-white/80 backdrop-blur-sm rounded-full text-[10px] font-black uppercase tracking-widest shadow-sm">
                  {{ activePhase }} Phase
                </div>
                <div class="w-8 h-8 rounded-full bg-white shadow-sm flex items-center justify-center text-xs">🔔</div>
              </div>

              <div class="flex flex-col items-center justify-center space-y-6 py-4">
                <div class="relative w-40 h-40">
                  <svg class="w-full h-full transform -rotate-90" viewBox="0 0 100 100">
                    <circle cx="50" cy="50" r="45" fill="none" stroke="white" stroke-width="8" />
                    <circle 
                      cx="50" cy="50" r="45" fill="none" 
                      :stroke="phasePreviews[activePhase].color" 
                      stroke-width="8" 
                      stroke-linecap="round"
                      stroke-dasharray="283"
                      :stroke-dashoffset="phasePreviews[activePhase].offset"
                      class="transition-all duration-1000 ease-in-out"
                    />
                  </svg>
                  <div class="absolute inset-0 flex flex-col items-center justify-center">
                    <span class="text-sm font-bold text-gray-400">Day</span>
                    <span class="text-4xl font-black text-gray-900">{{ phasePreviews[activePhase].day }}</span>
                  </div>
                </div>

                <div class="text-center animate-fade-in">
                  <h3 class="text-xl font-black text-gray-900">{{ phasePreviews[activePhase].headline }}</h3>
                  <p class="text-gray-500 text-sm mt-1">Your hormones are {{ phasePreviews[activePhase].hormoneStatus }}</p>
                </div>
              </div>

              <div class="grid grid-cols-2 gap-3 mt-4">
                <div class="bg-white/80 p-3 rounded-2xl shadow-sm text-center">
                  <p class="text-[10px] text-gray-400 font-bold uppercase">Energy</p>
                  <p class="text-sm font-bold">{{ phasePreviews[activePhase].energy }}</p>
                </div>
                <div class="bg-white/80 p-3 rounded-2xl shadow-sm text-center">
                  <p class="text-[10px] text-gray-400 font-bold uppercase">Mood</p>
                  <p class="text-sm font-bold">{{ phasePreviews[activePhase].mood }}</p>
                </div>
              </div>

            </div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue';

const activePhase = ref('Menstrual');

const phasePreviews = {
  'Menstrual': {
    icon: '🩸',
    day: '02',
    color: '#f43f5e', // rose-500
    offset: '260',
    headline: 'Rest & Recharge',
    hormoneStatus: 'at their lowest',
    energy: 'Low',
    mood: 'Reflective',
    insightTitle: 'The Winter Phase',
    insightText: 'Focus on iron-rich foods and gentle movement. Your body is doing hard work; give it the rest it deserves.',
    bgClass: 'bg-rose-50',
    borderClass: 'border-rose-200',
    textClass: 'text-rose-600',
    mockupBg: 'bg-rose-50/50'
  },
  'Follicular': {
    icon: '🌱',
    day: '09',
    color: '#fb923c', // orange-400
    offset: '200',
    headline: 'Rising Energy',
    hormoneStatus: 'increasing',
    energy: 'Building',
    mood: 'Social',
    insightTitle: 'The Spring Phase',
    insightText: 'Estrogen is rising! This is the perfect time to start new projects or high-intensity workouts.',
    bgClass: 'bg-orange-50',
    borderClass: 'border-orange-200',
    textClass: 'text-orange-600',
    mockupBg: 'bg-orange-50/50'
  },
  'Ovulation': {
    icon: '✨',
    day: '14',
    color: '#6366f1', // indigo-500
    offset: '141',
    headline: 'Peak Vitality',
    hormoneStatus: 'at their peak',
    energy: 'High',
    mood: 'Confident',
    insightTitle: 'The Summer Phase',
    insightText: 'You are at your most social and energetic. Testosterone and Estrogen peak, making you feel unstoppable.',
    bgClass: 'bg-indigo-50',
    borderClass: 'border-indigo-200',
    textClass: 'text-indigo-600',
    mockupBg: 'bg-indigo-50/50'
  },
  'Luteal': {
    icon: '☁️',
    day: '24',
    color: '#2dd4bf', // teal-400
    offset: '40',
    headline: 'Slow & Steady',
    hormoneStatus: 'shifting',
    energy: 'Waning',
    mood: 'Inward',
    insightTitle: 'The Autumn Phase',
    insightText: 'Progesterone rises, which can cause cravings and a desire for solo time. Focus on strength over cardio.',
    bgClass: 'bg-teal-50',
    borderClass: 'border-teal-200',
    textClass: 'text-teal-600',
    mockupBg: 'bg-teal-50/50'
  }
};
</script>

<style scoped>
.animate-draw-circle {
  transition: stroke-dashoffset 1s cubic-bezier(0.4, 0, 0.2, 1);
}

.animate-fade-in {
  animation: fadeIn 0.5s ease-out forwards;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>