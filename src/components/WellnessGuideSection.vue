<template>
  <section class="py-24 bg-[#fffafb] overflow-hidden">
    <div class="max-w-7xl mx-auto px-6">
      
      <div class="text-center max-w-3xl mx-auto mb-16 animate-on-scroll">
        <h2 class="text-4xl md:text-5xl font-extrabold text-gray-900 tracking-tight">
          Your Body’s <span class="text-rose-500">Instruction Manual</span>
        </h2>
        <p class="text-gray-600 text-lg mt-4 font-medium">
          Evidence-based guidance to help you navigate every shift, cramp, and craving.
        </p>
      </div>

      <div class="flex flex-wrap justify-center gap-4 mb-12 relative z-10">
        <button 
          v-for="tab in tabs" :key="tab.id"
          @click="activeTab = tab.id"
          class="px-8 py-3 rounded-2xl font-bold transition-all duration-300 flex items-center gap-2 shadow-sm"
          :class="activeTab === tab.id ? 'bg-rose-600 text-white scale-105 shadow-rose-200' : 'bg-white text-gray-500 hover:bg-rose-50'"
        >
          <span>{{ tab.icon }}</span> {{ tab.label }}
        </button>
      </div>

    <transition name="fade-slide" mode="out-in">
      <div :key="activeTab" class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        
        <div class="lg:col-span-7 bg-white rounded-[2.5rem] p-8 md:p-12 shadow-sm border border-rose-100/50 relative overflow-hidden group">
          <div class="relative z-10">
            
            <div class="flex flex-col md:flex-row gap-10 items-center mb-10 pb-8 border-b border-gray-100">
              <div class="flex-1">
                <h3 class="text-3xl font-bold text-gray-900 mb-6">{{ currentContent.title }}</h3>
                <p class="text-gray-600 leading-relaxed text-lg">{{ currentContent.description }}</p>
              </div>
              
              <div class="w-full md:w-2/5 flex-shrink-0 relative aspect-[4/5] rounded-3xl overflow-hidden shadow-inner group">
                <img 
                  :src="currentContent.image" 
                  :alt="currentContent.title" 
                  class="w-full h-full object-cover transition-transform duration-700 ease-out group-hover:scale-105"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/20 to-transparent"></div>
                <div class="absolute bottom-3 left-3 bg-white/70 backdrop-blur-sm px-3 py-1 rounded-full border border-white/50 shadow-sm flex items-center gap-2">
                  <span class="text-xl">{{ currentContent.icon }}</span>
                  <span class="text-xs font-bold text-gray-900 uppercase tracking-wider">{{ activeTabLabel }}</span>
                </div>
              </div>
            </div>
            
            <div class="space-y-4">
              <div v-for="(tip, i) in currentContent.mainTips" :key="i" class="flex gap-4 p-4 bg-gray-50 rounded-2xl border border-gray-100 hover:border-rose-200 transition-colors duration-300">
                <span class="text-2xl flex-shrink-0 mt-1">{{ tip.icon }}</span>
                <div>
                  <h5 class="font-bold text-gray-900">{{ tip.head }}</h5>
                  <p class="text-sm text-gray-500">{{ tip.body }}</p>
                </div>
              </div>
            </div>
          </div>

          <div class="absolute -right-10 -bottom-10 text-[15rem] opacity-[0.03] pointer-events-none select-none transition-transform duration-500 group-hover:scale-110 group-hover:text-rose-500">
            {{ currentContent.icon }}
          </div>
        </div>

        <div class="lg:col-span-5 space-y-6">
          
          <div class="bg-emerald-50/50 rounded-3xl p-8 border border-emerald-100 hover:shadow-md transition-shadow duration-300">
            <h4 class="text-emerald-900 font-bold flex items-center gap-2 mb-4">
              <span class="p-1 bg-emerald-500 rounded-full text-white text-[10px]">✓</span> 
              The "Do" List
            </h4>
            <ul class="space-y-3">
              <li v-for="item in currentContent.dos" :key="item" class="text-emerald-800 text-sm flex items-center gap-2 font-medium">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span> {{ item }}
              </li>
            </ul>
          </div>

          <div class="bg-rose-50/50 rounded-3xl p-8 border border-rose-100 hover:shadow-md transition-shadow duration-300">
            <h4 class="text-rose-900 font-bold flex items-center gap-2 mb-4">
              <span class="p-1 bg-rose-500 rounded-full text-white text-[10px]">✕</span> 
              The "Don't" List
            </h4>
            <ul class="space-y-3">
              <li v-for="item in currentContent.donts" :key="item" class="text-rose-800 text-sm flex items-center gap-2 font-medium">
                <span class="w-1.5 h-1.5 rounded-full bg-rose-400"></span> {{ item }}
              </li>
            </ul>
          </div>

          <div class="p-6 bg-indigo-900 rounded-3xl text-white shadow-xl relative overflow-hidden group hover:bg-indigo-950 transition-colors duration-300">
             <div class="relative z-10">
               <p class="text-xs font-black uppercase tracking-widest text-indigo-300 mb-2">Research Insight</p>
               <p class="text-sm leading-relaxed italic">"{{ currentContent.research }}"</p>
             </div>
             <span class="absolute -right-4 -bottom-4 text-7xl opacity-10 group-hover:scale-110 transition-transform duration-500">🔬</span>
          </div>

        </div>

      </div>
    </transition>

    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue';

const activeTab = ref('cramps');

