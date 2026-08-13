<template>
  <section class="py-12 md:py-24 bg-white overflow-hidden relative">
    
    <div ref="cinemaStage" class="max-w-7xl mx-auto px-4 sm:px-6">
      
      <div 
        class="relative h-[550px] sm:h-[650px] lg:h-[750px] w-full rounded-[2.5rem] md:rounded-[3.5rem] overflow-hidden shadow-[0_40px_80px_-15px_rgba(0,0,0,0.3)] bg-black border-4 md:border-[12px] border-white group"
        @click="checkAndResumeNarrator" 
        :class="autoplayBlockedByBrowser && isCurrentlyVisible ? 'cursor-pointer' : ''"
      >
        
        <div class="absolute inset-0 z-30 pointer-events-none opacity-25 mix-blend-soft-light film-grain"></div>
        <div class="absolute inset-0 z-20 pointer-events-none shadow-[inset_0_0_150px_rgba(0,0,0,0.9)]"></div>

        <div class="absolute inset-0 z-0">
          <transition-group name="cinema-crossfade">
            <div 
              v-for="(scene, index) in scenes" 
              :key="scene.image"
              v-show="activeScene === index"
              class="absolute inset-0"
            >
              <img 
                :src="scene.image" 
                class="w-full h-full object-cover animate-slow-zoom brightness-[0.7] md:brightness-90"
                alt="Cinematic Experience"
              />
              <div 
                class="absolute inset-0 opacity-40 transition-colors duration-1000"
                :style="{ backgroundColor: scene.tint }"
              ></div>
            </div>
          </transition-group>
          <div class="absolute inset-0 bg-gradient-to-t from-black via-black/20 to-transparent z-10"></div>
        </div>

        <transition name="fade-fast">
          <div v-if="autoplayBlockedByBrowser && isCurrentlyVisible" class="absolute inset-0 z-[100] bg-black/70 backdrop-blur-md flex flex-col items-center justify-center space-y-6 text-center px-6">
            <div class="w-20 h-20 bg-rose-500 rounded-full flex items-center justify-center animate-bounce shadow-xl shadow-rose-500/40">
               <span class="text-4xl text-white">🔊</span>
            </div>
            <div class="space-y-2">
              <h4 class="text-2xl md:text-4xl font-black text-white tracking-tighter">Experience with Sound</h4>
              <p class="text-rose-100/80 text-sm md:text-lg">Tap anywhere to start your guided journey</p>
            </div>
            <button class="bg-white text-gray-900 px-10 py-3 rounded-full font-black uppercase tracking-widest text-xs shadow-white/20 shadow-lg">
               Begin Story
            </button>
          </div>
        </transition>

        <div class="absolute top-6 right-6 md:top-12 md:right-12 z-40 transition-opacity" :class="isMuted ? 'opacity-30' : 'opacity-100'">
           <div class="flex items-center gap-3 bg-black/40 backdrop-blur-xl px-5 py-2.5 rounded-full border border-white/10">
              <div class="flex items-end gap-1 h-4 w-6">
                <div v-for="i in 5" :key="i" 
                  class="w-1 bg-rose-500 rounded-full transition-all duration-300"
                  :class="isNarratorSpeaking && !isMuted ? 'animate-sound-bar' : 'h-1'"
                  :style="{ animationDelay: `${i * 0.1}s` }"
                ></div>
              </div>
              <span class="text-[10px] text-white font-black uppercase tracking-widest opacity-80">
                {{ isNarratorSpeaking ? 'Narrating' : 'Standby' }}
              </span>
           </div>
        </div>

        <div class="relative z-40 h-full flex flex-col justify-end p-8 sm:p-16 md:p-24 pb-20 sm:pb-32 max-w-6xl">
          <transition name="cinema-text" mode="out-in">
            <div :key="activeScene" class="space-y-6">
              <h2 class="text-4xl sm:text-7xl lg:text-9xl font-black text-white leading-[0.85] tracking-tighter drop-shadow-2xl">
                {{ scenes[activeScene].title }}<br/>
                <span :style="{ color: scenes[activeScene].color }" class="italic transition-colors duration-1000">
                  {{ scenes[activeScene].subtitle }}
                </span>
              </h2>

              <p class="text-gray-200 text-base sm:text-xl lg:text-3xl font-medium leading-relaxed max-w-3xl drop-shadow-xl">
                {{ scenes[activeScene].body }}
              </p>
            </div>
          </transition>

          <transition name="fade-in">
            <div v-if="activeScene === scenes.length - 1" class="mt-8 md:mt-14 animate-fade-in-up">
              <button 
                @click="$emit('open-modal')"
                class="group relative bg-white text-gray-900 px-10 py-4 md:px-14 md:py-6 rounded-2xl font-black text-xs md:text-base uppercase tracking-widest shadow-[0_20px_50px_rgba(255,255,255,0.2)] transition-all duration-500 hover:bg-rose-600 hover:text-white hover:scale-105 active:scale-95"
              >
                Join AuraTrack Today
              </button>
            </div>
          </transition>
        </div>

        <div class="absolute bottom-0 left-0 w-full h-2 md:h-3 bg-white/10 flex z-50">
          <div v-for="(scene, index) in scenes" :key="index" class="h-full relative flex-1 border-r border-black/20 overflow-hidden">
             <div class="h-full transition-all linear"
                  :style="{ 
                    backgroundColor: scenes[index].color,
                    width: activeScene === index ? progress + '%' : (activeScene > index ? '100%' : '0%'),
                    transitionDuration: activeScene === index ? `${updateInterval}ms` : '0ms'
                  }">
             </div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

