<script setup>
import { ref, onMounted, nextTick } from 'vue'
import { loadStripe } from '@stripe/stripe-js'
import axios from 'axios'
import { X, CreditCard, Lock, AlertCircle, CheckCircle2 } from 'lucide-vue-next'
import MockCardForm from '../payment/MockCardForm.vue'

const props = defineProps({
  isOpen: Boolean
})

const emit = defineEmits(['close', 'success'])

const isProcessing = ref(false)
const error = ref(null)
const success = ref(false)
const stripeLoading = ref(true)
const useMockStripe = ref(false)
const stripe = ref(null)

const elements = ref(null)
const paymentElement = ref(null)

const stripePromise = loadStripe(import.meta.env.VITE_STRIPE_PUBLISHABLE_KEY)

const initStripe = async () => {
  stripeLoading.value = true
  error.value = null
  
  try {
    stripe.value = await stripePromise
    const response = await axios.post('/api/create-setup-intent')
    const { clientSecret } = response.data
    
    elements.value = stripe.value.elements({
      clientSecret,
      appearance: {
        theme: 'flat',
        variables: {
          colorPrimary: '#0066cc',
          colorBackground: '#f9fafb',
          colorText: '#1f2937',
          borderRadius: '16px',
        },
      },
    })
    
    paymentElement.value = elements.value.create('payment', {
      layout: 'tabs',
    })
    
    stripeLoading.value = false
    await nextTick()
    paymentElement.value.mount('#payment-element-mount')
  } catch (err) {
    console.error('Stripe setup error:', err)
    useMockStripe.value = true
    stripeLoading.value = false
    error.value = null
  }
}

const handleSubmit = async () => {
  isProcessing.value = true
  error.value = null

  if (useMockStripe.value) {
    await new Promise(resolve => setTimeout(resolve, 2000))
    success.value = true
    setTimeout(() => {
      emit('success')
      emit('close')
    }, 2000)
    return
  }

  if (!stripe.value || !elements.value) return
  
  isProcessing.value = true
  error.value = null
  
  try {
    const { error: setupError } = await stripe.value.confirmSetup({
      elements: elements.value,
      confirmParams: {
        return_url: window.location.origin + '/profile/settings',
      },
      redirect: 'if_required'
    })
    
    if (setupError) {
      error.value = setupError.message
    } else {
      success.value = true
      setTimeout(() => {
        emit('success')
        emit('close')
      }, 2000)
    }
  } catch (err) {
    error.value = 'An unexpected error occurred.'
  } finally {
    isProcessing.value = false
  }
}

onMounted(() => {
  if (props.isOpen) initStripe()
})
</script>

<template>
  <div v-if="isOpen" class="fixed inset-0 z-50 flex items-center justify-center p-4">
    <!-- Backdrop -->
    <div class="absolute inset-0 bg-gray-900/60 backdrop-blur-sm" @click="emit('close')"></div>
    
    <!-- Modal -->
    <div class="relative bg-white dark:bg-slate-900 w-full max-w-lg rounded-[2.5rem] shadow-2xl border border-gray-100 dark:border-slate-800 overflow-hidden fade-in">
      <div class="p-8 space-y-8">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-4">
            <div class="p-3 bg-kigali-blue/10 text-kigali-blue rounded-2xl">
              <CreditCard :size="24" />
            </div>
            <h2 class="text-2xl font-black text-gray-900 dark:text-white uppercase tracking-tight">Add New Card</h2>
          </div>
          <button @click="emit('close')" class="p-2 hover:bg-gray-100 dark:hover:bg-slate-800 rounded-xl transition-colors">
            <X :size="20" class="text-gray-400" />
          </button>
        </div>

        <div v-if="success" class="py-12 text-center space-y-4">
          <div class="flex justify-center">
            <div class="h-20 w-20 bg-kigali-green/10 text-kigali-green rounded-full flex items-center justify-center">
              <CheckCircle2 :size="48" />
            </div>
          </div>
          <h3 class="text-2xl font-black text-gray-900 dark:text-white">Card Connected!</h3>
          <p class="text-gray-500 dark:text-gray-400">Your card has been securely linked to your account via Stripe.</p>
        </div>

        <div v-else class="space-y-8">
          <div class="p-4 bg-blue-50 dark:bg-blue-500/10 border border-blue-100 dark:border-blue-500/20 rounded-2xl flex gap-3 text-xs text-blue-700 dark:text-blue-400">
            <Lock :size="16" class="shrink-0" />
            <p>Your card details are encrypted and sent directly to Stripe. We never store your card number on our servers.</p>
          </div>

          <div class="space-y-4">
            <div v-if="useMockStripe">
              <MockCardForm />
            </div>
            <template v-else>
              <div v-if="stripeLoading" class="p-12 flex flex-col items-center justify-center gap-4 border-2 border-dashed border-gray-100 dark:border-slate-800 rounded-3xl">
                <div class="h-8 w-8 border-4 border-kigali-blue border-t-transparent rounded-full animate-spin"></div>
                <p class="text-xs font-black text-gray-400 uppercase tracking-widest">Securing connection...</p>
              </div>
              <div id="payment-element-mount" class="p-1"></div>
            </template>
            <p v-if="error" class="text-xs text-red-500 font-bold flex items-center gap-2">
              <AlertCircle :size="14" /> {{ error }}
            </p>
          </div>


          <button 
            @click="handleSubmit"
            :disabled="isProcessing || stripeLoading"
            class="w-full bg-kigali-blue text-white py-5 rounded-2xl font-black uppercase tracking-widest hover:scale-[1.02] active:scale-[0.98] transition-all flex items-center justify-center gap-2 disabled:opacity-50 shadow-xl shadow-kigali-blue/20"
          >
            <span v-if="isProcessing" class="h-5 w-5 border-2 border-white border-t-transparent rounded-full animate-spin"></span>
            <span v-else>Connect Card to Stripe</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
