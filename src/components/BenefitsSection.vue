<template>
  <section class="min-h-screen flex items-center py-24 bg-gradient-to-tr from-[#fdf6f7] via-[#f8fcfb] to-[#f4f7fd] w-full overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full flex flex-col md:flex-row items-center gap-16">
      
      <div class="w-full md:w-1/2 space-y-10 relative z-10 order-2 md:order-1">
        
        <div class="space-y-4">
          <span class="inline-flex items-center rounded-full bg-rose-100 px-4 py-1.5 text-xs font-semibold text-rose-600 border border-rose-200 shadow-inner">
            Health Insight
          </span>
          <h2 class="text-4xl md:text-5xl font-extrabold text-gray-950 tracking-tight leading-tight">
            Knowledge is <span class="text-rose-500">Empowerment</span>
          </h2>
          <p class="text-lg text-gray-700 leading-relaxed max-w-xl">
            Your menstrual cycle is considered your "fifth vital sign." By tracking, you aren't just logging dates; you are unlocking a deeper understanding of your overall well-being.
          </p>
        </div>
        
        <ul class="space-y-6">
          <li 
            v-for="(benefit, index) in benefits" 
            :key="index"
            class="group cursor-pointer bg-white p-6 rounded-2xl shadow-sm hover:shadow-lg transition-all duration-300 border border-gray-100/50 flex gap-5 items-start"
            :class="{'ring-2 ring-rose-300 shadow-rose-100 bg-rose-50/50 border-transparent transform translate-x-2' : activeBenefitIndex === index}"
            @mouseenter="activeBenefitIndex = index"
          >
            <div class="flex-shrink-0 w-10 h-10 rounded-full border flex items-center justify-center font-bold mt-1 transition-all duration-300"
              :class="activeBenefitIndex === index ? 'bg-rose-500 border-rose-500 text-white shadow-md scale-110' : 'bg-rose-100 border-rose-200 text-rose-600'"
            >
              ✓
            </div>
            
            <div class="space-y-1">
              <h4 class="text-xl font-semibold text-gray-900 transition-colors duration-300"
                :class="{'text-rose-700' : activeBenefitIndex === index}"
              >
                {{ benefit.title }}
              </h4>
              <p class="text-gray-600 text-sm leading-relaxed group-hover:text-gray-800">
                {{ benefit.desc }}
              </p>
            </div>
          </li>
        </ul>
      </div>

      <div class="w-full md:w-1/2 relative order-1 md:order-2 flex justify-center mt-10 md:mt-0">
        <div class="relative w-full max-w-[320px] md:max-w-[400px]">
          
          <div class="w-[260px] md:w-[280px] h-[520px] md:h-[550px] mx-auto bg-white rounded-[2.5rem] shadow-2xl border-[6px] border-gray-900 overflow-hidden relative z-20">
            <div class="absolute top-0 left-1/2 -translate-x-1/2 w-32 h-6 bg-gray-900 rounded-b-2xl z-30"></div>

            <transition name="fade" mode="out-in">
              <img 
                :key="activeBenefit.visual"
                :src="activeBenefit.visual" 
                :alt="activeBenefit.title"
                class="w-full h-full object-cover transition-transform duration-700 transform scale-100 hover:scale-105"
              />
            </transition>
          </div>
          
          <div class="absolute top-12 -right-4 md:-right-16 z-30 animate-float-slow">
            <transition name="slide-up" mode="out-in">
              <div :key="activeBenefit.badge1.text" class="bg-white/80 backdrop-blur-md shadow-xl rounded-2xl p-4 border border-white flex items-center gap-3 w-48">
                <div class="text-2xl">{{ activeBenefit.badge1.icon }}</div>
                <div>
                  <p class="text-[10px] font-bold text-gray-400 uppercase tracking-wider">{{ activeBenefit.badge1.label }}</p>
                  <p class="text-sm font-bold text-gray-800">{{ activeBenefit.badge1.text }}</p>
                </div>
              </div>
            </transition>
          </div>

          <div class="absolute bottom-20 -left-6 md:-left-20 z-30 animate-float-fast">
            <transition name="slide-up" mode="out-in">
              <div :key="activeBenefit.badge2.text" class="bg-white/80 backdrop-blur-md shadow-xl rounded-2xl p-4 border border-white flex items-center gap-3 w-52">
                <div class="text-2xl">{{ activeBenefit.badge2.icon }}</div>
                <div>
                  <p class="text-[10px] font-bold text-gray-400 uppercase tracking-wider">{{ activeBenefit.badge2.label }}</p>
                  <p class="text-sm font-bold text-gray-800">{{ activeBenefit.badge2.text }}</p>
                </div>
              </div>
            </transition>
          </div>

          <div class="absolute top-1/4 -left-10 w-32 h-32 bg-rose-200 rounded-full blur-3xl opacity-60 z-0 animate-pulse"></div>
          <div class="absolute bottom-1/4 -right-10 w-40 h-40 bg-indigo-200 rounded-full blur-3xl opacity-60 z-0 animate-pulse" style="animation-delay: 1s;"></div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue';

// Using the reliable Placehold.co images for instant testing
const appVisuals = {
  planning: 'https://placehold.co/600x1200/ffe4e6/be123c?text=Calendar+UI',
  spotting: 'https://placehold.co/600x1200/e0e7ff/4338ca?text=Health+Charts',
  understanding: 'https://placehold.co/600x1200/f3e8ff/7e22ce?text=Mood+Tracker'
};

const activeBenefitIndex = ref(0);

// Upgraded data structure with short floating insights (badges)
const benefits = [
  {
    title: 'Plan Your Life:',
    desc: 'Schedule vacations, workouts, and important events around your natural energy levels.',
    visual: appVisuals.planning,
    badge1: { icon: '🌸', label: 'Prediction', text: 'Fertile in 2 days' },
    badge2: { icon: '⚡', label: 'Energy Level', text: 'High (Follicular)' }
  },
  {
    title: 'Spot Irregularities:',
    desc: 'Easily identify sudden changes in your cycle length to discuss with your healthcare provider.',
    visual: appVisuals.spotting,
    badge1: { icon: '📊', label: 'Cycle Avg', text: '28.4 Days' },
    badge2: { icon: '⚠️', label: 'Alert', text: 'Cycle 3 days late' }
  },
  {
    title: 'Understand Moods:',
    desc: 'Connect the dots between your cycle phases and how you feel mentally and physically.',
    visual: appVisuals.understanding,
    badge1: { icon: '🧘‍♀️', label: 'Logged', text: 'Feeling Calm' },
    badge2: { icon: '💡', label: 'Insight', text: 'PMS phase starting' }
  }
];

const activeBenefit = computed(() => benefits[activeBenefitIndex.value]);
</script>

<style scoped>
/* Vue Transitions for smooth swapping */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.4s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

.slide-up-enter-active, .slide-up-leave-active {
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}
.slide-up-enter-from {
  opacity: 0;
  transform: translateY(15px) scale(0.95);
}
.slide-up-leave-to {
  opacity: 0;
  transform: translateY(-15px) scale(0.95);
}

/* Custom CSS animations for continuous floating */
.animate-float-slow {
  animation: float 6s ease-in-out infinite;
}
.animate-float-fast {
  animation: float 4s ease-in-out infinite reverse;
}

@keyframes float {
  0% { transform: translateY(0px); }
  50% { transform: translateY(-12px); }
  100% { transform: translateY(0px); }
}
</style>