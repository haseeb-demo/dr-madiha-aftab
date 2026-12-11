<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

/**
 * Technical Architecture: Single Source of Truth
 * Data is fetched from /api/info.json with defensive fallbacks.
 */
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Normalization Helpers
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const b = computed(() => {
  const data = rawData.value || {}
  return {
    title: cleanString(data.title) || 'Dr Madiha Aftab',
    category: cleanString(data.category) || 'Dentist',
    categories: safeArray<string>(data.categories),
    address: cleanString(data.address),
    phone: cleanString(data.phone),
    email: safeArray<string>(data.emails)?.[0] || '',
    website: cleanString(data.web_site),
    latitude: data.latitude || data.lat,
    longitude: data.longitude || data.longtitude || data.long,
    city: cleanString(data.complete_address?.city) || 'Karachi',
    street: cleanString(data.complete_address?.street),
    postalCode: cleanString(data.complete_address?.postal_code),
    country: cleanString(data.complete_address?.country) || 'PK',
    hours: data.open_hours || {},
    reviewsCount: data.review_count || 0,
    rating: data.review_rating || 0,
    images: safeArray<string>(data.images),
    thumbnail: cleanString(data.thumbnail),
    timezone: cleanString(data.timezone) || 'Asia/Karachi'
  }
})