const emit = defineEmits(['open-modal']);

// --- STATE ---
const cinemaStage = ref(null);
const activeScene = ref(0);
const progress = ref(0);
const isCurrentlyVisible = ref(false);
const autoplayBlockedByBrowser = ref(false);
const isNarratorSpeaking = ref(false);
const isMuted = ref(false);

let scrollObserver = null;
let progressTimer = null;
let utterance = null;

// --- SCENES & CONTENT CONNECTIONS ---
const scenes = [
  {
    title: "Sync With",
    subtitle: "Your Biology",
    body: "Listen to the quiet signals. Understand how your internal seasons dictate your sleep, energy, and mood.",
    image: "https://images.unsplash.com/photo-1544367567-0f2fcb009e0b?q=80&w=1200&auto=format&fit=crop", // Yoga/Peaceful
    tint: "#f43f5e",
    color: "#fb7185",
    narration: "Sync with your biology. Listen to the quiet signals. Understand how your internal seasons dictate your sleep, energy, and mood.",
    estimateTime: 8500
  },
  {
    title: "Harness Your",
    subtitle: "Power Phase",
    body: "When hormones peak, so does your focus. Master the art of using your highest energy for your biggest ambitions.",
    image: "https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?q=80&w=1200&auto=format&fit=crop", // Vibrant/Active
    tint: "#f97316",
    color: "#fb923c",
    narration: "Harness your power phase. When your hormones peak, so does your focus. Master the art of using your highest energy for your biggest ambitions.",
    estimateTime: 10000
  },
  {
    title: "Take Guided",
    subtitle: "Control",
    body: "No more guessing about your health status. Get clear, science-backed guidance through every single day of your month.",
    image: "https://images.unsplash.com/photo-1516534775068-ba3e7458af70?q=80&w=1200&auto=format&fit=crop", // Journaling/Tech
    tint: "#6366f1",
    color: "#818cf8",
    narration: "Take guided control. No more guessing about your health status. Get clear, science backed guidance through every single day of your month. Start your journey with AuraTrack today.",
    estimateTime: 11500
  }
];

const updateInterval = 50;
const progressStep = computed(() => (updateInterval / scenes[activeScene.value].estimateTime) * 100);

