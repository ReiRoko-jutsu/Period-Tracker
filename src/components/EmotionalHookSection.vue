<template>
  <section class="py-24 bg-gray-50 overflow-hidden">
    <div class="max-w-7xl mx-auto px-6">
      <div class="relative rounded-[3rem] overflow-hidden bg-rose-900 aspect-[16/9] md:aspect-[21/9] shadow-2xl group cursor-pointer" @click="$emit('play')">
        
        <img 
          src="https://images.unsplash.com/photo-1516589091380-5d8e87df6999?q=80&w=2000&auto=format&fit=crop" 
          class="w-full h-full object-cover opacity-60 transition-transform duration-1000 group-hover:scale-105"
          alt="Emotional support"
        />

        <div class="absolute inset-0 flex flex-col items-center justify-center text-center p-8">
          <div class="w-20 h-20 md:w-28 md:h-28 bg-white/20 backdrop-blur-md rounded-full flex items-center justify-center border border-white/30 group-hover:bg-rose-500 group-hover:scale-110 transition-all duration-500 mb-6">
            <svg class="w-8 h-8 md:w-12 md:h-12 text-white fill-current" viewBox="0 0 24 24">
              <path d="M8 5v14l11-7z"></path>
            </svg>
          </div>
          
          <h2 class="text-3xl md:text-5xl font-black text-white tracking-tighter max-w-2xl mb-4">
            Because some days are harder than others.
          </h2>
          <p class="text-rose-100/80 text-lg md:text-xl font-medium">
            See how AuraTrack guides you through the emotions of your cycle.
          </p>
        </div>

        <div class="absolute -bottom-10 -right-10 w-64 h-64 bg-rose-500 rounded-full blur-[100px] opacity-40"></div>
      </div>
    </div>
  </section>
</template>

<script setup>
defineEmits(['play']);
</script>