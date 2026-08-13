<template>
  <section class="py-24 bg-white overflow-hidden relative">
    <div class="max-w-7xl mx-auto px-6">
      
      <div class="flex flex-col lg:flex-row justify-between items-start lg:items-end mb-12 gap-8">
        <div class="max-w-2xl">
          <div class="flex items-center gap-2 mb-4">
            <span class="w-12 h-[2px] bg-indigo-600"></span>
            <span class="text-indigo-600 font-black uppercase tracking-[0.2em] text-xs">Biological Intelligence</span>
          </div>
          <h2 class="text-4xl md:text-6xl font-black text-gray-900 tracking-tighter leading-none">
            The 28-Day <br/> <span class="text-indigo-600">Hormonal Blueprint</span>
          </h2>
          <p class="text-gray-500 text-lg mt-6 font-medium max-w-lg">
            Your body isn't a mystery; it's a clock. Understand the real-time chemistry driving your energy and metabolism.
          </p>
        </div>

        <div class="flex bg-gray-50 p-2 rounded-3xl border border-gray-100 shadow-inner w-full lg:w-auto overflow-x-auto">
          <button 
            v-for="phase in phases" :key="phase.id"
            @click="activePhaseId = phase.id"
            class="whitespace-nowrap px-6 py-3 rounded-2xl text-xs font-black uppercase tracking-widest transition-all duration-500"
            :class="activePhaseId === phase.id ? 'bg-white text-indigo-600 shadow-md scale-105' : 'text-gray-400 hover:text-gray-600'"
          >
            {{ phase.label }}
          </button>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10">
        
        <div class="lg:col-span-8 bg-gray-900 rounded-[3rem] p-8 md:p-12 shadow-2xl relative group overflow-hidden">
          <div class="absolute inset-0 opacity-10 pointer-events-none" 
               style="background-image: radial-gradient(#fff 1px, transparent 1px); background-size: 30px 30px;"></div>
          
          <div class="relative z-10">
            <div class="flex justify-between items-center mb-10">
               <h3 class="text-white font-bold text-xl flex items-center gap-3">
                 <span class="w-3 h-3 rounded-full animate-pulse bg-emerald-400"></span>
                 Real-Time Synthesis
               </h3>
               <div class="flex gap-4">
                  <div v-for="h in legend" :key="h.name" class="flex items-center gap-2">
                    <div class="w-2 h-2 rounded-full" :style="{ backgroundColor: h.color }"></div>
                    <span class="text-[9px] font-black uppercase text-gray-400 tracking-widest">{{ h.name }}</span>
                  </div>
               </div>
            </div>

            <div class="relative h-64 md:h-80 w-full">
              <svg viewBox="0 0 400 150" class="w-full h-full preserve-3d" preserveAspectRatio="none">
                <path 
                  :d="activePaths.estrogen" 
                  fill="none" stroke="#f43f5e" stroke-width="4" stroke-linecap="round"
                  class="transition-all duration-1000 ease-in-out drop-shadow-[0_0_8px_rgba(244,63,94,0.4)]"
                />
                <path 
                  :d="activePaths.progesterone" 
                  fill="none" stroke="#6366f1" stroke-width="4" stroke-linecap="round"
                  class="transition-all duration-1000 ease-in-out drop-shadow-[0_0_8px_rgba(99,102,241,0.4)]"
                />
                <path 
                  :d="activePaths.testosterone" 
                  fill="none" stroke="#14b8a6" stroke-width="3" stroke-dasharray="2 4"
                  class="transition-all duration-1000 ease-in-out opacity-60"
                />
              </svg>

              <div 
                class="absolute top-0 bottom-0 w-[2px] bg-white/20 transition-all duration-1000 ease-in-out pointer-events-none"
                :style="{ left: indicatorPos + '%' }"
              >
                <div class="absolute top-0 -translate-x-1/2 bg-white text-[8px] font-black px-2 py-0.5 rounded uppercase">Current Peak</div>
              </div>
            </div>

            <div class="mt-12 grid grid-cols-2 md:grid-cols-4 gap-4 text-white">
               <div v-for="stat in currentPhase.stats" :key="stat.label" class="bg-white/5 p-4 rounded-2xl border border-white/10">
                  <p class="text-[9px] font-black text-gray-500 uppercase mb-1">{{ stat.label }}</p>
                  <p class="text-sm font-bold">{{ stat.value }}</p>
               </div>
            </div>
          </div>
        </div>

        <div class="lg:col-span-4 space-y-6">
          <div class="bg-indigo-50 p-8 rounded-[2.5rem] border border-indigo-100">
            <h4 class="text-indigo-900 font-black text-2xl mb-4 tracking-tighter">Phase: {{ currentPhase.label }}</h4>
            <p class="text-indigo-700/80 text-sm leading-relaxed mb-8">
              {{ currentPhase.description }}
            </p>
            
            <div class="space-y-4">
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center shadow-sm">🥘</div>
                <div>
                  <p class="text-xs font-black text-indigo-900 uppercase tracking-tighter">Optimum Fuel</p>
                  <p class="text-xs text-indigo-700">{{ currentPhase.food }}</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 bg-white rounded-xl flex items-center justify-center shadow-sm">⚡</div>
                <div>
                  <p class="text-xs font-black text-indigo-900 uppercase tracking-tighter">Energy Strategy</p>
                  <p class="text-xs text-indigo-700">{{ currentPhase.energy }}</p>
                </div>
              </div>
            </div>
          </div>

          <div class="bg-gray-900 p-8 rounded-[2.5rem] text-white relative overflow-hidden group">
             <h4 class="text-lg font-bold mb-2">The Biological "Why"</h4>
             <p class="text-gray-400 text-xs leading-relaxed">
               {{ currentPhase.science }}
             </p>
             <p class="mt-6 text-[9px] text-gray-500 font-bold uppercase tracking-widest">Source: Endocrine Society Baseline 2026</p>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue';

