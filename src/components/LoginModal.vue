<template>
  <Teleport to="body">
    <transition name="modal">
      <div v-if="isOpen" class="fixed inset-0 z-[100] flex items-center justify-center px-4 sm:px-0">
        
        <div 
          class="absolute inset-0 bg-gray-900/40 backdrop-blur-sm"
          @click="closeModal"
        ></div>
        
        <div class="relative bg-white/95 backdrop-blur-xl w-full max-w-md rounded-[2rem] shadow-2xl border border-white/50 p-8 sm:p-10 overflow-hidden text-gray-800 transition-all duration-300">
          
          <div class="absolute top-0 right-0 w-32 h-32 bg-rose-100 rounded-full blur-3xl opacity-60 -mr-10 -mt-10 pointer-events-none"></div>
          <div class="absolute bottom-0 left-0 w-32 h-32 bg-indigo-100 rounded-full blur-3xl opacity-60 -ml-10 -mb-10 pointer-events-none"></div>

          <button 
            @click="closeModal" 
            class="absolute top-5 right-5 text-gray-400 hover:text-rose-500 transition-colors duration-200 focus:outline-none z-10 bg-gray-50 hover:bg-rose-50 rounded-full p-2"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
            </svg>
          </button>

          <div class="text-center mb-8 relative z-10">
            <h3 class="text-3xl font-extrabold text-gray-900 tracking-tight mb-2">
              {{ isSignUp ? 'Create an account' : 'Welcome back' }}
            </h3>
            <p class="text-gray-500 text-sm">
              {{ isSignUp ? 'Start tracking your natural rhythm today.' : 'Enter your details to access your insights.' }}
            </p>
          </div>

          <form @submit.prevent="handleLogin" class="space-y-5 relative z-10">
            
            <div v-if="isSignUp" class="animate-fade-in-down">
              <label class="block text-sm font-semibold text-gray-700 mb-1.5">First Name</label>
              <input 
                type="text" 
                class="w-full px-4 py-3 rounded-xl border border-gray-200 bg-gray-50/50 focus:bg-white focus:ring-2 focus:ring-rose-400 focus:border-rose-400 outline-none transition-all text-gray-900 placeholder-gray-400 shadow-sm" 
                placeholder="Jane" 
                :required="isSignUp"
              />
            </div>

            <div>
              <label class="block text-sm font-semibold text-gray-700 mb-1.5">Email address</label>
              <input 
                type="email" 
                class="w-full px-4 py-3 rounded-xl border border-gray-200 bg-gray-50/50 focus:bg-white focus:ring-2 focus:ring-rose-400 focus:border-rose-400 outline-none transition-all text-gray-900 placeholder-gray-400 shadow-sm" 
                placeholder="you@example.com" 
                required
              />
            </div>
            
            <div>
              <div class="flex justify-between items-center mb-1.5">
                <label class="block text-sm font-semibold text-gray-700">Password</label>
                <a v-if="!isSignUp" href="#" class="text-xs font-medium text-rose-600 hover:text-rose-500 transition">Forgot password?</a>
              </div>
              <input 
                type="password" 
                class="w-full px-4 py-3 rounded-xl border border-gray-200 bg-gray-50/50 focus:bg-white focus:ring-2 focus:ring-rose-400 focus:border-rose-400 outline-none transition-all text-gray-900 placeholder-gray-400 shadow-sm" 
                placeholder="••••••••" 
                required
              />
            </div>

            <button type="submit" class="w-full bg-rose-600 hover:bg-rose-700 text-white font-bold py-3.5 px-4 rounded-xl shadow-lg hover:shadow-xl hover:shadow-rose-200 transition-all transform hover:-translate-y-0.5 mt-4">
              {{ isSignUp ? 'Create Account' : 'Sign In' }}
            </button>
          </form>

          <div class="mt-8 text-center text-sm text-gray-600 relative z-10">
            {{ isSignUp ? 'Already have an account?' : "Don't have an account?" }}
            <button 
              type="button"
              @click="isSignUp = !isSignUp" 
              class="font-bold text-rose-600 hover:text-rose-500 transition ml-1 focus:outline-none"
            >
              {{ isSignUp ? 'Sign in' : 'Sign up for free' }}
            </button>
          </div>
        </div>
      </div>
    </transition>
  </Teleport>
</template>

<script setup>
import { ref } from 'vue'; // <-- Added ref import
import { useRouter } from 'vue-router';

defineProps({
  isOpen: {
    type: Boolean,
    required: true
  }
});

const emit = defineEmits(['close']);
const router = useRouter();

// State to toggle between Login and Sign Up
const isSignUp = ref(false);

// Reset form state when closing
const closeModal = () => {
  emit('close');
  setTimeout(() => {
    isSignUp.value = false;
  }, 300); 
};

const handleLogin = () => {
  // 1. Close the modal
  closeModal();
  
  // 2. Redirect the user to the dashboard
  router.push('/adashboard');
};
</script>

<style scoped>
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-active .relative,
.modal-leave-active .relative {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-from .relative {
  opacity: 0;
  transform: scale(0.95) translateY(10px);
}

.modal-leave-to .relative {
  opacity: 0;
  transform: scale(0.95) translateY(10px);
}

/* Added Smooth drop-in animation for the Name field */
.animate-fade-in-down {
  animation: fadeInDown 0.3s ease-out forwards;
}

@keyframes fadeInDown {
  0% {
    opacity: 0;
    transform: translateY(-10px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>