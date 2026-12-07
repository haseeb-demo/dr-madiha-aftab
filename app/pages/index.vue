<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => (rawData.value || {}) as Record<string, any>)

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Dr Madiha Aftab')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Dentist')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 300 2338335')
const bizAddress = computed(() => cleanString(b.value?.address) || 'The Dental District, 58-C Khayaban-e-Shahbaz, D.H.A Phase 6, Karachi, Pakistan')
const bizCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const bizCountry = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
const bizLat = computed(() => Number(b.value?.latitude) || 24.7940194)
const bizLng = computed(() => Number(b.value?.longitude) || Number(b.value?.longtitude) || 67.0480088)

const pageTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in ${bizCity.value}`)
const pageDescription = computed(() => cleanString(b.value?.description) || `${bizTitle.value} provides professional dental care services in ${bizCity.value}. Get in touch for appointments and consultations.`)

useSeoMeta({
  title: pageTitle.value,
  description: pageDescription.value,
  ogTitle: pageTitle.value,
  ogDescription: pageDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle.value,
  twitterDescription: pageDescription.value
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineWebPage({
    name: pageTitle.value
  }),
  defineWebSite({
    name: bizTitle.value
  }),
  defineLocalBusiness({
    name: bizTitle.value,
    image: '',
    telephone: bizPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: bizCity,
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: bizCountry
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: bizLat.value,
      longitude: bizLng.value
    }
  })
])

const mobileMenuOpen = ref(false)
const currentYear = new Date().getFullYear()

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleFormSubmit() {
  if (form.value.website) {
    // Honeypot tripped silently
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened. If it did not, contact us directly.`
    return
  }

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const message = cleanString(form.value.message)
  const phone = cleanString(form.value.phone)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'info@example.com' // fallback since emails is null
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)
  
  const mailtoLink = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoLink
  
  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened with your message ready to send.`
}

const mapEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${bizLat.value},${bizLng.value}&z=15&output=embed`
})