// --- NARRATOR ENGINE ---
const playCurrentSceneNarration = () => {
  window.speechSynthesis.cancel();
  isNarratorSpeaking.value = false;

  if (isMuted.value || autoplayBlockedByBrowser.value || !isCurrentlyVisible.value) return;

  const narrationText = scenes[activeScene.value].narration;
  utterance = new SpeechSynthesisUtterance(narrationText);
  
  const voices = window.speechSynthesis.getVoices();
  utterance.voice = voices.find(v => v.lang.includes('en-US') && v.name.includes('Google')) || voices[0];
  utterance.rate = 0.88; // Slightly slower for cinematic feel
  utterance.pitch = 1.02;

  utterance.onstart = () => { isNarratorSpeaking.value = true; };
  utterance.onend = () => { 
    isNarratorSpeaking.value = false;
    setTimeout(() => goToNextScene(), 500); // Small pause between scenes
  };
  
  try {
    window.speechSynthesis.speak(utterance);
    autoplayBlockedByBrowser.value = false; 
  } catch (error) {
    autoplayBlockedByBrowser.value = true;
  }
};

const checkAndResumeNarrator = () => {
  autoplayBlockedByBrowser.value = false;
  window.speechSynthesis.getVoices(); 
  playCurrentSceneNarration();
  startProgressTimer(); 
};

const goToNextScene = () => {
  if (!isCurrentlyVisible.value) return;
  progress.value = 0;
  clearInterval(progressTimer);
  activeScene.value = (activeScene.value + 1) % scenes.length;
  playCurrentSceneNarration(); 
  startProgressTimer(); 
};

const startProgressTimer = () => {
  clearInterval(progressTimer);
  progressTimer = setInterval(() => {
    if (progress.value < 100) {
      progress.value += progressStep.value;
    } else {
      clearInterval(progressTimer); 
    }
  }, updateInterval);
};

const stopAllRotationAndSpeech = () => {
  clearInterval(progressTimer);
  window.speechSynthesis.cancel();
  isNarratorSpeaking.value = false;
  progress.value = 0;
};

onMounted(() => {
  scrollObserver = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        isCurrentlyVisible.value = true;
        playCurrentSceneNarration();
        startProgressTimer(); 
      } else {
        isCurrentlyVisible.value = false;
        stopAllRotationAndSpeech();
      }
    });
  }, { threshold: 0.15 });

  scrollObserver.observe(cinemaStage.value);
  window.speechSynthesis.getVoices();
});

onUnmounted(() => {
  if (scrollObserver) scrollObserver.unobserve(cinemaStage.value);
  stopAllRotationAndSpeech();
});
</script>

<style scoped>
/* Cinema Grain Effect */
.film-grain {
  background-image: url("https://www.transparenttextures.com/patterns/stardust.png");
}

/* Perfect Crossfade for Images */
.cinema-crossfade-enter-active, .cinema-crossfade-leave-active {
  transition: opacity 2s ease-in-out;
}
.cinema-crossfade-enter-from, .cinema-crossfade-leave-to {
  opacity: 0;
}

/* Cinematic Text Reveal */
.cinema-text-enter-active, .cinema-text-leave-active {
  transition: all 1.2s cubic-bezier(0.16, 1, 0.3, 1);
}
.cinema-text-enter-from {
  opacity: 0;
  transform: translateY(40px) scale(0.98);
}
.cinema-text-leave-to {
  opacity: 0;
  transform: translateY(-40px);
}

/* Parallax Slow Zoom */
@keyframes slowZoom {
  from { transform: scale(1); }
  to { transform: scale(1.12); }
}
.animate-slow-zoom {
  animation: slowZoom 12s linear infinite alternate;
}

/* Audio Bars */
@keyframes voice-bar {
  0%, 100% { height: 4px; }
  50% { height: 18px; }
}
.animate-sound-bar {
  animation: voice-bar 0.5s ease-in-out infinite;
}

.linear { transition-timing-function: linear; }

@media (max-width: 640px) {
  h2 { font-size: 3.5rem !important; }
}
</style>