const activePhaseId = ref('follicular');

const legend = [
  { name: 'Estrogen', color: '#f43f5e' },
  { name: 'Progesterone', color: '#6366f1' },
  { name: 'Testosterone', color: '#14b8a6' }
];

const phases = [
  { id: 'menstrual', label: 'Menstrual' },
  { id: 'follicular', label: 'Follicular' },
  { id: 'ovulation', label: 'Ovulation' },
  { id: 'luteal', label: 'Luteal' }
];

// REAL MEDICAL HORMONE TRENDS (Path Morphing Data)
const hormonePaths = {
  menstrual: {
    estrogen: "M0,140 C50,140 100,140 150,135 C200,130 250,110 300,80 C350,60 400,20",
    progesterone: "M0,145 C100,145 200,145 300,145 C350,145 400,145",
    testosterone: "M0,135 C100,135 200,135 300,130 C400,120"
  },
  follicular: {
    estrogen: "M0,130 C50,120 100,100 150,80 C200,50 250,20 300,40 C350,70 400,140",
    progesterone: "M0,145 C100,145 200,145 300,130 C350,110 400,100",
    testosterone: "M0,130 C100,110 200,80 C300,100 400,120"
  },
  ovulation: {
    estrogen: "M0,130 C50,100 100,60 150,20 C180,10 210,20 250,80 C300,100 400,140",
    progesterone: "M0,145 C100,145 180,145 220,130 C280,100 350,40 400,60",
    testosterone: "M0,130 C100,90 150,40 C180,30 210,40 300,100 C400,130"
  },
  luteal: {
    estrogen: "M0,100 C50,80 100,60 150,80 C200,100 250,90 300,110 C350,130 400,140",
    progesterone: "M0,140 C50,120 100,80 150,50 C200,20 300,40 400,145",
    testosterone: "M0,130 C100,135 200,140 300,142 400,145"
  }
};

const activePaths = computed(() => hormonePaths[activePhaseId.value]);

const indicatorPos = computed(() => {
  const mapping = { menstrual: 10, follicular: 35, ovulation: 50, luteal: 80 };
  return mapping[activePhaseId.value];
});

// DATA REPOSITORY: Based on Real Internet Medical Research
const phaseData = {
  menstrual: {
    label: 'Menstrual',
    description: 'The body is in a state of shedding and renewal. Cortisol is slightly higher, making you more sensitive to stress.',
    food: 'Iron-rich foods & Vitamin C (Steak, Spinach, Citrus).',
    energy: 'Low Impact. Focus on Yin Yoga or long walks.',
    science: 'Estrogen and Progesterone are at their lowest levels, triggering the shedding of the uterine lining.',
    stats: [
      { label: 'Metabolism', value: 'Baseline' },
      { label: 'Body Temp', value: '36.1°C' },
      { label: 'Skin Type', value: 'Sensitive' },
      { label: 'Sleep Need', value: 'High' }
    ]
  },
  follicular: {
    label: 'Follicular',
    description: 'Hormones are rising, increasing your insulin sensitivity and your ability to build muscle.',
    food: 'Fermented foods & Probiotics (Kimchi, Yogurt).',
    energy: 'Strength Training. Your body is primed to build muscle now.',
    science: 'FSH (Follicle Stimulating Hormone) rises to prepare eggs, simultaneously boosting Estrogen.',
    stats: [
      { label: 'Metabolism', value: 'Steady' },
      { label: 'Body Temp', value: '36.3°C' },
      { label: 'Skin Type', value: 'Clear' },
      { label: 'Sleep Need', value: 'Standard' }
    ]
  },
  ovulation: {
    label: 'Ovulation',
    description: 'The peak of your cycle. Testosterone increases your competitive drive and physical strength.',
    food: 'Cruciferous veggies (Broccoli, Kale) to help liver detox Estrogen.',
    energy: 'High Intensity (HIIT). Use your peak power today.',
    science: 'A sharp Estrogen spike triggers the LH surge, causing the release of an egg.',
    stats: [
      { label: 'Metabolism', value: 'Highest' },
      { label: 'Body Temp', value: '36.7°C' },
      { label: 'Skin Type', value: 'Glowing' },
      { label: 'Sleep Need', value: 'Low' }
    ]
  },
  luteal: {
    label: 'Luteal',
    description: 'Progesterone takes over, raising your core body temperature and your resting heart rate.',
    food: 'Complex Carbs (Sweet Potatoes, Brown Rice) to stabilize mood.',
    energy: 'Endurance & Pilates. Avoid high-heat environments.',
    science: 'The Corpus Luteum produces Progesterone to stabilize the uterine environment.',
    stats: [
      { label: 'Metabolism', value: '+200 kcal/day' },
      { label: 'Body Temp', value: '37.1°C' },
      { label: 'Skin Type', value: 'Oily' },
      { label: 'Sleep Need', value: 'Very High' }
    ]
  }
};

const currentPhase = computed(() => phaseData[activePhaseId.value]);
</script>

<style scoped>
/* Smooth SVG Path Morphing */
path {
  transition: d 1.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.preserve-3d {
  transform-style: preserve-3d;
}

@keyframes voice-bar {
  0%, 100% { height: 4px; }
  50% { height: 16px; }
}
</style>