<template>
  <div class="space-y-8 animate-fade-in-up pb-10">
    
    <div 
      class="rounded-3xl p-8 shadow-sm border transition-all duration-500 relative overflow-hidden group"
      :class="currentPhaseData.bgClass"
    >
      <div class="absolute -right-10 -top-10 text-9xl opacity-5 transform group-hover:scale-110 transition-transform duration-700 pointer-events-none">
        {{ currentPhaseData.icon }}
      </div>
      
      <div class="flex items-center gap-3 mb-6 relative z-10">
        <div class="w-12 h-12 bg-white/80 backdrop-blur-sm rounded-2xl flex items-center justify-center shadow-sm text-2xl">
          {{ currentPhaseData.icon }}
        </div>
        <div>
          <h2 class="text-xs font-bold uppercase tracking-widest" :class="currentPhaseData.textAccent">Current Phase</h2>
          <h3 class="text-3xl font-extrabold text-gray-900">{{ currentPhaseData.name }}</h3>
        </div>
      </div>

      <p class="text-gray-800 text-lg leading-relaxed mb-8 max-w-3xl relative z-10">
        {{ currentPhaseData.description }}
      </p>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 relative z-10">
        <div class="bg-white/60 backdrop-blur-md rounded-2xl p-5 border border-white/50 shadow-sm hover:bg-white/80 transition">
          <h4 class="font-bold text-gray-900 mb-2 flex items-center gap-2">🥑 Nutrition</h4>
          <p class="text-sm text-gray-700">{{ currentPhaseData.nutrition }}</p>
        </div>
        <div class="bg-white/60 backdrop-blur-md rounded-2xl p-5 border border-white/50 shadow-sm hover:bg-white/80 transition">
          <h4 class="font-bold text-gray-900 mb-2 flex items-center gap-2">🏃‍♀️ Fitness</h4>
          <p class="text-sm text-gray-700">{{ currentPhaseData.fitness }}</p>
        </div>
        <div class="bg-white/60 backdrop-blur-md rounded-2xl p-5 border border-white/50 shadow-sm hover:bg-white/80 transition">
          <h4 class="font-bold text-gray-900 mb-2 flex items-center gap-2">🧠 Mood</h4>
          <p class="text-sm text-gray-700">{{ currentPhaseData.mood }}</p>
        </div>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
      
      <div class="bg-white rounded-3xl p-6 sm:p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
        <h3 class="text-xl font-bold text-gray-900 mb-1">Your Cycle Trends</h3>
        <p class="text-gray-500 text-sm mb-6">Based on your logs from the past 3 months</p>
        
        <div class="space-y-4">
          <div>
            <div class="flex justify-between text-sm font-semibold mb-1">
              <span class="text-gray-700">Cramps</span>
              <span class="text-rose-600">80%</span>
            </div>
            <div class="w-full h-2.5 bg-gray-100 rounded-full overflow-hidden">
              <div class="h-full bg-rose-400 rounded-full w-[80%]"></div>
            </div>
            <p class="text-xs text-gray-500 mt-1">Usually peaks on Day 1-2</p>
          </div>

          <div>
            <div class="flex justify-between text-sm font-semibold mb-1">
              <span class="text-gray-700">Bloating</span>
              <span class="text-orange-500">65%</span>
            </div>
            <div class="w-full h-2.5 bg-gray-100 rounded-full overflow-hidden">
              <div class="h-full bg-orange-400 rounded-full w-[65%]"></div>
            </div>
            <p class="text-xs text-gray-500 mt-1">Usually peaks during late Luteal phase</p>
          </div>
          
          <div>
            <div class="flex justify-between text-sm font-semibold mb-1">
              <span class="text-gray-700">High Energy</span>
              <span class="text-indigo-500">45%</span>
            </div>
            <div class="w-full h-2.5 bg-gray-100 rounded-full overflow-hidden">
              <div class="h-full bg-indigo-400 rounded-full w-[45%]"></div>
            </div>
            <p class="text-xs text-gray-500 mt-1">Usually peaks during Ovulation</p>
          </div>
        </div>
      </div>

      <div class="bg-gray-900 rounded-3xl p-6 sm:p-8 shadow-md border border-gray-800 text-white">
        <h3 class="text-xl font-bold mb-1">The 4 Cycle Phases</h3>
        <p class="text-gray-400 text-sm mb-6">A quick guide to your biological rhythm.</p>
        
        <div class="space-y-4">
          <details class="group bg-gray-800 rounded-2xl border border-gray-700">
            <summary class="flex justify-between items-center font-medium cursor-pointer list-none p-4">
              <span class="flex items-center gap-3"><span class="w-2 h-2 rounded-full bg-rose-500"></span> Menstrual</span>
              <span class="transition group-open:rotate-180">↓</span>
            </summary>
            <div class="text-gray-400 text-sm px-4 pb-4 leading-relaxed">
              Days 1-5. Your uterine lining sheds. Hormones are at their lowest point. Rest, reflect, and eat iron-rich foods.
            </div>
          </details>

          <details class="group bg-gray-800 rounded-2xl border border-gray-700">
            <summary class="flex justify-between items-center font-medium cursor-pointer list-none p-4">
              <span class="flex items-center gap-3"><span class="w-2 h-2 rounded-full bg-orange-400"></span> Follicular</span>
              <span class="transition group-open:rotate-180">↓</span>
            </summary>
            <div class="text-gray-400 text-sm px-4 pb-4 leading-relaxed">
              Days 6-13. Estrogen rises. Energy returns, brain function sharpens. Great time for planning, cardio, and being social.
            </div>
          </details>

          <details class="group bg-gray-800 rounded-2xl border border-gray-700">
            <summary class="flex justify-between items-center font-medium cursor-pointer list-none p-4">
              <span class="flex items-center gap-3"><span class="w-2 h-2 rounded-full bg-indigo-500"></span> Ovulation</span>
              <span class="transition group-open:rotate-180">↓</span>
            </summary>
            <div class="text-gray-400 text-sm px-4 pb-4 leading-relaxed">
              Day 14. An egg is released. Peak estrogen and testosterone. You may feel your most confident and energetic.
            </div>
          </details>

          <details class="group bg-gray-800 rounded-2xl border border-gray-700">
            <summary class="flex justify-between items-center font-medium cursor-pointer list-none p-4">
              <span class="flex items-center gap-3"><span class="w-2 h-2 rounded-full bg-teal-400"></span> Luteal</span>
              <span class="transition group-open:rotate-180">↓</span>
            </summary>
            <div class="text-gray-400 text-sm px-4 pb-4 leading-relaxed">
              Days 15-28. Progesterone rises to prepare the body for potential pregnancy. Energy naturally drops. Focus on strength training, yoga, and self-care.
            </div>
          </details>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { inject, computed } from 'vue';

