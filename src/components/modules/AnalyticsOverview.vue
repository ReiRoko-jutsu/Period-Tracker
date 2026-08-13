<template>
  <div class="space-y-8">
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
      <div v-for="stat in stats" :key="stat.label" class="bg-white p-6 rounded-3xl border border-slate-100 shadow-sm">
        <p class="text-slate-500 text-xs font-bold uppercase tracking-wider mb-1">{{ stat.label }}</p>
        <p class="text-3xl font-black text-slate-900">{{ stat.value }}</p>
        <p :class="stat.trendUp ? 'text-emerald-500' : 'text-rose-500'" class="text-xs font-bold mt-2">
          {{ stat.trendUp ? '↑' : '↓' }} {{ stat.percent }}% this month
        </p>
      </div>
    </div>

    <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
      <div class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm">
        <h3 class="text-lg font-bold mb-6">Cycle Status Distribution</h3>
        <div class="flex items-center justify-center py-10">
          <div class="relative w-48 h-48 rounded-full border-[16px] border-emerald-400 flex items-center justify-center">
             <div class="absolute inset-[-16px] rounded-full border-[16px] border-rose-400 border-t-transparent border-r-transparent rotate-45"></div>
             <div class="text-center">
               <p class="text-3xl font-black">72%</p>
               <p class="text-[10px] text-slate-400 font-bold uppercase">Normal</p>
             </div>
          </div>
        </div>
        <div class="flex justify-center gap-6 mt-4">
          <div class="flex items-center gap-2 text-xs font-bold"><span class="w-3 h-3 bg-emerald-400 rounded-full"></span> Normal</div>
          <div class="flex items-center gap-2 text-xs font-bold"><span class="w-3 h-3 bg-rose-400 rounded-full"></span> Delayed</div>
        </div>
      </div>

      <div class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm">
        <h3 class="text-lg font-bold mb-6">User Activity (Logins)</h3>
        <div class="flex items-end justify-between h-48 gap-2">
          <div v-for="h in [40, 70, 45, 90, 65, 80, 50]" :key="h" 
               :style="{ height: h + '%' }" 
               class="flex-1 bg-slate-100 hover:bg-rose-500 rounded-t-lg transition-all duration-300 relative group">
            <span class="absolute -top-8 left-1/2 -translate-x-1/2 bg-slate-800 text-white text-[10px] px-2 py-1 rounded opacity-0 group-hover:opacity-100 transition">{{ h }}k</span>
          </div>
        </div>
        <div class="flex justify-between mt-4 text-[10px] font-bold text-slate-400 uppercase">
          <span>Mon</span><span>Tue</span><span>Wed</span><span>Thu</span><span>Fri</span><span>Sat</span><span>Sun</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const stats = [
  { label: 'Total Users', value: '12,842', percent: '12', trendUp: true },
  { label: 'Active Sessions', value: '1,104', percent: '5', trendUp: true },
  { label: 'Delayed Cycles', value: '892', percent: '2', trendUp: false },
  { label: 'Avg Cycle', value: '28.4d', percent: '0', trendUp: true }
];
</script>