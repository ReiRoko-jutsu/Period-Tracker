<template>
  <div class="space-y-8 animate-fade-in-up pb-10">
    
    <div class="bg-white rounded-3xl p-6 sm:p-8 shadow-sm border border-gray-100 hover:shadow-md transition-shadow">
      <h3 class="text-xl font-bold text-gray-900 mb-1">Health Overview</h3>
      <p class="text-gray-500 text-sm mb-6">Comparing your averages to standard medical baselines.</p>
      
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        
        <div class="p-5 rounded-2xl border" :class="isCycleNormal ? 'bg-emerald-50 border-emerald-100' : 'bg-orange-50 border-orange-100'">
          <div class="flex justify-between items-start mb-2">
            <h4 class="font-bold text-gray-900">Cycle Length</h4>
            <span v-if="isCycleNormal" class="px-2 py-1 bg-emerald-200 text-emerald-800 text-xs font-bold rounded-md">Normal</span>
            <span v-else class="px-2 py-1 bg-orange-200 text-orange-800 text-xs font-bold rounded-md">Irregular</span>
          </div>
          <div class="flex items-end gap-2 mb-2">
            <span class="text-3xl font-extrabold" :class="isCycleNormal ? 'text-emerald-700' : 'text-orange-700'">{{ cycleData.cycleLength }}</span>
            <span class="text-sm text-gray-600 mb-1">days avg</span>
          </div>
          <p class="text-xs text-gray-500">
            <strong>Baseline:</strong> A typical healthy cycle lasts between <strong>21 and 35 days</strong>.
          </p>
        </div>

        <div class="p-5 rounded-2xl border" :class="isPeriodNormal ? 'bg-emerald-50 border-emerald-100' : 'bg-orange-50 border-orange-100'">
          <div class="flex justify-between items-start mb-2">
            <h4 class="font-bold text-gray-900">Period Length</h4>
            <span v-if="isPeriodNormal" class="px-2 py-1 bg-emerald-200 text-emerald-800 text-xs font-bold rounded-md">Normal</span>
            <span v-else class="px-2 py-1 bg-orange-200 text-orange-800 text-xs font-bold rounded-md">Irregular</span>
          </div>
          <div class="flex items-end gap-2 mb-2">
            <span class="text-3xl font-extrabold" :class="isPeriodNormal ? 'text-emerald-700' : 'text-orange-700'">{{ cycleData.periodLength }}</span>
            <span class="text-sm text-gray-600 mb-1">days avg</span>
          </div>
          <p class="text-xs text-gray-500">
            <strong>Baseline:</strong> A typical healthy period lasts between <strong>2 and 7 days</strong>.
          </p>
        </div>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      
      <div class="bg-white rounded-3xl p-6 shadow-sm border border-gray-100">
        <h3 class="text-lg font-bold text-gray-900 mb-1">Cycle History</h3>
        <p class="text-gray-500 text-sm mb-6">Your past 6 months overview.</p>

        <div class="space-y-4">
          <div 
            v-for="(cycle, index) in pastCycles" 
            :key="index"
            class="flex items-center justify-between p-4 rounded-xl border transition-colors hover:bg-gray-50"
            :class="cycle.isIrregular ? 'border-orange-100' : 'border-gray-50'"
          >
            <div>
              <p class="font-bold text-gray-900">{{ cycle.month }}</p>
              <p class="text-xs text-gray-500 mt-0.5">
                <span v-if="cycle.isIrregular" class="text-orange-600 font-semibold mr-1">Delayed!</span>
                Started {{ cycle.startDate }}
              </p>
            </div>
            <div class="text-right">
              <p class="font-bold text-gray-900">{{ cycle.length }} days</p>
              <p class="text-xs text-gray-500">{{ cycle.flowDays }} days flow</p>
            </div>
          </div>
        </div>
      </div>

      <div class="bg-gray-900 rounded-3xl p-6 shadow-md border border-gray-800 text-white">
        <div class="flex justify-between items-center mb-6">
          <div>
            <h3 class="text-lg font-bold mb-1">Log History</h3>
            <p class="text-gray-400 text-sm">Review your past symptoms.</p>
          </div>
          <button class="text-sm font-bold text-rose-400 hover:text-rose-300">Export PDF</button>
        </div>

        <div class="space-y-6 relative before:absolute before:inset-0 before:ml-2 before:-translate-x-px md:before:mx-auto md:before:translate-x-0 before:h-full before:w-0.5 before:bg-gray-700 pl-6 md:pl-0">
          
          <div v-for="(log, index) in pastLogs" :key="index" class="relative flex items-center justify-between md:justify-normal md:odd:flex-row-reverse group">
            <div class="absolute w-3 h-3 bg-rose-500 rounded-full left-[-1.35rem] md:left-1/2 md:-ml-1.5 border-2 border-gray-900 group-hover:scale-125 transition-transform"></div>
            
            <div class="bg-gray-800 p-4 rounded-xl border border-gray-700 w-full md:w-[45%] shadow-sm group-hover:border-gray-600 transition-colors">
              <div class="flex justify-between items-start mb-2">
                <span class="text-sm font-bold text-rose-300">{{ log.date }}</span>
                <span class="text-xl">{{ log.mood }}</span>
              </div>
              <p class="text-xs text-gray-400 mb-2">Flow: <strong class="text-white">{{ log.flow }}</strong></p>
              <div class="flex flex-wrap gap-1.5">
                <span v-for="sym in log.symptoms" :key="sym" class="px-2 py-1 rounded-md bg-gray-700 text-gray-300 text-[10px] font-semibold">
                  {{ sym }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { inject, computed } from 'vue';

// Inject live user data from UserDashboard.vue
const cycleData = inject('cycleData');

// Medical Baseline Checks
const isCycleNormal = computed(() => cycleData.cycleLength >= 21 && cycleData.cycleLength <= 35);
const isPeriodNormal = computed(() => cycleData.periodLength >= 2 && cycleData.periodLength <= 7);

// Mock Data: Past Cycles (This would normally come from your database)
const pastCycles = [
  { month: 'March 2026', startDate: 'Mar 3', length: 28, flowDays: 5, isIrregular: false },
  { month: 'February 2026', startDate: 'Feb 3', length: 28, flowDays: 5, isIrregular: false },
  { month: 'January 2026', startDate: 'Jan 5', length: 29, flowDays: 6, isIrregular: false },
  { month: 'December 2025', startDate: 'Dec 1', length: 35, flowDays: 5, isIrregular: true },
  { month: 'November 2025', startDate: 'Nov 4', length: 27, flowDays: 4, isIrregular: false },
];

// Mock Data: Past symptom logs
const pastLogs = [
  { date: 'March 4', flow: 'Heavy', mood: '😢', symptoms: ['Cramps', 'Fatigue', 'Bloating'] },
  { date: 'March 5', flow: 'Med', mood: '😖', symptoms: ['Headache', 'Cramps'] },
  { date: 'February 17', flow: 'None', mood: '🚀', symptoms: ['High Energy'] }, // Ovulation day example
  { date: 'February 4', flow: 'Heavy', mood: '😡', symptoms: ['Cramps', 'Tender'] },
];
</script>

<style scoped>
.animate-fade-in-up {
  animation: fadeInUp 0.6s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(15px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>