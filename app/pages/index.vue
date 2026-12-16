<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value)

const language = computed(() => 'en')

useHead({
  htmlAttrs: {
    lang: language.value,
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${b.value?.title || 'Pioneers Law Firm'} | Legal Services in Lahore`,
  description: `Professional and ethical legal services in Lahore. ${b.value?.title || 'Pioneers Law Firm'} provides dedicated legal assistance. Rated 5.0 stars by our clients.`,
  ogTitle: `${b.value?.title || 'Pioneers Law Firm'} | Legal Services in Lahore`,
  ogDescription: `Professional and ethical legal services in Lahore. ${b.value?.title || 'Pioneers Law Firm'} provides dedicated legal assistance.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Pioneers Law Firm'} | Legal Services in Lahore`,
  twitterDescription: `Professional and ethical legal services in Lahore. ${b.value?.title || 'Pioneers Law Firm'} provides dedicated legal assistance.`
})

// Mandatory OG Images
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)

// Helper: normalization
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (result && result.toLowerCase() !== 'n/a') ? result : ''
}

const formattedAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return b.value?.address || ''
  return [addr.street, addr.borough, addr.city, addr.country].filter(Boolean).join(', ')
})

// Form State
const form = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const honeypot = ref('')

function submitForm() {
  if (honeypot.value) return
  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'info@pioneerslawfirm.com'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  formStatus.value = 'success'
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <a href="#home" class="text-xl font-bold text-gray-900 tracking-tight">{{ b?.title }}</a>
        
        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white rounded-md hover:bg-(--brand-dark)">Contact Us</a>
        </div>

        <!-- Mobile Menu Button -->
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <!-- Mobile Nav -->
      <div v-if="isMenuOpen" class="md:hidden absolute top-full w-full bg-white border-b border-gray-100 p-6 flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#services" @click="isMenuOpen = false">Services</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMenuOpen = false" class="text-(--brand) font-bold">Contact Us</a>
      </div>
    </header>

    <main id="home">
      <!-- Hero -->
      <section class="relative py-24 md:py-32 px-6 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto text-center">
          <h1 class="text-4xl md:text-6xl font-bold text-gray-900 mb-6 text-balance">Trusted Legal Expertise in Lahore</h1>
          <p class="text-lg md:text-xl text-gray-600 mb-10 text-balance">Providing ethical, client-focused legal counsel for your complex matters. Your reliable partner in navigating the Pakistani legal system.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a href="#contact" class="px-8 py-4 bg-(--brand) text-white rounded-lg font-semibold hover:bg-(--brand-dark)">Book Consultation</a>
            <a :href="`tel:${b?.phone}`" class="px-8 py-4 bg-white text-(--brand) border border-(--brand) rounded-lg font-semibold hover:bg-gray-50">Call {{ b?.phone }}</a>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-6 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <div class="text-2xl font-bold text-(--brand)">{{ b?.review_rating || '5.0' }}</div>
            <div class="text-sm text-gray-500">Google Rating</div>
          </div>
          <div class="text-center">
            <div class="text-2xl font-bold text-(--brand)">{{ b?.review_count || '2+' }}</div>
            <div class="text-sm text-gray-500">Client Reviews</div>
          </div>
          <div class="text-center">
            <div class="text-2xl font-bold text-(--brand)">Lahore</div>
            <div class="text-sm text-gray-500">Operating Area</div>
          </div>
          <div class="text-center">
            <div class="text-2xl font-bold text-(--brand)">Mon-Sat</div>
            <div class="text-sm text-gray-500">Open 8AM - 5PM</div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 max-w-7xl mx-auto px-6 grid md:grid-cols-2 gap-16 items-center">
        <div>
          <h2 class="text-3xl font-bold mb-6">Ethical and Hardworking Counsel</h2>
          <p class="text-gray-600 mb-6">At {{ b?.title }}, we believe that legal representation should be built on a foundation of loyalty, ethics, and deep professional experience. We specialize in navigating the complexities of the legal system, ensuring that every client receives personalized attention and honest, transparent advice.</p>
          <p class="text-gray-600">Our approach is driven by a commitment to fulfilling responsibilities without greed, strictly following rules and regulations, and prioritizing the long-term success of those we represent.</p>
        </div>
        <div class="bg-(--brand-soft) p-8 rounded-2xl border border-(--brand-ink)/10">
          <UIcon name="i-lucide-scale" class="size-12 text-(--brand) mb-6" />
          <h3 class="text-xl font-bold mb-4">Our Commitment</h3>
          <ul class="space-y-4">
            <li class="flex gap-3"><UIcon name="i-lucide-check" class="text-(--brand)" /> Practical legal advice</li>
            <li class="flex gap-3"><UIcon name="i-lucide-check" class="text-(--brand)" /> Ethical and honest communication</li>
            <li class="flex gap-3"><UIcon name="i-lucide-check" class="text-(--brand)" /> Client-focused solutions</li>
          </ul>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-6">
          <h2 class="text-3xl font-bold text-center mb-16">Selected Client Reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in b?.user_reviews" :key="review.review_id" class="bg-white p-8 rounded-xl shadow-sm border border-gray-100">
              <div class="flex gap-4 mb-4">
                <div class="size-12 bg-gray-200 rounded-full overflow-hidden">
                  <img :src="review.ProfilePicture" alt="" referrerpolicy="no-referrer" />
                </div>
                <div>
                  <div class="font-bold">{{ review.Name }}</div>
                  <div class="text-sm text-gray-500">{{ review.When }}</div>
                </div>
              </div>
              <p class="text-gray-600 italic">"{{ review.text_original }}"</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-24 max-w-7xl mx-auto px-6">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Our Office</h2>
            <p class="text-gray-600 mb-8">If you require legal advice or representation, please reach out. We respond to enquiries promptly.</p>
            
            <div class="space-y-6">
              <div class="flex gap-4">
                <UIcon name="i-lucide-map-pin" class="text-(--brand) size-6" />
                <span>{{ formattedAddress }}</span>
              </div>
              <div class="flex gap-4">
                <UIcon name="i-lucide-phone" class="text-(--brand) size-6" />
                <a :href="`tel:${b?.phone}`" class="hover:text-(--brand)">{{ b?.phone }}</a>
              </div>
            </div>
          </div>

          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm">
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-3 border rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-3 border rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required rows="4" class="w-full p-3 border rounded-md"></textarea>
            </div>
            <!-- Honeypot -->
            <input v-model="honeypot" tabindex="-1" class="hidden" aria-hidden="true" />
            
            <button type="submit" class="w-full py-4 bg-(--brand) text-white rounded-lg font-bold hover:bg-(--brand-dark)">Send Enquiry</button>
            <p class="text-xs text-gray-400 mt-4 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 bg-gray-900 text-gray-400 text-center text-sm">
      <div class="max-w-7xl mx-auto px-6">
        <p class="font-bold text-white mb-2">{{ b?.title }}</p>
        <p class="mb-4">{{ b?.title }} provides dedicated and ethical legal services in Lahore.</p>
        <p>&copy; {{ currentYear }} All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
