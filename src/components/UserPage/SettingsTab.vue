<template>
  <div class="max-w-2xl bg-white rounded-3xl p-8 shadow-sm border border-gray-100">
    <h2 class="text-xl font-bold text-gray-900 mb-6">Setup Your Cycle Data</h2>
    
    <div class="bg-rose-50 p-4 rounded-xl border border-rose-100 text-sm text-rose-700 mb-6">
      Enter your cycle details here. We will instantly update your dashboard and calendar with your new predictions.
    </div>

    <form @submit.prevent="saveSettings" class="space-y-6">
      <div>
        <label class="block text-sm font-semibold text-gray-700 mb-2">First day of last period (Date)</label>
        <input 
          type="number" 
          v-model="cycleData.cycleStartDay" 
          min="1" max="30"
          class="w-full px-4 py-3 rounded-xl border border-gray-200 bg-gray-50/50 focus:bg-white focus:ring-2 focus:ring-rose-400 focus:border-rose-400 outline-none transition-all text-gray-900" 
        />
      </div>

      <div class="grid grid-cols-2 gap-6">
        <div>
          <label class="block text-sm font-semibold text-gray-700 mb-2">Period Length (Days)</label>
          <input 
            type="number" 
            v-model="cycleData.periodLength" 
            min="1" max="10"
            class="w-full px-4 py-3 rounded-xl border border-gray-200 bg-gray-50/50 focus:bg-white focus:ring-2 focus:ring-rose-400 focus:border-rose-400 outline-none transition-all text-gray-900" 
          />
        </div>
        
        <div>
          <label class="block text-sm font-semibold text-gray-700 mb-2">Cycle Length (Days)</label>
          <input 
            type="number" 
            v-model="cycleData.cycleLength" 
            min="20" max="40"
            class="w-full px-4 py-3 rounded-xl border border-gray-200 bg-gray-50/50 focus:bg-white focus:ring-2 focus:ring-rose-400 focus:border-rose-400 outline-none transition-all text-gray-900" 
          />
        </div>
      </div>

      <div class="pt-6 border-t border-gray-100">
        <button type="submit" class="w-full bg-rose-600 hover:bg-rose-700 text-white font-bold py-3.5 px-4 rounded-xl shadow-lg transition-all transform hover:-translate-y-0.5">
          Save & Update Tracking
        </button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { inject } from 'vue';

const cycleData = inject('cycleData');

// Note: To navigate back to the overview after saving, we inject the method from the parent!
const navigateTo = inject('navigateTo');

const saveSettings = () => {
  // Return the user back to the dashboard tab automatically
  navigateTo('overview');
};
</script>