<template>
  <section id="home" class="relative min-h-screen flex items-center justify-center">
    
    <div class="absolute inset-0 z-0">
      <img 
        src="https://images.unsplash.com/photo-1506126613408-eca07ce68773?auto=format&fit=crop&q=80&w=2000" 
        alt="Wellness Background" 
        class="w-full h-full object-cover"
      />
      <div class="absolute inset-0 bg-rose-900/40 mix-blend-multiply"></div>
    </div>

    <div class="relative z-10 text-center px-4 max-w-3xl mx-auto">
      <h1 class="text-4xl md:text-6xl font-bold text-white mb-6 leading-tight">
        Understand Your Body's Natural Rhythm
      </h1>
      <p class="text-lg md:text-xl text-rose-50 mb-8 font-light">
        A simple, private, and intuitive menstrual cycle tracker designed to help you monitor your periods, predict ovulation, and stay in tune with your health.
      </p>
      <button 
       @click="$emit('open-modal')"
        class="bg-rose-500 hover:bg-rose-600 text-white font-semibold py-3 px-8 rounded-full shadow-lg transition transform hover:-translate-y-1"
      >
        Start Tracking Free
      </button>
    </div>
    
  </section>
</template>

<script setup>
// Define the emit so the component knows what it's sending to the parent
defineEmits(['open-modal']);
</script>