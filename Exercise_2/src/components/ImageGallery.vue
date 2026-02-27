<script setup>
const navItems = ['Vector', 'Illustrations', 'Images', 'Icons']
</script>

<template>
  <div class="min-h-screen bg-white font-sans p-16 text-zinc-800">
    <div class="max-w-(--spacing-container-max) mx-auto">
      
      <nav class="flex justify-end gap-10 mb-24 text-[13px] font-medium text-zinc-500">
        <a v-for="item in navItems" :key="item" href="#" 
           :class="item === 'Images' ? 'text-zinc-900 font-bold' : 'hover:text-zinc-800 transition'">
          {{ item }}
        </a>
      </nav>

      <div class="flex justify-between items-center mb-10">
        <div class="flex items-center gap-4 border-b border-zinc-100 pb-2 w-full max-w-sm">
          <span class="text-zinc-300 text-[15px]">Search</span>
          <div class="flex-1"></div>
            <svg 
                xmlns="http://www.w3.org/2000/svg" 
                fill="none" 
                viewBox="0 0 24 24" 
                stroke-width="2" 
                stroke="currentColor" 
                class="w-5 h-5 text-zinc-300 group-hover:text-zinc-500 transition-colors duration-300"
                >
                <path stroke-linecap="round" stroke-linejoin="round" d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z" />
            </svg>
        </div>

        <button class="bg-black text-white px-12 py-3 rounded-lg text-[15px] font-bold shadow-2xl shadow-zinc-400/50 hover:bg-zinc-800 transition">
          Upload
        </button>
      </div>

      <main class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
        <div v-for="n in 6" :key="n" class="overflow-hidden rounded-sm bg-zinc-100">
          <img 
            src="../assets/Gallery.jpg" 
            alt="Gallery image from assets" 
            class="w-full h-52 object-cover duration-500 group-hover:scale-105 group-hover:opacity-95 cursor-pointer" 
          />
        </div>
      </main>

    </div>
  </div>
</template>