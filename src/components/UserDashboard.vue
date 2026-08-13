<template>
  <div class="min-h-screen bg-[#f8fcfb] flex flex-col md:flex-row font-sans text-gray-800">
    
    <aside class="w-full md:w-64 bg-white border-r border-gray-100 flex-shrink-0 hidden md:flex flex-col p-6 z-20 shadow-[4px_0_24px_rgba(0,0,0,0.02)]">
      <router-link to="/" class="text-2xl font-bold text-rose-600 tracking-wider mb-10 block cursor-pointer hover:text-rose-500 transition">
        AuraTrack
      </router-link>
      
      <nav class="space-y-2 flex-1">
        <a href="#" @click.prevent="activeTab = 'dashboard'" class="flex items-center gap-3 px-4 py-3 rounded-xl font-medium transition-all duration-300" :class="activeTab === 'dashboard' ? 'bg-rose-50 text-rose-600 shadow-sm translate-x-1' : 'text-gray-500 hover:bg-gray-50 hover:text-gray-900'">
          <span class="text-xl">📊</span> Dashboard
        </a>
        
        <a href="#" @click.prevent="activeTab = 'calendar'" class="flex items-center gap-3 px-4 py-3 rounded-xl font-medium transition-all duration-300" :class="activeTab === 'calendar' ? 'bg-rose-50 text-rose-600 shadow-sm translate-x-1' : 'text-gray-500 hover:bg-gray-50 hover:text-gray-900'">
          <span class="text-xl">📅</span> Calendar
        </a>

        <a href="#" @click.prevent="activeTab = 'insights'" class="flex items-center gap-3 px-4 py-3 rounded-xl font-medium transition-all duration-300" :class="activeTab === 'insights' ? 'bg-rose-50 text-rose-600 shadow-sm translate-x-1' : 'text-gray-500 hover:bg-gray-50 hover:text-gray-900'">
          <span class="text-xl">📝</span> Insights
        </a>
        <a 
  href="#" 
  @click.prevent="activeTab = 'history'"
  class="flex items-center gap-3 px-4 py-3 rounded-xl font-medium transition-all duration-300"
  :class="activeTab === 'history' ? 'bg-rose-50 text-rose-600 shadow-sm translate-x-1' : 'text-gray-500 hover:bg-gray-50 hover:text-gray-900'"
>
  <span class="text-xl">📋</span> History
</a>

        <a href="#" @click.prevent="activeTab = 'settings'" class="flex items-center gap-3 px-4 py-3 rounded-xl font-medium transition-all duration-300" :class="activeTab === 'settings' ? 'bg-rose-50 text-rose-600 shadow-sm translate-x-1' : 'text-gray-500 hover:bg-gray-50 hover:text-gray-900'">
          <span class="text-xl">⚙️</span> Settings
        </a>
      </nav>
      
      <div class="flex items-center gap-3 mt-auto pt-6 border-t border-gray-100">
        <div class="w-10 h-10 rounded-full bg-rose-200 flex items-center justify-center text-rose-700 font-bold shadow-inner">
          JD
        </div>
        <div>
          <p class="text-sm font-bold text-gray-800">Jane Doe</p>
          <p class="text-xs text-gray-500">Premium Active</p>
        </div>
      </div>
    </aside>

    <main class="flex-1 p-4 sm:p-8 overflow-y-auto overflow-x-hidden relative">
      
      <header class="flex justify-between items-center mb-8 relative z-10">
        <div>
          <h1 class="text-2xl md:text-3xl font-extrabold text-gray-900 tracking-tight">
            <span v-if="activeTab === 'dashboard'">Good morning, Jane! 🌸</span>
            <span v-else-if="activeTab === 'calendar'">Your Calendar 📅</span>
            <span v-else-if="activeTab === 'insights'">Daily Insights 💡</span>
            <span v-else-if="activeTab === 'settings'">Cycle Settings ⚙️</span>
          </h1>
          <p class="text-gray-500 mt-1 font-medium">
            <span v-if="activeTab === 'dashboard'">Here is your cycle overview for this month.</span>
            <span v-else-if="activeTab === 'calendar'">Track your past, present, and predicted red days.</span>
            <span v-else-if="activeTab === 'insights'">Understand your body's natural rhythm.</span>
            <span v-else-if="activeTab === 'settings'">Update your cycle details here if your period is delayed.</span>
          </p>
        </div>
        <button class="md:hidden w-10 h-10 bg-white rounded-full shadow flex items-center justify-center text-gray-600 transition hover:bg-gray-50 hover:scale-105">
          ☰
        </button>
      </header>

      <transition name="page" mode="out-in">
        <component :is="activeComponent" class="w-full" />
      </transition>

    </main>
  </div>
</template>

<script setup>
import { ref, computed, reactive, provide } from 'vue';

// 1. Import your modular components
import OverviewTab from './UserPage/OverviewTab.vue';
import CalendarTab from './UserPage/CalendarTab.vue';
import InsightsTab from './UserPage/InsightTab.vue'; // Assuming you make an InsightsTab.vue too!
import SettingsTab from './UserPage/SettingsTab.vue';
import HistoryTab from './UserPage/HistoryTab.vue'; // <-- 1. Import it

// 2. Map the tabs to the imported components
const tabs = {
  dashboard: OverviewTab,
  calendar: CalendarTab,
  insights: InsightsTab,
  history: HistoryTab,
  settings: SettingsTab
};

// 3. Setup the active tab state
const activeTab = ref('dashboard');
const activeComponent = computed(() => tabs[activeTab.value]);

// 4. GLOBAL CYCLE STATE (Reactive)
// This holds the actual data for the user. It is shared across ALL your modular files!
const cycleData = reactive({
  cycleStartDay: 1,
  periodLength: 5,
  cycleLength: 28,
  selectedDate: 14
});

// Provide the data so children components (like CalendarTab) can "inject" it
provide('cycleData', cycleData);

// Provide a navigation method so SettingsTab can redirect the user back to the calendar after saving
provide('navigateTo', (tabName) => {
  activeTab.value = tabName;
});
</script>

<style scoped>
/* Page Transition Animations */
.page-enter-active,
.page-leave-active {
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}
.page-enter-from {
  opacity: 0;
  transform: translateY(20px);
}
.page-leave-to {
  opacity: 0;
  transform: translateY(-20px);
}
</style>