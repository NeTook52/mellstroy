<template>
  <div class="min-h-screen bg-gradient-to-br from-[#1a1428] via-[#2d1b4e] to-[#1a1428] text-white font-sans">
    <!-- Header -->
    <header class="border-b border-white/10 backdrop-blur-sm bg-black/20">
      <div class="container mx-auto px-6 py-4 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 bg-gradient-to-br from-purple-500 to-pink-500 rounded-lg flex items-center justify-center">
            <svg class="w-6 h-6 text-white" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 2L2 7v10c0 5.55 3.84 10.74 9 12 5.16-1.26 9-6.45 9-12V7l-10-5z"/>
            </svg>
          </div>
          <div>
            <h1 class="text-2xl font-bold tracking-tight">
              MELLSTROY<span class="text-purple-400">.stream</span>
            </h1>
          </div>
        </div>
        <button class="px-6 py-2.5 bg-gradient-to-r from-purple-600 to-purple-500 hover:from-purple-500 hover:to-purple-400 rounded-full font-medium transition-all duration-300 shadow-lg shadow-purple-500/30 hover:shadow-purple-500/50 hover:scale-105">
          потратить деньги Mella
        </button>
      </div>
    </header>

    <!-- Main Content -->
    <div class="flex h-[calc(100vh-73px)]">
      <!-- Left Content Area -->
      <div class="flex-1 overflow-y-auto">
        <!-- Main Cards Section -->
        <section class="bg-gradient-to-br from-[#2d1b4e] to-[#3d2b5e] p-8 border-b-2 border-purple-500/30">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6 max-w-6xl mx-auto">
            <!-- Card ТЫ -->
            <a 
              href="#" 
              class="group relative bg-gradient-to-br from-white/95 to-gray-100/95 rounded-3xl p-12 flex items-center justify-center overflow-hidden transition-all duration-500 hover:scale-[1.02] hover:shadow-2xl hover:shadow-purple-500/20 min-h-[280px]"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-purple-500/0 to-pink-500/0 group-hover:from-purple-500/10 group-hover:to-pink-500/10 transition-all duration-500"></div>
              <h2 class="relative text-7xl font-black text-gray-900 tracking-tight group-hover:scale-110 transition-transform duration-500">
                ТЫ
              </h2>
              <div class="absolute bottom-4 right-4 w-12 h-12 rounded-full bg-purple-500/20 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-all duration-300 group-hover:scale-110">
                <svg class="w-6 h-6 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
                </svg>
              </div>
            </a>

            <!-- Card ВИДОС -->
            <a 
              href="#" 
              class="group relative bg-gradient-to-br from-white/95 to-gray-100/95 rounded-3xl p-12 flex items-center justify-center overflow-hidden transition-all duration-500 hover:scale-[1.02] hover:shadow-2xl hover:shadow-purple-500/20 min-h-[280px]"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-purple-500/0 to-pink-500/0 group-hover:from-purple-500/10 group-hover:to-pink-500/10 transition-all duration-500"></div>
              <h2 class="relative text-7xl font-black text-gray-900 tracking-tight group-hover:scale-110 transition-transform duration-500">
                ВИДОС
              </h2>
              <div class="absolute bottom-4 right-4 w-12 h-12 rounded-full bg-purple-500/20 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-all duration-300 group-hover:scale-110">
                <svg class="w-6 h-6 text-purple-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
                </svg>
              </div>
            </a>
          </div>
        </section>

        <!-- Banner Cards Section -->
        <section class="bg-gradient-to-br from-[#1a1428] to-[#251838] p-8">
          <h3 class="text-2xl font-bold mb-6 text-white/90 max-w-6xl mx-auto">Контент</h3>
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4 max-w-6xl mx-auto">
            <!-- Промо контент -->
            <a 
              href="#" 
              class="group relative bg-white/10 backdrop-blur-sm border border-white/10 rounded-2xl p-8 overflow-hidden transition-all duration-300 hover:bg-white/15 hover:border-purple-500/50 hover:scale-[1.02] min-h-[140px] flex items-center justify-center"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-purple-500/0 to-pink-500/0 group-hover:from-purple-500/20 group-hover:to-pink-500/20 transition-all duration-300"></div>
              <div class="relative text-center">
                <div class="w-12 h-12 mx-auto mb-3 rounded-xl bg-purple-500/20 flex items-center justify-center group-hover:scale-110 transition-transform duration-300">
                  <svg class="w-6 h-6 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                  </svg>
                </div>
                <p class="text-lg font-semibold text-white/90">Промо контент</p>
              </div>
            </a>

            <!-- Специальное предложение -->
            <a 
              href="#" 
              class="group relative bg-white/10 backdrop-blur-sm border border-white/10 rounded-2xl p-8 overflow-hidden transition-all duration-300 hover:bg-white/15 hover:border-purple-500/50 hover:scale-[1.02] min-h-[140px] flex items-center justify-center"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-purple-500/0 to-pink-500/0 group-hover:from-purple-500/20 group-hover:to-pink-500/20 transition-all duration-300"></div>
              <div class="relative text-center">
                <div class="w-12 h-12 mx-auto mb-3 rounded-xl bg-purple-500/20 flex items-center justify-center group-hover:scale-110 transition-transform duration-300">
                  <svg class="w-6 h-6 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v13m0-13V6a2 2 0 112 2h-2zm0 0V5.5A2.5 2.5 0 109.5 8H12zm-7 4h14M5 12a2 2 0 110-4h14a2 2 0 110 4M5 12v7a2 2 0 002 2h10a2 2 0 002-2v-7"/>
                  </svg>
                </div>
                <p class="text-lg font-semibold text-white/90">Специальное предложение</p>
              </div>
            </a>

            <!-- Новое видео -->
            <a 
              href="#" 
              class="group relative bg-white/10 backdrop-blur-sm border border-white/10 rounded-2xl p-8 overflow-hidden transition-all duration-300 hover:bg-white/15 hover:border-purple-500/50 hover:scale-[1.02] min-h-[140px] flex items-center justify-center"
            >
              <div class="absolute inset-0 bg-gradient-to-br from-purple-500/0 to-pink-500/0 group-hover:from-purple-500/20 group-hover:to-pink-500/20 transition-all duration-300"></div>
              <div class="relative text-center">
                <div class="w-12 h-12 mx-auto mb-3 rounded-xl bg-purple-500/20 flex items-center justify-center group-hover:scale-110 transition-transform duration-300">
                  <svg class="w-6 h-6 text-purple-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                  </svg>
                </div>
                <p class="text-lg font-semibold text-white/90">Новое видео</p>
              </div>
            </a>
          </div>
        </section>
      </div>

      <!-- Right Chat Sidebar -->
      <div class="w-96 border-l border-white/10 bg-black/20 backdrop-blur-sm flex flex-col">
        <!-- Chat Header -->
        <div class="p-6 border-b border-white/10">
          <h3 class="text-3xl font-bold text-center tracking-tight">чат</h3>
          <p class="text-sm text-white/50 text-center mt-1">Онлайн сейчас</p>
        </div>

        <!-- Chat Messages -->
        <div class="flex-1 p-6 overflow-y-auto space-y-4">
          <div 
            v-for="message in messages" 
            :key="message.id"
            class="bg-white/5 rounded-2xl p-4 border border-white/10 hover:bg-white/10 transition-colors duration-200"
          >
            <div class="flex items-start gap-3">
              <div 
                class="w-10 h-10 rounded-full flex-shrink-0"
                :class="message.avatarClass"
              ></div>
              <div class="flex-1 min-w-0">
                <p class="font-semibold text-sm" :class="message.nameClass">{{ message.name }}</p>
                <p class="text-sm text-white/80 mt-1 leading-relaxed">{{ message.text }}</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Chat Input -->
        <div class="p-6 border-t border-white/10">
          <div class="flex gap-3">
            <input 
              v-model="newMessage"
              type="text" 
              placeholder="Написать сообщение..." 
              @keyup.enter="sendMessage"
              class="flex-1 bg-white/10 border border-white/10 rounded-xl px-4 py-3 text-sm placeholder-white/40 focus:outline-none focus:ring-2 focus:ring-purple-500 focus:border-transparent transition-all duration-200"
            />
            <button 
              @click="sendMessage"
              class="w-12 h-12 bg-gradient-to-br from-purple-600 to-purple-500 hover:from-purple-500 hover:to-purple-400 rounded-xl flex items-center justify-center transition-all duration-300 hover:scale-105 shadow-lg shadow-purple-500/30"
            >
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"/>
              </svg>
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const newMessage = ref('')
const messages = ref([
  {
    id: 1,
    name: 'Пользователь',
    text: 'Привет всем! Как дела?',
    avatarClass: 'bg-gradient-to-br from-purple-500 to-pink-500',
    nameClass: 'text-purple-300'
  },
  {
    id: 2,
    name: 'Зритель',
    text: 'Отлично! Жду новый стрим',
    avatarClass: 'bg-gradient-to-br from-blue-500 to-cyan-500',
    nameClass: 'text-blue-300'
  }
])

const sendMessage = () => {
  if (newMessage.value.trim()) {
    messages.value.push({
      id: messages.value.length + 1,
      name: 'Вы',
      text: newMessage.value,
      avatarClass: 'bg-gradient-to-br from-green-500 to-emerald-500',
      nameClass: 'text-green-300'
    })
    newMessage.value = ''
  }
}
</script>
