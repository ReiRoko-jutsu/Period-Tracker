<template>
  <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
    <div class="lg:col-span-2">
      <div class="bg-white rounded-3xl p-6 sm:p-8 shadow-sm border border-gray-100">
        <div class="flex justify-between items-center mb-6">
          <h3 class="text-xl font-bold text-gray-900">April 2026</h3>
        </div>
        
        <div class="flex gap-4 mb-6 text-xs font-medium text-gray-500 border-b border-gray-100 pb-4 overflow-x-auto">
          <div class="flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-rose-500"></span> Period</div>
          <div class="flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-indigo-400"></span> Fertile Window</div>
          <div class="flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-rose-50 border border-rose-300 border-dashed"></span> Predicted</div>
        </div>

        <div class="grid grid-cols-7 gap-2 sm:gap-4 text-center">
          <div v-for="day in ['Su', 'Mo', 'Tu', 'We', 'Th', 'Fr', 'Sa']" :key="day" class="text-gray-400 font-semibold text-sm py-2">
            {{ day }}
          </div>
          <div v-for="blank in 3" :key="'blank-'+blank" class="p-2"></div>

          <button 
            v-for="day in 30" 
            :key="day"
            @click="cycleData.selectedDate = day"
            class="relative h-10 sm:h-12 w-full rounded-full flex items-center justify-center text-sm sm:text-base font-medium transition-all duration-200 hover:ring-2 hover:ring-gray-200 focus:outline-none"
            :class="[
              getDayClass(day),
              cycleData.selectedDate === day ? 'ring-2 ring-gray-800 shadow-md scale-110 z-10' : ''
            ]"
          >
            {{ day }}
          </button>
        </div>
      </div>
    </div>

    <div class="space-y-6">
      <div class="bg-white rounded-3xl p-6 shadow-sm border border-gray-100">
        <h3 class="text-lg font-bold text-gray-900 mb-1">Daily Log</h3>
        <p class="text-gray-500 text-sm mb-6">April {{ cycleData.selectedDate }}, 2026</p>

        <div class="space-y-6">
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-3">Flow Level</label>
            <div class="flex justify-between gap-2">
              <button v-for="level in ['None', 'Light', 'Med', 'Heavy']" :key="level" class="flex-1 py-2 rounded-xl text-xs sm:text-sm font-medium border border-rose-100 text-rose-700 hover:bg-rose-50 transition bg-white">
                {{ level }}
              </button>
            </div>
          </div>
          <button class="w-full bg-gray-900 hover:bg-black text-white font-bold py-3 rounded-xl transition shadow-md">
            Save Log
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { inject } from 'vue';

const cycleData = inject('cycleData');

// Colorize calendar dynamically based on the shared state
const getDayClass = (day) => {
  const start = cycleData.cycleStartDay;
  const pLen = cycleData.periodLength;
  const cLen = cycleData.cycleLength;

  const nextStart = start + cLen;
  const ovulation = nextStart - 14;

  if (day >= start && day < start + pLen) {
    return 'bg-rose-500 text-white font-bold shadow-sm shadow-rose-200';
  }
  
  let wrappedNextStart = nextStart > 30 ? nextStart - 30 : nextStart;
  if (day >= wrappedNextStart && day < wrappedNextStart + pLen) {
    return 'bg-rose-50 border border-rose-300 text-rose-600 font-bold border-dashed';
  }

  let fStart = ovulation - 4;
  let fEnd = ovulation + 1;

  let wrappedOvu = ovulation > 30 ? ovulation - 30 : ovulation;
  let wrappedFStart = fStart > 30 ? fStart - 30 : fStart;
  let wrappedFEnd = fEnd > 30 ? fEnd - 30 : fEnd;

  if (day >= wrappedFStart && day <= wrappedFEnd) {
    if (day === wrappedOvu) {
      return 'bg-indigo-400 text-white font-bold shadow-md ring-2 ring-indigo-200 ring-offset-2';
    }
    return 'bg-indigo-100 text-indigo-700 font-bold';
  }

  return 'bg-white text-gray-700 border border-transparent';
};
</script>