<template>
  <div class="bg-white rounded-3xl border border-slate-100 shadow-sm overflow-hidden">
    <div class="p-6 border-b border-slate-50 flex flex-col md:flex-row gap-4 justify-between bg-slate-50/50">
      <div class="relative max-w-md w-full">
        <span class="absolute left-4 top-1/2 -translate-y-1/2">🔍</span>
        <input v-model="searchQuery" type="text" placeholder="Search by name, email, or status..." class="w-full pl-10 pr-4 py-2.5 rounded-xl border border-slate-200 focus:ring-2 focus:ring-rose-500 outline-none" />
      </div>
      <div class="flex gap-2">
        <select v-model="filterStatus" class="bg-white border border-slate-200 px-4 py-2.5 rounded-xl text-sm font-bold outline-none">
          <option value="all">All Status</option>
          <option value="active">Active Now</option>
          <option value="delayed">Cycle Delayed</option>
        </select>
      </div>
    </div>

    <div class="overflow-x-auto">
      <table class="w-full text-left">
        <thead class="bg-slate-50 text-slate-400 text-[10px] font-black uppercase tracking-widest">
          <tr>
            <th class="px-6 py-4">User</th>
            <th class="px-6 py-4">Current Phase</th>
            <th class="px-6 py-4">Cycle Data</th>
            <th class="px-6 py-4">Status</th>
            <th class="px-6 py-4 text-right">Actions</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-slate-50">
          <tr v-for="user in filteredUsers" :key="user.id" class="hover:bg-slate-50/80 transition">
            <td class="px-6 py-4">
              <div class="flex items-center gap-3">
                <div class="w-9 h-9 bg-rose-100 text-rose-600 rounded-full flex items-center justify-center font-bold text-xs">{{ user.initials }}</div>
                <div>
                  <p class="text-sm font-bold text-slate-900">{{ user.name }}</p>
                  <p class="text-xs text-slate-400">{{ user.email }}</p>
                </div>
              </div>
            </td>
            <td class="px-6 py-4">
              <span class="text-xs font-bold px-2 py-1 bg-indigo-50 text-indigo-600 rounded-md">Ovulation (Day 14)</span>
            </td>
            <td class="px-6 py-4 text-xs font-medium text-slate-600">
              Avg: {{ user.avgCycle }}d | {{ user.avgPeriod }}d
            </td>
            <td class="px-6 py-4">
              <div class="flex items-center gap-1.5">
                <span class="w-2 h-2 rounded-full" :class="user.active ? 'bg-emerald-500' : 'bg-slate-300'"></span>
                <span class="text-xs font-bold">{{ user.active ? 'Online' : 'Offline' }}</span>
              </div>
            </td>
            <td class="px-6 py-4 text-right space-x-2">
              <button @click="$emit('edit-user', user)" class="text-slate-400 hover:text-rose-600 font-bold text-xs">Edit</button>
              <button @click="removeUser(user.id)" class="text-slate-400 hover:text-rose-600 font-bold text-xs">Delete</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const searchQuery = ref('');
const filterStatus = ref('all');

const users = ref([
  { id: 1, name: 'Jane Doe', initials: 'JD', email: 'jane@example.com', avgCycle: 28, avgPeriod: 5, active: true },
  { id: 2, name: 'Sarah Miller', initials: 'SM', email: 'sarah@test.com', avgCycle: 32, avgPeriod: 6, active: false },
  { id: 3, name: 'Elena Rodriguez', initials: 'ER', email: 'elena@dev.io', avgCycle: 27, avgPeriod: 4, active: true },
]);

const filteredUsers = computed(() => {
  return users.value.filter(u => u.name.toLowerCase().includes(searchQuery.value.toLowerCase()));
});

const removeUser = (id) => {
  if(confirm("Confirm user removal? All calendar data will be lost.")) {
    users.value = users.value.filter(u => u.id !== id);
  }
};
</script>