<template>
  <div class="min-h-screen bg-slate-50 flex flex-col md:flex-row font-sans text-slate-800">
    
    <aside class="w-full md:w-64 bg-slate-900 text-slate-300 flex-shrink-0 flex flex-col p-6 z-20 shadow-xl">
      <div class="flex items-center gap-2 mb-10 px-2">
        <div class="w-8 h-8 bg-rose-600 rounded-lg flex items-center justify-center text-white font-bold">A</div>
        <span class="text-xl font-bold text-white tracking-tight">AuraControl</span>
      </div>
      
      <nav class="space-y-1 flex-1">
        <button @click="activeTab = 'analytics'" :class="tabClass('analytics')">
          <span class="text-lg">📈</span> Global Analytics
        </button>
        <button @click="activeTab = 'users'" :class="tabClass('users')">
          <span class="text-lg">👥</span> User Management
        </button>
        <button class="w-full flex items-center gap-3 px-4 py-3 text-slate-400 hover:bg-slate-800 rounded-xl transition">
          <span class="text-lg">🛡️</span> Security Logs
        </button>
      </nav>

      <div class="mt-auto p-4 bg-slate-800 rounded-2xl border border-slate-700">
        <p class="text-xs font-bold text-slate-500 uppercase mb-2">System Admin</p>
        <p class="text-sm text-white font-medium">Admin_Root</p>
        <router-link to="/" class="text-xs text-rose-400 hover:text-rose-300 mt-2 block">Logout to Client</router-link>
      </div>
    </aside>

    <main class="flex-1 p-4 sm:p-10 overflow-y-auto">
      <header class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-10">
        <div>
          <h1 class="text-3xl font-black text-slate-900 tracking-tight">
            {{ activeTab === 'users' ? 'User Management' : 'System Analytics' }}
          </h1>
          <p class="text-slate-500 font-medium">System status: <span class="text-emerald-500">Operational</span></p>
        </div>
        
        <div class="flex gap-3">
          <button v-if="activeTab === 'users'" @click="showAddUserModal = true" class="bg-rose-600 hover:bg-rose-700 text-white px-5 py-2.5 rounded-xl font-bold shadow-lg shadow-rose-200 transition-all flex items-center gap-2">
            <span>+</span> Add New User
          </button>
        </div>
      </header>

      <transition name="fade-slide" mode="out-in">
        <component 
          :is="activeTab === 'users' ? UserManagement : AnalyticsOverview" 
          @edit-user="handleEdit" 
        />
      </transition>
    </main>

    <div v-if="showAddUserModal" class="fixed inset-0 z-[100] flex items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
       <div class="bg-white rounded-3xl p-8 w-full max-w-md shadow-2xl animate-scale-up">
          <h3 class="text-xl font-bold mb-4">Register New User</h3>
          <div class="space-y-4">
            <input type="text" placeholder="Full Name" class="w-full p-3 bg-slate-50 border rounded-xl" />
            <input type="email" placeholder="Email" class="w-full p-3 bg-slate-50 border rounded-xl" />
            <div class="flex gap-2">
              <button @click="showAddUserModal = false" class="flex-1 p-3 text-slate-500 font-bold">Cancel</button>
              <button @click="showAddUserModal = false" class="flex-1 p-3 bg-rose-600 text-white rounded-xl font-bold">Create User</button>
            </div>
          </div>
       </div>
    </div>
  </div>
</template>

<script setup>
import { ref, shallowRef } from 'vue';
import AnalyticsOverview from './modules/AnalyticsOverview.vue';
import UserManagement from './modules/UserManagement.vue';

const activeTab = ref('analytics');
const showAddUserModal = ref(false);

const tabClass = (tab) => [
  'w-full flex items-center gap-3 px-4 py-3 rounded-xl font-bold transition-all duration-200',
  activeTab.value === tab ? 'bg-rose-600 text-white shadow-lg shadow-rose-900/20' : 'text-slate-400 hover:bg-slate-800 hover:text-white'
];

const handleEdit = (user) => {
  console.log("Editing user:", user.name);
};
</script>

<style scoped>
.fade-slide-enter-active, .fade-slide-leave-active { transition: all 0.3s ease; }
.fade-slide-enter-from { opacity: 0; transform: translateX(20px); }
.fade-slide-leave-to { opacity: 0; transform: translateX(-20px); }
@keyframes scale-up { from { opacity: 0; transform: scale(0.95); } to { opacity: 1; transform: scale(1); } }
.animate-scale-up { animation: scale-up 0.2s ease-out; }
</style>