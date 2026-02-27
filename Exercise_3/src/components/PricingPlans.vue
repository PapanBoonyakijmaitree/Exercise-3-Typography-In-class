<script setup>
const plans = [
  {
    name: 'BASIC',
    storage: '100GB',
    price: '$1.99/month',
    highlight: false,
    features: ['100 GB storage', 'Option to add members', 'Extra member benefits']
  },
  {
    name: 'STANDARD',
    storage: '200GB',
    price: '$3.99/month',
    highlight: true, 
    features: ['200 GB storage', 'Option to add members', 'Extra member benefits']
  },
  {
    name: 'PREMIUM',
    storage: '2TB',
    price: '$8.99/month',
    highlight: false,
    features: ['2 TB storage', 'Option to add members', 'Extra member benefits']
  }
]
</script>

<template>
  <div class="min-h-screen bg-zinc-900 flex items-center justify-center p-10 font-sans text-white">
    <div class="flex flex-col lg:flex-row items-center gap-6 max-w-(--spacing-container-max) w-full justify-center">
      
      <div 
        v-for="plan in plans" 
        :key="plan.name"
        :class="[
          'bg-zinc-800 p-12 rounded-2xl flex flex-col items-center transition-all duration-500 w-full max-w-[320px]',
          plan.highlight 
            ? 'border-2 border-[#7c4dff] scale-105 shadow-[0_0_30px_rgba(124,77,255,0.2)] z-10' 
            : 'border border-zinc-700 opacity-90 hover:opacity-100'
        ]"
      >
        <p class="text-[11px] tracking-[0.3em] font-bold text-zinc-400 mb-6 uppercase">
          {{ plan.name }}
        </p>

        <h2 class="text-5xl font-serif font-medium mb-3">{{ plan.storage }}</h2>
        
        <p class="text-zinc-500 text-[13px] mb-10">{{ plan.price }}</p>

        <button 
          :class="[
            'w-full py-3 rounded-lg text-[13px] font-bold transition-colors duration-300 mb-10',
            plan.highlight 
              ? 'bg-[#7c4dff] hover:bg-[#6a3de8] text-white shadow-lg shadow-purple-500/20' 
              : 'border border-zinc-600 hover:bg-zinc-700 text-white'
          ]"
        >
          Purchase
        </button>

        <ul class="w-full space-y-4 text-[12px] text-zinc-300">
          <li v-for="feature in plan.features" :key="feature" class="flex items-center gap-3">
            <svg class="w-4 h-4 text-zinc-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7" />
            </svg>
            {{ feature }}
          </li>
        </ul>
      </div>

    </div>
  </div>
</template>