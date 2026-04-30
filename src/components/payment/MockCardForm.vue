<script setup>
import { ref } from 'vue'
import { CreditCard, Calendar, Lock } from 'lucide-vue-next'

const cardNumber = ref('')
const expiry = ref('')
const cvc = ref('')
const name = ref('')

// Simple formatting logic
const formatCardNumber = (e) => {
  let value = e.target.value.replace(/\D/g, '')
  value = value.substring(0, 16)
  cardNumber.value = value.match(/.{1,4}/g)?.join(' ') || value
}

const formatExpiry = (e) => {
  let value = e.target.value.replace(/\D/g, '')
  if (value.length > 2) {
    value = value.substring(0, 2) + '/' + value.substring(2, 4)
  }
  expiry.value = value.substring(0, 5)
}

const formatCvc = (e) => {
  cvc.value = e.target.value.replace(/\D/g, '').substring(0, 3)
}
</script>

<template>
  <div class="space-y-6 animate-in fade-in slide-in-from-bottom-4 duration-500">
    <div class="p-6 bg-white dark:bg-slate-800 rounded-2xl border-2 border-gray-100 dark:border-slate-700 shadow-sm space-y-4">
      <div class="space-y-2">
        <label class="text-[10px] font-black text-gray-400 uppercase tracking-widest">Card Number</label>
        <div class="relative">
          <input 
            :value="cardNumber"
            @input="formatCardNumber"
            type="text" 
            placeholder="4242 4242 4242 4242" 
            class="w-full pl-12 pr-4 py-3 bg-gray-50 dark:bg-slate-900 border border-transparent focus:border-kigali-blue rounded-xl outline-none transition-all font-mono text-gray-900 dark:text-white"
          >
          <CreditCard class="absolute left-4 top-1/2 -translate-y-1/2 text-gray-400" :size="20" />
        </div>
      </div>

      <div class="grid grid-cols-2 gap-4">
        <div class="space-y-2">
          <label class="text-[10px] font-black text-gray-400 uppercase tracking-widest">Expiry</label>
          <div class="relative">
            <input 
              :value="expiry"
              @input="formatExpiry"
              type="text" 
              placeholder="MM/YY" 
              class="w-full pl-12 pr-4 py-3 bg-gray-50 dark:bg-slate-900 border border-transparent focus:border-kigali-blue rounded-xl outline-none transition-all font-mono text-gray-900 dark:text-white"
            >
            <Calendar class="absolute left-4 top-1/2 -translate-y-1/2 text-gray-400" :size="20" />
          </div>
        </div>
        <div class="space-y-2">
          <label class="text-[10px] font-black text-gray-400 uppercase tracking-widest">CVC</label>
          <div class="relative">
            <input 
              :value="cvc"
              @input="formatCvc"
              type="text" 
              placeholder="123" 
              class="w-full pl-12 pr-4 py-3 bg-gray-50 dark:bg-slate-900 border border-transparent focus:border-kigali-blue rounded-xl outline-none transition-all font-mono text-gray-900 dark:text-white"
            >
            <Lock class="absolute left-4 top-1/2 -translate-y-1/2 text-gray-400" :size="20" />
          </div>
        </div>
      </div>
    </div>
    
    <div class="flex items-center gap-2 p-3 bg-blue-50 dark:bg-kigali-blue/10 rounded-xl border border-blue-100 dark:border-kigali-blue/20">
      <div class="h-2 w-2 bg-kigali-blue rounded-full animate-pulse"></div>
      <p class="text-[10px] font-bold text-blue-700 dark:text-kigali-blue uppercase tracking-wider">Simulation Mode: Payments will be processed locally</p>
    </div>
  </div>
</template>
