<template>
  <nav 
    class="fixed top-0 w-full z-50 px-6 transition-all duration-300"
    :class="isScrolled ? 'bg-rose-900/90 backdrop-blur-md shadow-lg py-3 text-white' : 'bg-transparent py-4 text-white'"
  >
    <div class="flex justify-between items-center">
      <router-link to="/" class="text-2xl font-bold tracking-wider cursor-pointer" @click="reloadPage">
        AuraTrack
      </router-link>
      
      <div class="hidden md:flex space-x-6 items-center text-sm font-medium">
         <a href="#home" class="hover:text-rose-200 transition">Home</a>

        <a href="#features" class="hover:text-rose-200 transition">Features</a>
        <button 
          @click="isLoginModalOpen = true" 
          class="bg-white text-rose-600 px-4 py-2 rounded-full hover:bg-rose-50 transition shadow-sm cursor-pointer"
        >
          Login
        </button>
      </div>

      <button 
        @click="isMobileMenuOpen = !isMobileMenuOpen" 
        class="md:hidden block focus:outline-none z-50 relative"
      >
        <svg class="w-8 h-8 text-white transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path v-if="!isMobileMenuOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
          <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
        </svg>
      </button>
    </div>

    <transition 
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="transform -translate-y-4 opacity-0"
      enter-to-class="transform translate-y-0 opacity-100"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="transform translate-y-0 opacity-100"
      leave-to-class="transform -translate-y-4 opacity-0"
    >
      <div 
        v-show="isMobileMenuOpen" 
        class="md:hidden absolute top-full left-0 w-full bg-rose-700/95 backdrop-blur-md shadow-xl py-6 flex flex-col items-center space-y-6 border-t border-rose-500/50"
      >
        <router-link to="/" @click="reloadPage" class="text-lg font-medium hover:text-rose-200 transition">Home</router-link>
        <router-link :to="{ hash: '#features' }" @click="isMobileMenuOpen = false" class="text-lg font-medium hover:text-rose-200 transition">Features</router-link>
        
        <button 
          @click="openMobileLogin" 
          class="bg-white text-rose-600 px-8 py-3 rounded-full hover:bg-rose-50 transition shadow-md font-medium cursor-pointer"
        >
          Login
        </button>
      </div>
    </transition>
  </nav>

  <LoginModal 
    :is-open="isLoginModalOpen" 
    @close="isLoginModalOpen = false" 
  />
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import LoginModal from './LoginModal.vue';

// State management
const isMobileMenuOpen = ref(false);
const isLoginModalOpen = ref(false);
const isScrolled = ref(false);

// Function to track scrolling
const handleScroll = () => {
  isScrolled.value = window.scrollY > 50;
};

// Add and remove scroll listeners
onMounted(() => {
  window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});

// Function to reload the page when "Home" is clicked
const reloadPage = () => {
  window.location.reload();
};

// Function to smoothly close the mobile menu and open the modal
const openMobileLogin = () => {
  isMobileMenuOpen.value = false;
  setTimeout(() => {
    isLoginModalOpen.value = true;
  }, 200);
};
</script>