const cycleData = inject('cycleData');

// 1. Logic to figure out which phase they are in right now
const currentPhaseName = computed(() => {
  const day = cycleData.selectedDate;
  const start = cycleData.cycleStartDay;
  const pLen = cycleData.periodLength;
  const ovulation = (start + cycleData.cycleLength) - 14;
  
  let wrappedOvu = ovulation > 30 ? ovulation - 30 : ovulation;

  if (day >= start && day < start + pLen) return 'Menstrual';
  if (day === wrappedOvu) return 'Ovulation';
  if (day > start + pLen && day < wrappedOvu) return 'Follicular';
  return 'Luteal';
});

// 2. The Content Library: The UI changes entirely based on the phase!
const phaseContent = {
  'Menstrual': {
    name: 'Menstrual Phase',
    icon: '🩸',
    bgClass: 'bg-gradient-to-br from-rose-50 to-red-100 border-rose-200',
    textAccent: 'text-rose-600',
    description: 'Your hormones are currently at their lowest point as your body sheds its uterine lining. It is completely normal to feel fatigued or withdrawn right now. Give yourself permission to rest and retreat.',
    nutrition: 'Focus on warm, comforting foods. Replenish your iron with dark leafy greens, red meat, or lentils. Hydration is key to fighting cramps.',
    fitness: 'Keep it gentle. Light walking, stretching, or restorative yoga are perfect. Don\'t push for personal records today.',
    mood: 'Your brain connection between hemispheres is strong right now. It is a great time for journaling, evaluation, and trusting your intuition.'
  },
  'Follicular': {
    name: 'Follicular Phase',
    icon: '🌱',
    bgClass: 'bg-gradient-to-br from-orange-50 to-amber-100 border-orange-200',
    textAccent: 'text-orange-600',
    description: 'Estrogen is on the rise! Think of this as the "Spring" of your cycle. Your energy, creativity, and mental sharpness are all starting to bounce back.',
    nutrition: 'Support your rising energy with fresh, vibrant foods. Lean proteins, fermented foods (kimchi, kombucha), and lots of colorful veggies.',
    fitness: 'Your stamina is returning. It\'s a great time to mix in cardio, try a new workout class, or go for a run.',
    mood: 'You might feel more outgoing, optimistic, and ready to tackle complex problems. Perfect time to plan new projects or learn something new.'
  },
  'Ovulation': {
    name: 'Ovulation Phase',
    icon: '✨',
    bgClass: 'bg-gradient-to-br from-indigo-50 to-purple-100 border-indigo-200',
    textAccent: 'text-indigo-600',
    description: 'Estrogen and testosterone are at their absolute peak! You are likely feeling your most energetic, confident, and social. Note: You are highly fertile during this brief window.',
    nutrition: 'Help your liver process the high levels of estrogen by eating cruciferous vegetables (broccoli, kale, Brussels sprouts) and high-fiber foods.',
    fitness: 'You have peak physical energy. This is the time for high-intensity interval training (HIIT), heavy lifting, or challenging endurance workouts.',
    mood: 'Your communication skills are at their best. Schedule important meetings, public speaking, or dates. You are naturally magnetic right now.'
  },
  'Luteal': {
    name: 'Luteal Phase',
    icon: '☁️',
    bgClass: 'bg-gradient-to-br from-teal-50 to-emerald-100 border-teal-200',
    textAccent: 'text-teal-600',
    description: 'Progesterone is taking over, which has a natural sedating effect on the brain. You are winding down. As estrogen drops, you might experience PMS symptoms like bloating or mood dips.',
    nutrition: 'Cravings are normal! Focus on complex carbs (sweet potatoes, brown rice) to stabilize blood sugar, and magnesium-rich foods (dark chocolate!) to help with PMS.',
    fitness: 'Scale back the intensity. Switch to strength training, Pilates, or long walks. Sweating helps reduce bloating.',
    mood: 'You might feel more inward-focused and detail-oriented. It\'s a great time to wrap up tasks, organize, and prioritize self-care over socializing.'
  }
};

// 3. Bind the correct content to the UI
const currentPhaseData = computed(() => phaseContent[currentPhaseName.value]);

</script>

<style scoped>
.animate-fade-in-up {
  animation: fadeInUp 0.6s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(15px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Custom styling for the <details> accordion to make it look smooth */
details > summary {
  list-style: none;
}
details > summary::-webkit-details-marker {
  display: none;
}
</style>