const mapExternalUrl = computed(() => {
  const query = encodeURIComponent(bizAddress.value)
  return `https://www.google.com/maps/search/?api=1&query=${query}`
})
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-teal-100 selection:text-teal-900 font-sans antialiased" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-semibold text-xl tracking-tight text-neutral-900 flex items-center gap-2">
          <span class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
            {{ bizTitle.charAt(0) }}
          </span>
          <span>{{ bizTitle }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#location" class="hover:text-neutral-900 transition-colors">Location</a>
          <a href="#contact" class="hover:text-neutral-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-900 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton :to="`tel:${bizPhone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2 rounded-xl">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden"
          aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-neutral-700">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-neutral-700">Services</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-base font-medium text-neutral-700">Location</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-base font-medium text-neutral-700">Contact</a>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a v-if="bizPhone" :href="`tel:${bizPhone}`" class="flex items-center gap-2 text-sm font-semibold text-neutral-900">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton :to="`tel:${bizPhone}`" color="neutral" variant="solid" class="bg-(--brand) text-white font-medium justify-center w-full py-2.5 rounded-xl">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-(--brand-soft)/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Professional {{ bizCategory }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                {{ bizTitle }}
              </h1>
              <p class="text-lg text-neutral-600 max-w-2xl text-pretty">
                Providing exceptional dental care and patient-focused treatments in {{ bizCity }}. Experience comfortable, professional dental services tailored to your needs.
              </p>
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <UButton :to="`tel:${bizPhone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3.5 rounded-xl justify-center shadow-xs">
                  <UIcon name="i-lucide-calendar" class="size-5 mr-2" />
                  Schedule Consultation
                </UButton>
                <UButton to="#location" color="neutral" variant="outline" class="border-neutral-300 hover:bg-neutral-50 text-neutral-700 font-medium px-6 py-3.5 rounded-xl justify-center">
                  <UIcon name="i-lucide-map-pin" class="size-5 mr-2 text-neutral-500" />
                  Get Directions
                </UButton>
              </div>
              <div class="pt-6 border-t border-neutral-200/60 flex items-center gap-6 text-sm text-neutral-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ bizCity }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand)" />
                  <span>Professional Care</span>
                </div>
              </div>
            </div>
            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden shadow-xl bg-white border border-neutral-100 p-8">
                <div class="space-y-6">
                  <div class="size-16 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-stethoscope" class="size-8" />
                  </div>
                  <div>
                    <h3 class="text-xl font-bold text-neutral-900">Patient-First Practice</h3>
                    <p class="text-sm text-neutral-600 mt-2">
                      Dedicated to maintaining your oral health with state-of-the-art techniques in a welcoming environment.
                    </p>
                  </div>
                  <div class="space-y-3 pt-4 border-t border-neutral-100 text-sm">
                    <div class="flex items-center justify-between">
                      <span class="text-neutral-500">Location</span>
                      <span class="font-medium text-neutral-900 text-right truncate max-w-[200px]">{{ bizCity }}</span>
                    </div>
                    <div class="flex items-center justify-between">
                      <span class="text-neutral-500">Direct Contact</span>
                      <span class="font-medium text-neutral-900">{{ bizPhone }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="border-y border-neutral-100 bg-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Specialty</p>
              <p class="text-lg font-bold text-neutral-900">{{ bizCategory }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Area</p>
              <p class="text-lg font-bold text-neutral-900">{{ bizCity }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Direct Phone</p>
              <p class="text-lg font-bold text-neutral-900">{{ bizPhone }}</p>
            </div>
            <div class="space-y-1">
              <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Practice Status</p>
              <p class="text-lg font-bold text-teal-600 flex items-center gap-1.5">
                <span class="size-2 rounded-full bg-teal-500 inline-block"></span>
                Active Practice
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">About the Practice</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                {{ bizTitle }} is a professional {{ bizCategory.toLowerCase() }} practice located in {{ bizAddress }}. Dedicated to providing thorough dental assessments, preventative care, and specialized treatments in a comfortable and hygienic environment.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm text-neutral-700">Comprehensive dental examinations and diagnostics</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm text-neutral-700">Patient-centered care focused on comfort and long-term oral hygiene</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm text-neutral-700">Conveniently situated in the medical district of {{ bizCity }}</span>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-neutral-50 rounded-3xl p-8 border border-neutral-100 space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Quick Practice Overview</h3>
                <div class="divide-y divide-neutral-200/60 text-sm">
                  <div class="py-3 flex justify-between items-center">
                    <span class="text-neutral-500">Practice Name</span>
                    <span class="font-medium text-neutral-900">{{ bizTitle }}</span>
                  </div>
                  <div class="py-3 flex justify-between items-center">
                    <span class="text-neutral-500">Primary Field</span>
                    <span class="font-medium text-neutral-900">{{ bizCategory }}</span>
                  </div>
                  <div class="py-3 flex justify-between items-center">
                    <span class="text-neutral-500">Contact Number</span>
                    <span class="font-medium text-neutral-900">{{ bizPhone }}</span>
                  </div>
                  <div class="py-3 flex justify-between items-center">
                    <span class="text-neutral-500">City / Region</span>
                    <span class="font-medium text-neutral-900">{{ bizCity }}</span>
                  </div>
                </div>
                <div class="pt-2">
                  <UButton :to="`tel:${bizPhone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium w-full py-3 rounded-xl justify-center">
                    Call for Appointment
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">Professional Dental Services</h2>
            <p class="text-neutral-600">Expert dental healthcare designed to maintain and improve your oral wellness.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white rounded-2xl p-8 border border-neutral-100 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-neutral-900">Preventative Dentistry</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Regular examinations, professional cleaning, and diagnostic evaluations to keep your teeth and gums healthy.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-neutral-100 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-neutral-900">Restorative Care</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Treatments and procedures designed to restore dental function, aesthetics, and overall oral health.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-neutral-100 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-neutral-900">Consultation & Advice</h3>
              <p class="text-sm text-neutral-600 leading-relaxed">
                Personalized consultations to discuss treatment options, hygiene practices, and preventative care plans.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Visit Our Practice</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">Conveniently Located</h2>
              <p class="text-neutral-600 leading-relaxed">
                Find our dental clinic easily in {{ bizCity }}. We look forward to welcoming you to our practice.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Address</p>
                    <p class="text-sm font-medium text-neutral-900 mt-0.5">{{ bizAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold uppercase tracking-wider text-neutral-400">Phone</p>
                    <a :href="`tel:${bizPhone}`" class="text-sm font-medium text-(--brand) hover:underline mt-0.5 block">{{ bizPhone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton :to="mapExternalUrl" target="_blank" rel="noopener noreferrer" color="neutral" variant="outline" class="border-neutral-300 hover:bg-neutral-50 text-neutral-700 font-medium px-6 py-3 rounded-xl">
                  <UIcon name="i-lucide-external-link" class="size-4 mr-2" />
                  Open in Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-neutral-200/80 shadow-sm h-[400px] bg-neutral-100 relative">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Practice Location Map"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Get In Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">Contact Us</h2>
            <p class="text-neutral-600">Reach out for appointments, inquiries, or dental consultations.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact info card -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white rounded-3xl p-8 border border-neutral-100 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-neutral-900">Practice Details</h3>
                
                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-building-2" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <p class="font-medium text-neutral-900">{{ bizTitle }}</p>
                      <p class="text-neutral-500">{{ bizCategory }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <p class="font-medium text-neutral-900">Address</p>
                      <p class="text-neutral-500 mt-0.5">{{ bizAddress }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                    <div>
                      <p class="font-medium text-neutral-900">Phone</p>
                      <a :href="`tel:${bizPhone}`" class="text-(--brand) font-medium hover:underline mt-0.5 block">{{ bizPhone }}</a>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-neutral-100">
                  <UButton :to="`tel:${bizPhone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium w-full py-3 rounded-xl justify-center">
                    Call Now
                  </UButton>
                </div>
              </div>
            </div>

            <!-- Contact form -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 sm:p-10 border border-neutral-100 shadow-xs">
                <form @submit.prevent="handleFormSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-medium text-neutral-700">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-white text-neutral-900"
                        placeholder="John Doe"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-medium text-neutral-700">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-white text-neutral-900"
                        placeholder="john@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-medium text-neutral-700">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="form.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-white text-neutral-900"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-medium text-neutral-700">Message / Inquiry <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm bg-white text-neutral-900 resize-y"
                      placeholder="Please let us know how we can assist you..."
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm" aria-live="polite">
                    {{ formMessage }}
                  </div>
                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-800 text-sm" aria-live="polite">
                    {{ formMessage }}
                  </div>

                  <div class="space-y-3">
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium transition-colors shadow-xs flex items-center justify-center gap-2 cursor-pointer disabled:opacity-50"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Send Message</span>
                    </button>
                    <p class="text-xs text-neutral-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="space-y-4 md:col-span-2">
            <h3 class="text-white font-semibold text-lg flex items-center gap-2">
              <span class="size-7 rounded-lg bg-(--brand) text-white flex items-center justify-center text-sm font-bold">
                {{ bizTitle.charAt(0) }}
              </span>
              <span>{{ bizTitle }}</span>
            </h3>
            <p class="text-sm text-neutral-400 max-w-sm">
              Professional {{ bizCategory.toLowerCase() }} services in {{ bizCity }}. Dedicated to patient care and oral health excellence.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-white text-sm font-semibold tracking-wider uppercase">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white text-sm font-semibold tracking-wider uppercase">Contact Information</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="bizPhone">
                <a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">{{ bizPhone }}</a>
              </li>
              <li>{{ bizCity }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row items-center justify-between text-xs">
          <p>&copy; {{ currentYear }} {{ bizTitle }}. All rights reserved.</p>
          <p class="mt-4 sm:mt-0">Professional {{ bizCategory }} Practice</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <UButton :to="`tel:${bizPhone}`" color="neutral" variant="outline" class="flex-1 justify-center border-neutral-300 text-neutral-800 font-medium py-2.5 rounded-xl text-sm">
        <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
        Call Us
      </UButton>
      <UButton :to="`tel:${bizPhone}`" color="neutral" variant="solid" class="flex-1 justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-2.5 rounded-xl text-sm">
        <UIcon name="i-lucide-calendar" class="size-4 mr-2" />
        Book Now
      </UButton>
    </div>
  </div>
</template>