// SEO & Meta
const pageTitle = computed(() => `${b.value.title} | ${b.value.category} in ${b.value.city}`)
const pageDesc = computed(() => {
  return `Expert dental care by ${b.value.title} in ${b.value.city}. Providing professional dental services, treatments, and oral healthcare at ${b.value.address || 'our Karachi clinic'}.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.street,
      addressLocality: b.value.city,
      postalCode: b.value.postalCode,
      addressCountry: b.value.country
    },
    geo: b.value.latitude && b.value.longitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail || b.value.images?.[0] || undefined
  })
])

// State Management
const isMenuOpen = ref(false)
const mounted = ref(false)
const currentYear = new Date().getFullYear()

onMounted(() => {
  mounted.value = true
})

// Form Handling
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContact = () => {
  if (formData.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.value.name || !formData.value.email || !formData.value.message) {
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${formData.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.value.message}`
  )

  const mailtoUrl = `mailto:${b.value.email || 'dentist@example.com'}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// UI Helpers
const services = [
  { title: 'General Dentistry', desc: 'Routine check-ups, cleanings, and preventive care for the whole family.', icon: 'i-lucide-shield-check' },
  { title: 'Cosmetic Procedures', desc: 'Teeth whitening, veneers, and smile makeovers to enhance your natural look.', icon: 'i-lucide-sparkles' },
  { title: 'Restorative Care', desc: 'Fillings, crowns, and bridges to restore function and health to your teeth.', icon: 'i-lucide-activity' },
  { title: 'Oral Surgery', desc: 'Professional extractions and minor surgical procedures in a safe environment.', icon: 'i-lucide-heart-pulse' }
]

const faqs = [
  { q: 'Where is the clinic located?', a: `We are located at ${b.value.address}. Our clinic is conveniently situated in D.H.A Phase 6, Karachi.` },
  { q: 'How can I book an appointment?', a: `You can book an appointment by calling us directly at ${b.value.phone} or by using our contact form.` },
  { q: 'What dental services do you provide?', a: 'Dr Madiha Aftab provides a comprehensive range of dental services including general check-ups, cosmetic dentistry, fillings, and restorative care.' },
  { q: 'What are your payment options?', a: 'We accept various payment methods. Please contact our reception for details regarding specific insurance providers or payment plans.' }
]

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Location', to: '#location' },
  { label: 'FAQ', to: '#faq' },
  { label: 'Contact', to: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 antialiased selection:bg-teal-100 selection:text-teal-900"
       :style="{
         '--brand': '#0d9488',
         '--brand-dark': '#0f766e',
         '--brand-soft': '#f0fdfa',
         '--brand-ink': '#115e59'
       }">
    
    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:text-teal-600 focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white shadow-sm">
            <UIcon name="i-lucide-stethoscopes" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ link.label }}
          </a>
          <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="teal" variant="solid" size="lg" class="rounded-full font-semibold shadow-md transition-all hover:scale-105 active:scale-95">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button class="flex size-10 items-center justify-center rounded-md text-slate-600 hover:bg-slate-50 md:hidden"
                @click="isMenuOpen = !isMenuOpen"
                :aria-expanded="isMenuOpen"
                aria-controls="mobile-menu">
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white px-4 py-6 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" class="px-2 py-3 text-lg font-medium text-slate-700 transition-colors hover:text-(--brand-ink)" @click="isMenuOpen = false">
              {{ link.label }}
            </a>
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" block color="teal" size="xl" class="mt-4 rounded-xl font-bold">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-50 py-20 lg:py-32">
        <!-- Abstract Background -->
        <div class="absolute inset-0 -z-10 overflow-hidden">
          <div class="absolute -top-24 -left-24 size-96 rounded-full bg-teal-50/50 blur-3xl"></div>
          <div class="absolute -bottom-24 -right-24 size-96 rounded-full bg-blue-50/50 blur-3xl"></div>
        </div>

        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="max-w-2xl">
              <UBadge color="teal" variant="subtle" size="lg" class="mb-6 rounded-full px-4 py-1.5 font-semibold tracking-wide uppercase">
                Expert Dental Care
              </UBadge>
              <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl md:text-7xl lg:text-balance">
                Dedicated to Your <span class="text-(--brand-ink)">Healthy Smile</span>.
              </h1>
              <p class="mt-6 text-lg leading-8 text-slate-600 sm:text-xl lg:text-pretty">
                Experience compassionate, professional dentistry with {{ b.title }}. We combine modern technology with gentle care to provide the best oral healthcare in {{ b.city }}.
              </p>
              
              <div class="mt-10 flex flex-wrap gap-4">
                <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" class="rounded-full bg-(--brand) px-8 font-bold text-white shadow-xl transition-all hover:bg-(--brand-dark) hover:shadow-teal-200/50">
                  Book an Appointment
                </UButton>
                <UButton to="#services" size="xl" variant="ghost" class="rounded-full px-8 font-bold text-slate-700 hover:bg-slate-100">
                  Our Services
                </UButton>
              </div>

              <!-- Social Proof / Trust -->
              <div class="mt-10 flex items-center gap-6 border-t border-slate-200 pt-10">
                <div v-if="b.rating > 0" class="flex flex-col">
                  <span class="text-2xl font-bold text-slate-900">{{ b.rating }}/5</span>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="['size-5', i <= Math.round(b.rating) ? 'fill-current' : 'opacity-30']" />
                  </div>
                  <span class="mt-1 text-xs font-medium text-slate-500 uppercase tracking-widest">Google Rating</span>
                </div>
                <div class="flex flex-col">
                  <span class="text-2xl font-bold text-slate-900">{{ b.city }}</span>
                  <span class="mt-1 text-xs font-medium text-slate-500 uppercase tracking-widest">D.H.A Phase 6</span>
                </div>
                <div class="flex flex-col border-l border-slate-200 pl-6">
                  <span class="text-2xl font-bold text-slate-900">Professional</span>
                  <span class="mt-1 text-xs font-medium text-slate-500 uppercase tracking-widest">Certified Dentist</span>
                </div>
              </div>
            </div>

            <div class="relative hidden lg:block">
              <div class="aspect-square w-full max-w-lg overflow-hidden rounded-3xl bg-white shadow-2xl ring-1 ring-slate-100">
                <div v-if="b.thumbnail" class="h-full w-full">
                  <img :src="b.thumbnail" :alt="b.title" class="h-full w-full object-cover" referrerpolicy="no-referrer" fetchpriority="high">
                </div>
                <!-- Editorial Placeholder for Medical -->
                <div v-else class="flex h-full w-full items-center justify-center bg-linear-to-br from-teal-50 to-white">
                  <UIcon name="i-lucide-heart-pulse" class="size-48 text-teal-200" />
                  <div class="absolute inset-0 bg-linear-to-t from-white/40 to-transparent"></div>
                </div>
              </div>
              <!-- Floating Card -->
              <div class="absolute -right-8 bottom-12 max-w-xs rounded-2xl border border-white bg-white/80 p-6 shadow-2xl backdrop-blur-xl">
                <div class="flex items-center gap-4">
                  <div class="flex size-12 items-center justify-center rounded-full bg-teal-100 text-teal-600">
                    <UIcon name="i-lucide-calendar-days" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">Modern Facilities</p>
                    <p class="text-xs text-slate-500">Advanced dental technology at {{ b.city }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="border-y border-slate-100 bg-white py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Specialization</p>
              <p class="mt-2 text-xl font-bold text-slate-900">{{ b.category }}</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Location</p>
              <p class="mt-2 text-xl font-bold text-slate-900">{{ b.city }}, PK</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Today</p>
              <p class="mt-2 text-xl font-bold text-(--brand-ink)">Open for Consult</p>
            </div>
            <div class="text-center">
              <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Experience</p>
              <p class="mt-2 text-xl font-bold text-slate-900">Premium Care</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col gap-16 lg:flex-row lg:items-center">
            <div class="lg:w-1/2">
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Your Health, Our Priority.
              </h2>
              <div class="mt-8 space-y-6 text-lg leading-relaxed text-slate-600">
                <p>
                  Welcome to the dental practice of <strong>{{ b.title }}</strong>. Located in the heart of {{ b.city }}, we provide a clinical environment that prioritizes patient comfort and advanced dental treatments.
                </p>
                <p>
                  Our practice is built on the foundation of trust, professional excellence, and a commitment to oral health. Whether you require a routine check-up or complex dental procedures, our team is dedicated to providing personalized care tailored to your unique needs.
                </p>
                <div class="grid gap-4 sm:grid-cols-2">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="mt-1 size-5 shrink-0 text-teal-600" />
                    <span class="text-sm font-semibold text-slate-900">Modern Sterilization</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="mt-1 size-5 shrink-0 text-teal-600" />
                    <span class="text-sm font-semibold text-slate-900">Patient-First Care</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="mt-1 size-5 shrink-0 text-teal-600" />
                    <span class="text-sm font-semibold text-slate-900">Flexible Scheduling</span>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-check-circle-2" class="mt-1 size-5 shrink-0 text-teal-600" />
                    <span class="text-sm font-semibold text-slate-900">Central DHA Location</span>
                  </div>
                </div>
              </div>
            </div>
            <div class="grid shrink-0 gap-6 lg:w-1/2 sm:grid-cols-2">
              <div class="rounded-2xl bg-(--brand-soft) p-8 text-center shadow-xs">
                <UIcon name="i-lucide-map-pin" class="mx-auto size-10 text-(--brand-ink)" />
                <h3 class="mt-4 text-lg font-bold text-slate-900">Local Presence</h3>
                <p class="mt-2 text-sm text-slate-600">Proudly serving the community of Karachi from our Shahbaz Commercial clinic.</p>
              </div>
              <div class="rounded-2xl border border-slate-100 bg-white p-8 text-center shadow-xl">
                <UIcon name="i-lucide-smile" class="mx-auto size-10 text-teal-600" />
                <h3 class="mt-4 text-lg font-bold text-slate-900">Gentle Dentistry</h3>
                <p class="mt-2 text-sm text-slate-600">Minimally invasive techniques designed for your comfort and peace of mind.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-slate-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold sm:text-4xl">Our Dental Expertise</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-slate-400">
              Comprehensive oral health solutions provided with precision and care.
            </p>
          </div>

          <div class="mt-20 grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="service in services" :key="service.title" class="group relative rounded-3xl bg-white/5 p-8 transition-all hover:bg-white/10 hover:shadow-2xl">
              <div class="flex size-14 items-center justify-center rounded-2xl bg-teal-500/20 text-teal-400 group-hover:bg-teal-500 group-hover:text-white transition-colors duration-300">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h3 class="mt-6 text-xl font-bold">{{ service.title }}</h3>
              <p class="mt-4 text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="b.images.length >= 3" class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl font-extrabold text-slate-900">Clinical Gallery</h2>
          <div class="mt-12 grid grid-cols-2 gap-4 md:grid-cols-3">
            <div v-for="(img, idx) in b.images.slice(0, 6)" :key="idx" class="aspect-square overflow-hidden rounded-2xl shadow-sm">
              <img :src="img" alt="Dental Practice Gallery" class="h-full w-full object-cover transition-transform duration-500 hover:scale-110" loading="lazy">
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-12 lg:grid-cols-2 lg:items-center">
            <div class="space-y-8">
              <div>
                <h2 class="text-3xl font-extrabold text-slate-900">Find Us in Karachi</h2>
                <p class="mt-4 text-lg text-slate-600">
                  Visit us at our centrally located clinic in D.H.A Phase 6.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-white text-teal-600 shadow-sm ring-1 ring-slate-100">
                    <UIcon name="i-lucide-map-pinned" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 uppercase tracking-wide text-sm">Our Address</p>
                    <p class="mt-1 text-slate-600">{{ b.address }}</p>
                  </div>
                </div>

                <div v-if="b.phone" class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-white text-teal-600 shadow-sm ring-1 ring-slate-100">
                    <UIcon name="i-lucide-phone-call" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900 uppercase tracking-wide text-sm">Call Us Directly</p>
                    <p class="mt-1 text-slate-600">{{ b.phone }}</p>
                  </div>
                </div>
              </div>

              <div class="flex gap-4">
                <UButton v-if="b.address" :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" size="lg" color="black" icon="i-lucide-navigation" class="rounded-full px-6">
                  Get Directions
                </UButton>
              </div>
            </div>

            <div class="relative h-[450px] w-full overflow-hidden rounded-3xl shadow-2xl ring-8 ring-white">
              <iframe
                v-if="b.address"
                class="absolute inset-0 h-full w-full grayscale-[0.2]"
                frameborder="0"
                scrolling="no"
                marginheight="0"
                marginwidth="0"
                :src="`https://maps.google.com/maps?q=${encodeURIComponent(b.address)}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                loading="lazy"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold text-slate-900">Frequently Asked Questions</h2>
            <p class="mt-4 text-slate-600">Quick answers to common questions about our dental services.</p>
          </div>

          <div class="mt-16 space-y-4">
            <details v-for="(faq, idx) in faqs" :key="idx" class="group rounded-2xl border border-slate-100 bg-white transition-all hover:border-teal-200">
              <summary class="flex cursor-pointer list-none items-center justify-between p-6 focus:outline-hidden">
                <span class="text-lg font-bold text-slate-900">{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 transition-transform duration-300 group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 bg-slate-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="overflow-hidden rounded-3xl bg-white shadow-2xl">
            <div class="grid lg:grid-cols-2">
              <!-- Contact Info -->
              <div class="bg-slate-900 p-8 text-white sm:p-12">
                <h2 class="text-3xl font-bold">Get in Touch</h2>
                <p class="mt-4 text-slate-400 text-lg">
                  Reach out today to discuss your dental health or book your next clinical visit.
                </p>

                <div class="mt-12 space-y-8">
                  <div class="flex items-center gap-6">
                    <div class="flex size-12 items-center justify-center rounded-xl bg-white/10 text-teal-400">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-medium uppercase tracking-widest text-slate-500">Call Now</p>
                      <p class="text-lg font-bold">{{ b.phone || '+92 300 2338335' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-6">
                    <div class="flex size-12 items-center justify-center rounded-xl bg-white/10 text-teal-400">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="text-xs font-medium uppercase tracking-widest text-slate-500">Location</p>
                      <p class="text-lg font-bold">{{ b.city }}, PK</p>
                    </div>
                  </div>
                </div>

                <div class="mt-16 rounded-2xl bg-white/5 p-6 border border-white/10">
                  <p class="text-sm font-medium text-slate-400 italic">
                    "A beautiful smile starts with a single visit. We look forward to welcoming you to our clinic."
                  </p>
                </div>
              </div>

              <!-- Contact Form -->
              <div class="p-8 sm:p-12">
                <form @submit.prevent="handleContact" class="grid gap-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="formData.website" type="text" name="website" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid gap-6 sm:grid-cols-2">
                    <div class="flex flex-col gap-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                      <input id="name" v-model="formData.name" type="text" required maxlength="100" class="rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 shadow-xs ring-teal-500 transition-all focus:border-transparent focus:ring-2 focus:outline-hidden" placeholder="Your Name">
                    </div>
                    <div class="flex flex-col gap-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input id="email" v-model="formData.email" type="email" required maxlength="254" class="rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 shadow-xs ring-teal-500 transition-all focus:border-transparent focus:ring-2 focus:outline-hidden" placeholder="email@example.com">
                    </div>
                  </div>

                  <div class="flex flex-col gap-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input id="phone" v-model="formData.phone" type="tel" maxlength="30" class="rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 shadow-xs ring-teal-500 transition-all focus:border-transparent focus:ring-2 focus:outline-hidden" placeholder="+92 ...">
                  </div>

                  <div class="flex flex-col gap-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                    <textarea id="message" v-model="formData.message" required rows="4" maxlength="2000" class="rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-slate-900 shadow-xs ring-teal-500 transition-all focus:border-transparent focus:ring-2 focus:outline-hidden" placeholder="Tell us about your dental needs..."></textarea>
                  </div>

                  <div class="mt-2">
                    <p class="text-xs text-slate-500 mb-4">
                      Note: Submitting this form opens your local email application with a message prepared for {{ b.title }}.
                    </p>
                    <UButton type="submit" size="xl" block color="teal" :loading="formStatus === 'sending'" class="rounded-xl py-4 font-bold uppercase tracking-wider">
                      {{ formStatus === 'sending' ? 'Opening Email app...' : 'Send Message' }}
                    </UButton>
                  </div>

                  <div v-if="formStatus === 'success'" class="rounded-xl bg-teal-50 p-4 text-sm font-medium text-teal-700" aria-live="polite">
                    Thank you! Your email application should have opened. If not, please reach us directly at {{ b.phone }}.
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 py-16">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="flex size-8 items-center justify-center rounded bg-(--brand) text-white">
                <UIcon name="i-lucide-stethoscopes" class="size-5" />
              </div>
              <span class="text-lg font-bold text-slate-900">{{ b.title }}</span>
            </div>
            <p class="text-sm leading-relaxed text-slate-500">
              Professional dental services in {{ b.city }}. Providing gentle and expert oral care for the community.
            </p>
          </div>

          <div>
            <h3 class="font-bold text-slate-900">Quick Links</h3>
            <ul class="mt-6 space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-sm text-slate-500 transition-colors hover:text-(--brand-ink)">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-slate-900">Contact</h3>
            <ul class="mt-6 space-y-4 text-sm text-slate-500">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-slate-400" />
                <span>{{ b.address }}</span>
              </li>
              <li v-if="b.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-slate-400" />
                <span>{{ b.phone }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-slate-900">Hours</h3>
            <p class="mt-6 text-sm text-slate-500 leading-relaxed">
              Mon – Sat: Call for Appointment<br>
              Sun: Closed
            </p>
            <p class="mt-4 text-xs font-semibold text-(--brand-ink) uppercase tracking-widest">
              Available for Consultations
            </p>
          </div>
        </div>

        <div class="mt-16 border-t border-slate-100 pt-8 text-center text-sm text-slate-400">
          <p>&copy; {{ currentYear }} {{ b.title }}. All rights reserved. | Professional Dentist in {{ b.city }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="b.phone" class="fixed bottom-0 left-0 right-0 z-50 border-t border-slate-100 bg-white/95 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] backdrop-blur-md md:hidden">
      <div class="mx-auto flex gap-3 max-w-lg">
        <UButton :to="`tel:${b.phone}`" block color="teal" size="xl" class="flex-1 rounded-xl font-bold shadow-lg" icon="i-lucide-phone">
          Call Now
        </UButton>
        <UButton v-if="b.address" :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" variant="solid" color="black" size="xl" class="flex-1 rounded-xl font-bold shadow-lg" icon="i-lucide-map">
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Properties */
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #115e59;
}

/* Custom transitions for smoother UI */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