const tabs = [
  { id: 'cramps', label: 'Cramp SOS', icon: '⚡' },
  { id: 'nutrition', label: 'Cycle Kitchen', icon: '🥑' },
  { id: 'delayed', label: 'Delayed Periods', icon: '⏳' }
];

const activeTabLabel = computed(() => tabs.find(t => t.id === activeTab.value)?.label);

const content = {
  cramps: {
    title: 'Managing Menstrual Pain',
    description: 'Cramps (Dysmenorrhea) are caused by prostaglandins—chemicals that make your uterus contract. Here is how to fight back effectively.',
    icon: '⚡',
    // Generated image: Woman in comfortable knitwear resting with a hot water bottle, warm lighting.
    image: 'https://i.pinimg.com/1200x/c8/59/f1/c859f1092ceb79d2dce22e0a2c83d762.jpg',
    mainTips: [
      { icon: '🔥', head: 'Heat Therapy', body: 'A heating pad at 40°C (104°F) is as effective as ibuprofen for relaxing uterine muscles.' },
      { icon: '🍵', head: 'Anti-Inflammatory Tea', body: 'Ginger and turmeric tea significantly reduce prostaglandin levels.' },
      { icon: '🧘‍♀️', head: 'The "Child\'s Pose"', body: 'Light yoga stretches the lower back and pelvic floor to release tension.' }
    ],
    dos: ['Magnesium-rich foods (Dark chocolate!)', 'Warm baths with Epsom salts', 'Omega-3 fatty acids (Salmon, walnuts)', 'Hydration (2L+ water)'],
    donts: ['Excessive salt (increases bloating)', 'Ice-cold drinks (can constrict flow)', 'High stress (amplifies pain perception)', 'Very tight clothing'],
    research: 'Studies show that Magnesium supplementation can reduce the severity of menstrual cramps over 3 cycles.'
  },
  nutrition: {
    title: 'Eat for Your Phase',
    description: 'Your metabolism shifts throughout the month. Adjusting your fuel can eliminate brain fog and stabilize energy levels.',
    icon: '🥑',
    // Generated image: Flatlay of vibrant healthy food: avocado, salmon, leafy greens, berries.
    image: 'https://images.unsplash.com/photo-1522204523234-8729aa6e3d5f?q=80&w=600&auto=format&fit=crop',
    mainTips: [
      { icon: '🥦', head: 'Cruciferous Power', body: 'Broccoli and cauliflower help the liver detoxify excess estrogen during ovulation.' },
      { icon: '🥩', head: 'Iron Replenishment', body: 'During your period, pair iron (spinach/meat) with Vitamin C to double absorption.' },
      { icon: '🥔', head: 'Complex Carbs', body: 'Sweet potatoes help stabilize blood sugar and prevent Luteal phase mood crashes.' }
    ],
    dos: ['Fermented foods for gut health', 'High-fiber seeds (Flax/Chia)', 'Healthy fats (Avocado/Olive oil)', 'Vitamin B6 for PMS support'],
    donts: ['Refined sugar (causes insulin spikes)', 'Excess caffeine (increases anxiety/tremors)', 'Alcohol (dehydrates and disrupts sleep)', 'Processed snacks'],
    research: 'Flaxseeds contain lignans that help balance estrogen levels, potentially reducing breast tenderness.'
  },
  delayed: {
    title: 'Why is it Delayed?',
    description: 'A late period isn\'t always a cause for panic, but it is your body trying to tell you something about your environment.',
    icon: '⏳',
    // Generated image: Thoughtful woman looking out a window, writing in a journal, calm setting.
    image: 'https://images.unsplash.com/photo-1522204523234-8729aa6e3d5f?q=80&w=600&auto=format&fit=crop',
    mainTips: [
      { icon: '📉', head: 'The Cortisol Link', body: 'High stress triggers cortisol, which can "shut down" ovulation to protect your body.' },
      { icon: '🥗', head: 'Nutrient Deficiencies', body: 'Low calorie intake or lack of healthy fats can halt the production of sex hormones.' },
      { icon: '💤', head: 'Sleep Disruption', body: 'Melatonin and your cycle are linked. Shift work or travel can delay your start date.' }
    ],
    dos: ['Prioritize 8 hours of sleep', 'Lower-intensity movement', 'Ashwagandha or adaptogens (with advice)', 'Consult a doctor after 3 missed months'],
    donts: ['Overtraining (Athletic Amenorrhea)', 'Crash dieting', 'Ignoring persistent spotting', 'Panic (Stress further delays it!)'],
    research: 'The "Hypothalamic-Pituitary-Ovarian" axis is highly sensitive to stress; even one week of high pressure can delay ovulation.'
  }
};

const currentContent = computed(() => content[activeTab.value]);
</script>

<style scoped>
.fade-slide-enter-active, .fade-slide-leave-active {
  transition: all 0.4s ease;
}
.fade-slide-enter-from {
  opacity: 0;
  transform: translateX(30px);
}
.fade-slide-leave-to {
  opacity: 0;
  transform: translateX(-30px);
}

.fade-in {
  animation: fadeIn 1s ease forwards;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Specific styling for the image container to ensure aspect ratio on mobile */
@media (max-width: 767px) {
  .lg\:col-span-7 .flex-col .aspect-\[4\/5\] {
    aspect-ratio: 16/9; /* Wider on mobile to save vertical space */
    width: 100%;
  }
}
</style>