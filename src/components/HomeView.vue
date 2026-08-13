<template>
  <div class="min-h-screen font-sans text-gray-800 bg-white relative">
    
    <NavBar @open-modal="isModalOpen = true" />

    <main>
      <HeroSection @open-modal="isModalOpen = true" />
<EmotionalHookSection @play="isVideoModalOpen = true" />
      <CyclePreviewSection />

      <WellnessGuideSection />



      <CinematicAdSection @open-modal="isModalOpen = true" />
      
      <FeaturesSection />
      <BenefitsSection />
      <HormoneWaveSection/>
    </main>

    <FooterSection />

    <LoginModal 
      :isOpen="isModalOpen" 
      @close="isModalOpen = false" 
    />
<VideoModal 
      :isOpen="isVideoModalOpen" 
      @close="isVideoModalOpen = false" 
    />
  </div>
</template>

<script setup>
import { ref } from 'vue';

// Standard Components
import NavBar from './NavBar.vue';
import HeroSection from './HeroSection.vue';
import FooterSection from './FooterSection.vue';
import LoginModal from './LoginModal.vue';
import FeaturesSection from './FeaturesSection.vue';
import BenefitsSection from './BenefitsSection.vue';

// New High-Impact Modular Components
import CyclePreviewSection from './CyclePreviewSection.vue';
import WellnessGuideSection from './WellnessGuideSection.vue';

import CinematicAdSection from './CinematicAdSection.vue';
import HormoneWaveSection from './HormoneWaveSection.vue';

import EmotionalHookSection from './EmotionalHookSection.vue';
import VideoModal from './modal/VideoModal.vue';
// Shared state for the modal
const isModalOpen = ref(false);
const isVideoModalOpen = ref(false); // Controls the new video pop-up
</script>

<style>
/* Global Smooth Scroll 
   Ensures that clicking #links in your Nav or Footer 
   slides the user down elegantly.
*/
html {
  scroll-behavior: smooth;
}

/* Base fade-in for scroll animations if not already defined */
.fade-in {
  opacity: 1 !important;
  transform: translate(0) !important;
}
</style>