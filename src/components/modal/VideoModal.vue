<template>
  <Teleport to="body">
    <transition name="video-fade">
      <div v-if="isOpen" class="fixed inset-0 z-[200] flex items-center justify-center bg-black/90 backdrop-blur-md p-4 sm:p-10">
        
        <button @click="$emit('close')" class="absolute top-6 right-6 text-white/70 hover:text-white z-50 p-2">
          <svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
          </svg>
        </button>

        <div class="w-full max-w-5xl aspect-video bg-black rounded-3xl overflow-hidden shadow-2xl relative">
          <iframe 
            class="w-full h-full"
            src="https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=1" 
            title="AuraTrack Experience"
            frameborder="0"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen
          ></iframe>
        </div>
      </div>
    </transition>
  </Teleport>
</template>

<script setup>
defineProps({ isOpen: Boolean });
defineEmits(['close']);
</script>

<style scoped>
.video-fade-enter-active, .video-fade-leave-active { transition: all 0.5s ease; }
.video-fade-enter-from, .video-fade-leave-to { opacity: 0; transform: scale(1.1); }
</style>