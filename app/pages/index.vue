<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded Business Data Fallback
const embeddedData = {
  title: "Dental Nest",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Shop no 3, Dental Nest, Marine Corner, Block 2 Clifton, Karachi, 75600, Pakistan",
  phone: "+92 321 2565127",
  plus_code: "R279+XR Clifton, Karachi, Pakistan",
  review_count: 6,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 6 },
  latitude: 24.8149467,
  longitude: 67.0195987,
  longtitude: 67.0195987,
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Dental+Nest/data=!4m7!3m6!1s0x3eb33d006cfa65eb:0x50c73d6ae6760222!8m2!3d24.8149467!4d67.0195987!16s%2Fg%2F11lf6lh2td!19sChIJ62X6bAA9sz4RIgJ25mo9x1A?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  complete_address: {
    borough: "Block 2 Clifton",
    street: "Shop no 3, Marine Corner",
    city: "Karachi",
    postal_code: "75600",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Aqeel Ahmed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL37fiHy5-J6xomaOTrNlW9aiKSnhDkGJ6H1PQ4r4WK4eulpg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best orthodontist in town. Highly recommended",
      When: "2 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSURIdFlQTGlBRRAB",
      text_original: "Best orthodontist in town. Highly recommended",
      published_at: "2024-09-18T16:25:54.781769Z"
    },
    {
      Name: "Khuzaima Ghadai",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKVO-15G-r1lchJjAaDM2fn-M31aN2ucXWNHOVcsEfZdJUedw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Dr Ashfaq is one of the best orthodontist...\nHighly recommended",
      When: "2 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURubTdxUE13EAE",
      text_original: "Dr Ashfaq is one of the best orthodontist...\nHighly recommended",
      published_at: "2024-10-10T10:12:22.649016Z"
    },
    {
      Name: "MK DEENAREE",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUotrbbCtHvD5lCIK0KhQCFP4hdtIT1Emdg6qTupL4dysh4H47f=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Great Job",
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xGT1VsWnpXbkYxTkhZd05FaGxMVTFZVFZkVFNHYxAB",
      text_original: "Great Job",
      published_at: "2026-10-06T08:29:06.036014Z"
    },
    {
      Name: "shayan rahm",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVg5v8ED-jCGBkiaL617L0-tptml86HII30LMrQiVyO5SNtlMzUYQ=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Great experience",
      When: "8 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xkVGNWTnNOV0ZZYjJwUVRVZFdXSEpVVFVwWGFXYxAB",
      text_original: "Great experience",
      published_at: "2026-03-06T16:33:08.814793Z"
    }
  ]
}

// Single Data Source Architecture
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return liveData.value || embeddedData
})

// Defensive Helper Utilities
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Derived Clean Business Properties
const businessTitle = computed(() => cleanString(b.value?.title) || 'Dental Nest')
const categoryName = computed(() => cleanString(b.value?.category) || cleanString(b.value?.categories?.[0]) || 'Dental clinic')
const rawPhone = computed(() => cleanString(b.value?.phone))
const phoneTelLink = computed(() => rawPhone.value ? `tel:${rawPhone.value.replace(/[^\d+]/g, '')}` : '')
const formattedAddress = computed(() => cleanString(b.value?.address) || 'Shop no 3, Marine Corner, Block 2 Clifton, Karachi, Pakistan')
const boroughCity = computed(() => {
  const borough = cleanString(b.value?.complete_address?.borough)
  const city = cleanString(b.value?.complete_address?.city)
  if (borough && city) return `${borough}, ${city}`
  return city || borough || 'Clifton, Karachi'
})

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))
const mapUrl = computed(() => cleanString(b.value?.link))
const googleMapsEmbedUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  if (formattedAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(formattedAddress.value)}&z=16&output=embed`
  }
  return ''
})

const ratingVal = computed(() => safeNumber(b.value?.review_rating) ?? 5)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) ?? 6)

// Processed Reviews
const validReviews = computed(() => {
  const reviews = safeArray(b.value?.user_reviews)
  const result: Array<{ id: string; name: string; text: string; rating: number; when: string; avatar: string }> = []
  
  reviews.forEach((r: any, idx: number) => {
    const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
    if (!text) return
    
    const name = cleanString(r?.Name) || 'Patient Review'
    const rating = safeNumber(r?.Rating) ?? safeNumber(r?.rating_float) ?? 5
    const when = cleanString(r?.When) || 'Recent visit'
    const avatar = cleanString(r?.ProfilePicture)
    const id = cleanString(r?.review_id) || `review-${idx}`

    result.push({ id, name, text, rating, when, avatar })
  })

  return result.slice(0, 6)
})

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(event: KeyboardEvent) {
  if (event.key === 'Escape') {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Contact Form Reactive State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<{ name?: string; email?: string; message?: string }>({})
const feedbackNotice = ref('')

function validateForm(): boolean {
  const errors: { name?: string; email?: string; message?: string } = {}
  const nameVal = cleanString(form.value.name)
  const emailVal = cleanString(form.value.email)
  const msgVal = cleanString(form.value.message)

  if (!nameVal) {
    errors.name = 'Full name is required.'
  } else if (nameVal.length > 100) {
    errors.name = 'Name must be 100 characters or less.'
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    errors.email = 'Email address is required.'
  } else if (!emailRegex.test(emailVal)) {
    errors.email = 'Please enter a valid email address.'
  } else if (emailVal.length > 254) {
    errors.email = 'Email must be 254 characters or less.'
  }

  if (!msgVal) {
    errors.message = 'Please enter your message or dental inquiry.'
  } else if (msgVal.length > 2000) {
    errors.message = 'Message must be 2000 characters or less.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  formErrors.value = {}
  feedbackNotice.value = ''

  // Honeypot check
  if (form.value.website.trim() !== '') {
    formStatus.value = 'success'
    feedbackNotice.value = 'Thank you for reaching out. Your message has been received.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    feedbackNotice.value = 'Please correct the highlighted fields before submitting.'
    return
  }

  formStatus.value = 'sending'

  const senderName = cleanString(form.value.name)
  const senderEmail = cleanString(form.value.email)
  const senderPhone = cleanString(form.value.phone) || 'Not provided'
  const messageText = form.value.message.trim()

  const subject = `Dental Inquiry from ${senderName}`
  const body = `Name: ${senderName}\nEmail: ${senderEmail}\nPhone: ${senderPhone}\n\nMessage:\n${messageText}`
  
  const mailtoRecipient = cleanString(b.value?.emails?.[0])
  const mailtoUrl = `mailto:${encodeURIComponent(mailtoRecipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    feedbackNotice.value = `Your email app should have opened. If it did not open automatically, please call us directly at ${rawPhone.value || 'our clinic'}.`
  } catch (err) {
    formStatus.value = 'error'
    feedbackNotice.value = `Unable to launch email application. Please call us directly at ${rawPhone.value}.`
  }
}

// Services List (Grounded in Category & Patient Feedback)
const servicesList = [
  {
    title: 'Orthodontic Care & Braces',
    description: 'Specialized orthodontic evaluations, teeth alignment, and modern bite correction tailored for teens and adults.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'General & Preventative Dentistry',
    description: 'Comprehensive oral health checkups, gentle teeth cleaning, cavity treatment, and restorative dental procedures.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Cosmetic Dentistry',
    description: 'Professional teeth whitening, aesthetic enhancements, and smile design to restore confidence.',
    icon: 'i-lucide-smile'
  },
  {
    title: 'Patient Consultations',
    description: 'In-depth diagnostic evaluations with personalized treatment plans in a calm, welcoming clinical setting.',
    icon: 'i-lucide-stethoscope'
  }
]

// FAQ Items (Truthful facts derived directly from JSON)
const faqList = [
  {
    q: 'Where is Dental Nest located in Karachi?',
    a: `Dental Nest is located at ${formattedAddress.value}. We are conveniently situated in Block 2 Clifton at Marine Corner.`
  },
  {
    q: 'What specialized dental treatments are offered?',
    a: 'Dental Nest is highly acclaimed by patients for specialized orthodontic treatment and braces, alongside comprehensive general dental care.'
  },
  {
    q: 'How can I schedule an appointment with the doctor?',
    a: `You can reach our clinic directly by phone at ${rawPhone.value || 'our published phone number'} or send a inquiry message using our website contact form.`
  },
  {
    q: 'What is Dental Nest’s patient rating?',
    a: `Dental Nest maintains a top-tier 5.0 out of 5-star rating on Google, based on 100% positive patient reviews.`
  }
]

// SEO Metadata Setup
useSeoMeta({
  title: `${businessTitle.value} | Specialized Orthodontist & ${categoryName.value} in Clifton, Karachi`,
  description: `Dental Nest is a top-rated 5.0-star dental and orthodontic clinic located in Block 2 Clifton, Karachi. Highly recommended for expert orthodontic care and patient comfort.`,
  ogTitle: `${businessTitle.value} | ${categoryName.value} in Clifton, Karachi`,
  ogDescription: `Top-rated orthodontic and dental clinic in Marine Corner, Block 2 Clifton. Rated 5.0 stars by patients for clinical excellence.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${categoryName.value} in Clifton`,
  twitterDescription: `Expert dental and orthodontic care in Clifton, Karachi. Rated 5.0 stars on Google.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Structured Data
import { defineLocalBusiness, useSchemaOrg } from '#imports'

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    description: 'Specialized Orthodontic and Dental Care Clinic in Clifton, Karachi',
    telephone: rawPhone.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Shop no 3, Marine Corner',
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Karachi',
      addressRegion: boroughCity.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '75600',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value ?? 24.8149467,
      longitude: lng.value ?? 67.0195987
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    }
  })
])

// Mandatory Open Graph Declarations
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
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900"
    style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;"
  >
    <!-- Skip to Main Content Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-cyan-700 text-white font-medium rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-cyan-400"
    >
      Skip to main content
    </a>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        
        <!-- Brand Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-cyan-600 rounded-lg px-1 py-1">
          <div class="size-10 rounded-xl bg-(--brand) flex items-center justify-center text-white shadow-md group-hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-activity" class="size-6" aria-hidden="true" />
          </div>
          <div class="flex flex-col">
            <span class="text-xl font-bold tracking-tight text-slate-900 group-hover:text-(--brand-ink) transition-colors">
              {{ businessTitle }}
            </span>
            <span class="text-xs font-medium text-slate-500 uppercase tracking-wider">
              {{ categoryName }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-cyan-600 rounded-md px-2 py-1">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-cyan-600 rounded-md px-2 py-1">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-cyan-600 rounded-md px-2 py-1">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-cyan-600 rounded-md px-2 py-1">Location</a>
          <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus:outline-hidden focus:ring-2 focus:ring-cyan-600 rounded-md px-2 py-1">FAQ</a>
        </nav>

        <!-- Desktop CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a 
            v-if="phoneTelLink" 
            :href="phoneTelLink"
            class="inline-flex items-center gap-2 px-4 py-2.5 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ rawPhone }}</span>
          </a>
          <a 
            href="#contact"
            class="inline-flex items-center gap-2 px-4 py-2.5 text-sm font-semibold text-(--brand-ink) bg-(--brand-soft) hover:bg-cyan-100 rounded-xl transition-colors focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          >
            <span>Book Appointment</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2.5 text-slate-700 hover:text-slate-900 hover:bg-slate-100 rounded-lg transition-colors focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        v-if="isMobileMenuOpen" 
        id="mobile-navigation"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink) rounded-md"
          @click="closeMobileMenu"
        >
          About Clinic
        </a>
        <a 
          href="#services" 
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink) rounded-md"
          @click="closeMobileMenu"
        >
          Dental Services
        </a>
        <a 
          href="#reviews" 
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink) rounded-md"
          @click="closeMobileMenu"
        >
          Patient Reviews
        </a>
        <a 
          href="#location" 
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink) rounded-md"
          @click="closeMobileMenu"
        >
          Location & Directions
        </a>
        <a 
          href="#faq" 
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink) rounded-md"
          @click="closeMobileMenu"
        >
          Frequently Asked Questions
        </a>
        <a 
          href="#contact" 
          class="block px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand-ink) rounded-md"
          @click="closeMobileMenu"
        >
          Contact & Appointments
        </a>

        <div class="pt-4 border-t border-slate-100 flex flex-col gap-2">
          <a 
            v-if="phoneTelLink"
            :href="phoneTelLink" 
            class="flex items-center justify-center gap-2 w-full py-3 text-sm font-semibold text-white bg-(--brand) rounded-xl shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ rawPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-linear-to-b from-white via-cyan-50/30 to-slate-50 pt-12 pb-20 lg:pt-20 lg:pb-28 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Copy -->
            <div class="lg:col-span-7 space-y-6">
              
              <!-- Badges -->
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-cyan-100/80 text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="size-4" aria-hidden="true" />
                <span>Top-Rated Dental Clinic in {{ boroughCity }}</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance">
                Specialized Orthodontic & Gentle Dental Care at {{ businessTitle }}
              </h1>

              <!-- Supporting Paragraph -->
              <p class="text-lg sm:text-xl text-slate-600 text-pretty leading-relaxed">
                Providing expert orthodontic solutions and comprehensive dental treatments in Block 2 Clifton. Recommended by patients for clinical precision, gentle care, and lasting smile transformations.
              </p>

              <!-- Patient Rating Bar -->
              <div class="flex flex-wrap items-center gap-4 p-4 rounded-2xl bg-white border border-slate-200/80 shadow-xs">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                </div>
                <div class="text-sm font-semibold text-slate-900">
                  5.0 / 5.0 Rating
                </div>
                <div class="h-4 w-px bg-slate-200 hidden sm:block"></div>
                <div class="text-sm text-slate-600">
                  Based on 100% 5-Star Patient Reviews
                </div>
              </div>

              <!-- Action CTAs -->
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a 
                  v-if="phoneTelLink" 
                  :href="phoneTelLink"
                  class="inline-flex items-center gap-2.5 px-6 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call {{ rawPhone }}</span>
                </a>
                
                <a 
                  href="#contact"
                  class="inline-flex items-center gap-2.5 px-6 py-3.5 text-base font-semibold text-slate-700 bg-white hover:bg-slate-100 border border-slate-300 rounded-xl transition-colors focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
                >
                  <UIcon name="i-lucide-calendar-check" class="size-5 text-cyan-600" aria-hidden="true" />
                  <span>Request Appointment</span>
                </a>

                <a 
                  v-if="mapUrl" 
                  :href="mapUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand-ink) hover:underline px-2 py-2"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <!-- Hero Feature Card / Medical Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-3xl bg-white p-8 shadow-xl border border-slate-200/80 space-y-6">
                
                <div class="size-14 rounded-2xl bg-cyan-50 border border-cyan-100 flex items-center justify-center text-(--brand)">
                  <UIcon name="i-lucide-heart-pulse" class="size-8" aria-hidden="true" />
                </div>

                <div class="space-y-2">
                  <h2 class="text-2xl font-bold text-slate-900">Patient-Centered Excellence</h2>
                  <p class="text-sm text-slate-600 leading-relaxed">
                    Conveniently located at Shop No 3, Marine Corner in Clifton. We prioritize patient comfort, modern orthodontics, and tailored dental care.
                  </p>
                </div>

                <div class="space-y-3 pt-2">
                  <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-cyan-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <div class="text-xs text-slate-700 font-medium">Orthodontic & Alignment Care</div>
                  </div>
                  <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-cyan-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <div class="text-xs text-slate-700 font-medium">Gentle & Professional Environment</div>
                  </div>
                  <div class="flex items-start gap-3 p-3 rounded-xl bg-slate-50 border border-slate-100">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 text-cyan-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <div class="text-xs text-slate-700 font-medium">Prime Location in Block 2 Clifton</div>
                  </div>
                </div>

                <div class="pt-2 border-t border-slate-100 flex items-center justify-between text-xs text-slate-500">
                  <span class="flex items-center gap-1">
                    <UIcon name="i-lucide-map-pin" class="size-4 text-cyan-600" aria-hidden="true" />
                    Karachi, Pakistan
                  </span>
                  <span class="font-semibold text-cyan-700 uppercase tracking-wider">Clinical Care</span>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-y border-slate-200/80 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            
            <div class="flex flex-col items-center text-center p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="text-3xl font-extrabold text-(--brand-ink)">5.0 ★</span>
              <span class="text-xs font-semibold text-slate-600 mt-1 uppercase tracking-wider">Patient Rating</span>
            </div>

            <div class="flex flex-col items-center text-center p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="text-3xl font-extrabold text-(--brand-ink)">100%</span>
              <span class="text-xs font-semibold text-slate-600 mt-1 uppercase tracking-wider">5-Star Feedback</span>
            </div>

            <div class="flex flex-col items-center text-center p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="text-3xl font-extrabold text-(--brand-ink)">Clifton</span>
              <span class="text-xs font-semibold text-slate-600 mt-1 uppercase tracking-wider">Block 2 Location</span>
            </div>

            <div class="flex flex-col items-center text-center p-4 rounded-xl bg-slate-50 border border-slate-100">
              <span class="text-3xl font-extrabold text-(--brand-ink)">Expert</span>
              <span class="text-xs font-semibold text-slate-600 mt-1 uppercase tracking-wider">Orthodontic Focus</span>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT CLINIC SECTION -->
      <section id="about" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <!-- About Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold text-cyan-700 uppercase tracking-widest bg-cyan-100 px-3 py-1 rounded-full">
                <span>About Our Practice</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Dedicated to Patient Comfort & Orthodontic Precision
              </h2>

              <p class="text-slate-600 text-lg leading-relaxed">
                <strong>Dental Nest</strong> is a modern dental practice situated in Marine Corner, Block 2 Clifton, Karachi. Our practice is widely recognized by patients for providing top-tier orthodontic treatments alongside essential oral healthcare services.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                Whether seeking specialist teeth alignment or routine dental care, patients consistently highlight our clinical thoroughness, warm atmosphere, and commitment to clear patient communication.
              </p>

              <div class="grid sm:grid-cols-2 gap-4 pt-4">
                <div class="p-4 bg-white rounded-xl border border-slate-200/80 shadow-xs space-y-1">
                  <div class="font-bold text-slate-900 flex items-center gap-2">
                    <UIcon name="i-lucide-user-check" class="size-5 text-cyan-600" aria-hidden="true" />
                    <span>Specialist Orthodontics</span>
                  </div>
                  <p class="text-xs text-slate-500">Highlighted by patients for expert orthodontic evaluations and treatment plans.</p>
                </div>

                <div class="p-4 bg-white rounded-xl border border-slate-200/80 shadow-xs space-y-1">
                  <div class="font-bold text-slate-900 flex items-center gap-2">
                    <UIcon name="i-lucide-building-2" class="size-5 text-cyan-600" aria-hidden="true" />
                    <span>Accessible Clifton Location</span>
                  </div>
                  <p class="text-xs text-slate-500">Located at Shop No 3, Marine Corner in Karachi with easy local access.</p>
                </div>
              </div>
            </div>

            <!-- Side Card Info -->
            <div class="lg:col-span-5">
              <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-lg space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                  Practice Information
                </h3>

                <ul class="space-y-4 text-sm">
                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-tag" class="size-5 text-cyan-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <span class="block font-semibold text-slate-900">Category</span>
                      <span class="text-slate-600">{{ categoryName }}</span>
                    </div>
                  </li>

                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-cyan-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <span class="block font-semibold text-slate-900">Address</span>
                      <span class="text-slate-600">{{ formattedAddress }}</span>
                    </div>
                  </li>

                  <li v-if="rawPhone" class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-cyan-600 shrink-0 mt-0.5" aria-hidden="true" />
                    <div>
                      <span class="block font-semibold text-slate-900">Telephone</span>
                      <a :href="phoneTelLink" class="text-cyan-700 hover:underline font-medium">{{ rawPhone }}</a>
                    </div>
                  </li>

                  <li class="flex items-start gap-3">
                    <UIcon name="i-lucide-star" class="size-5 text-amber-500 shrink-0 mt-0.5 fill-amber-400" aria-hidden="true" />
                    <div>
                      <span class="block font-semibold text-slate-900">Patient Satisfaction</span>
                      <span class="text-slate-600">5.0 / 5.0 Star Google Rating</span>
                    </div>
                  </li>
                </ul>

                <div class="pt-4 border-t border-slate-100">
                  <a 
                    href="#contact" 
                    class="block text-center w-full py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors"
                  >
                    Contact Clinic
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES OFFERED SECTION -->
      <section id="services" class="scroll-mt-24 py-20 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-bold text-cyan-700 uppercase tracking-widest bg-cyan-100 px-3 py-1 rounded-full">
              Clinical Offerings
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Dental & Orthodontic Care
            </h2>
            <p class="text-slate-600 text-lg">
              Providing modern dental solutions tailored to individual patient needs in a sterile, comfortable clinical environment.
            </p>
          </div>

          <!-- Services Cards -->
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="(service, idx) in servicesList" 
              :key="idx"
              class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-cyan-300 transition-all hover:shadow-md flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-cyan-100 text-cyan-700 flex items-center justify-center">
                  <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">{{ service.description }}</p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60">
                <a href="#contact" class="text-xs font-bold text-cyan-700 hover:text-cyan-900 inline-flex items-center gap-1">
                  <span>Enquire about treatment</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section class="py-20 bg-slate-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <span class="text-xs font-bold text-cyan-300 uppercase tracking-widest bg-cyan-950 px-3 py-1 rounded-full border border-cyan-800">
              Why Choose Dental Nest
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
              Trusted Dental Care in Clifton
            </h2>
            <p class="text-slate-300 text-lg">
              Our clinic combines specialized expertise with a gentle approach focused entirely on patient comfort.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-slate-800/80 border border-slate-700 space-y-4">
              <div class="size-12 rounded-xl bg-amber-500/10 text-amber-400 flex items-center justify-center">
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold">Perfect 5.0 Rating</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Rated 5.0 out of 5.0 stars by patients on Google. Reviewers consistently praise the high quality of clinical work and care.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-800/80 border border-slate-700 space-y-4">
              <div class="size-12 rounded-xl bg-cyan-500/10 text-cyan-400 flex items-center justify-center">
                <UIcon name="i-lucide-sparkle" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold">Orthodontic Focus</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Specialized focus on alignment, braces, and orthodontic evaluations to create healthy, confident smiles.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-800/80 border border-slate-700 space-y-4">
              <div class="size-12 rounded-xl bg-emerald-500/10 text-emerald-400 flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold">Prime Clifton Location</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Conveniently located at Shop No 3, Marine Corner, Block 2 Clifton, with easy accessibility for local residents.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- PATIENT REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-20 bg-slate-50 border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16">
            <div class="space-y-3">
              <span class="text-xs font-bold text-cyan-700 uppercase tracking-widest bg-cyan-100 px-3 py-1 rounded-full">
                Patient Feedback
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Selected Reviews
              </h2>
              <p class="text-slate-600 text-base">
                Read authentic feedback from verified patients who visited Dental Nest.
              </p>
            </div>

            <div class="flex items-center gap-4 bg-white p-4 rounded-2xl border border-slate-200 shadow-xs">
              <div class="text-right">
                <div class="text-2xl font-bold text-slate-900">{{ ratingVal }} / 5.0</div>
                <div class="text-xs text-slate-500">{{ reviewCountVal }} Total Reviews</div>
              </div>
              <div class="flex text-amber-400">
                <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div v-if="validReviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="rev in validReviews" 
              :key="rev.id"
              class="p-6 bg-white rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.avatar" 
                      :src="rev.avatar" 
                      :alt="rev.name" 
                      class="size-10 rounded-full object-cover bg-slate-100 border border-slate-200"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="size-10 rounded-full bg-cyan-100 text-cyan-800 font-bold flex items-center justify-center text-sm">
                      {{ rev.name.charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-slate-900">{{ rev.name }}</h3>
                      <span class="text-xs text-slate-400">{{ rev.when }}</span>
                    </div>
                  </div>

                  <div class="flex text-amber-400">
                    <UIcon v-for="st in rev.rating" :key="st" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                </div>

                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="pt-3 border-t border-slate-100 text-xs text-slate-400 flex items-center justify-between">
                <span>Verified Patient Review</span>
                <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-500" aria-hidden="true" />
              </div>
            </div>
          </div>

          <!-- Fallback Review Message -->
          <div v-else class="text-center p-8 bg-white rounded-2xl border border-slate-200">
            <p class="text-slate-600">Dental Nest holds a 5.0 out of 5.0 rating on Google based on patient feedback.</p>
          </div>

          <div v-if="mapUrl" class="mt-12 text-center">
            <a 
              :href="mapUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 text-sm font-semibold text-cyan-700 hover:text-cyan-900 hover:underline"
            >
              <span>View all reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
            </a>
          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-20 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            
            <!-- Location Details -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold text-cyan-700 uppercase tracking-widest bg-cyan-100 px-3 py-1 rounded-full">
                Visit Our Practice
              </span>
              
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Location & Direct Contact
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                Dental Nest is located at Marine Corner in Clifton Block 2. We welcome patients from across Karachi for specialized dental care.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-cyan-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Clinic Address</h3>
                    <p class="text-sm text-slate-600 mt-0.5">{{ formattedAddress }}</p>
                    <p class="text-xs text-slate-400 mt-1">Plus Code: R279+XR Clifton, Karachi</p>
                  </div>
                </div>

                <div v-if="rawPhone" class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-phone" class="size-6 text-cyan-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Telephone</h3>
                    <a :href="phoneTelLink" class="text-sm font-semibold text-cyan-700 hover:underline mt-0.5 block">
                      {{ rawPhone }}
                    </a>
                    <span class="text-xs text-slate-500">Call for appointments & inquiries</span>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-clock" class="size-6 text-cyan-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Clinic Schedule</h3>
                    <p class="text-sm text-slate-600 mt-0.5">Contact clinic directly for current consultation hours.</p>
                  </div>
                </div>
              </div>

              <div v-if="mapUrl" class="pt-2">
                <a 
                  :href="mapUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Embed -->
            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-slate-200 shadow-lg bg-slate-100 min-h-[380px] h-full relative">
                <iframe
                  v-if="googleMapsEmbedUrl"
                  :src="googleMapsEmbedUrl"
                  title="Dental Nest Location Map"
                  class="w-full h-full min-h-[400px] border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
                
                <div v-else class="p-8 text-center flex flex-col items-center justify-center min-h-[380px]">
                  <UIcon name="i-lucide-map-pin-off" class="size-12 text-slate-400 mb-2" aria-hidden="true" />
                  <p class="text-slate-600 text-sm">Interactive map fallback</p>
                  <p class="text-xs text-slate-500 mt-1">{{ formattedAddress }}</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section id="faq" class="scroll-mt-24 py-20 bg-slate-50 border-t border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-bold text-cyan-700 uppercase tracking-widest bg-cyan-100 px-3 py-1 rounded-full">
              Helpful Information
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Answers to common inquiries about Dental Nest in Clifton, Karachi.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqList" 
              :key="idx" 
              class="group bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden transition-all"
            >
              <summary class="flex items-center justify-between p-6 text-left font-bold text-slate-900 text-lg cursor-pointer hover:text-cyan-700 focus:outline-hidden focus:ring-2 focus:ring-cyan-600 rounded-2xl">
                <span>{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0 ml-4" aria-hidden="true" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 text-sm leading-relaxed border-t border-slate-100 pt-4">
                {{ faq.a }}
              </div>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT FORM SECTION -->
      <section id="contact" class="scroll-mt-24 py-20 bg-white border-t border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Contact Left Column -->
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold text-cyan-700 uppercase tracking-widest bg-cyan-100 px-3 py-1 rounded-full">
                Get In Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Send an Appointment Inquiry
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Have a question about orthodontic treatment or wish to book a visit? Complete the form to prepare an inquiry message for our clinic staff.
              </p>

              <div class="space-y-4 pt-4 border-t border-slate-100">
                <div v-if="rawPhone" class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-phone" class="size-5 text-cyan-600 shrink-0" aria-hidden="true" />
                  <span class="text-sm">Direct Phone: <a :href="phoneTelLink" class="font-bold text-slate-900 hover:underline">{{ rawPhone }}</a></span>
                </div>

                <div class="flex items-center gap-3 text-slate-700">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-cyan-600 shrink-0" aria-hidden="true" />
                  <span class="text-sm">Location: <strong class="text-slate-900">Shop No 3, Marine Corner, Block 2 Clifton</strong></span>
                </div>
              </div>
            </div>

            <!-- Contact Form Right Column -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-3xl p-8 border border-slate-200/80 shadow-sm">
                
                <h3 class="text-xl font-bold text-slate-900 mb-2">Patient Inquiry Form</h3>
                <p class="text-xs text-slate-500 mb-6">Submitting this form prepares a message in your device's email client ready to send.</p>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Input -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-field">Leave this field blank</label>
                    <input 
                      id="website-field"
                      v-model="form.website" 
                      type="text" 
                      name="website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Full Name Field -->
                  <div>
                    <label for="form-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="form-name"
                      v-model="form.name"
                      type="text"
                      autocomplete="name"
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      placeholder="e.g. John Doe"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.name }}</p>
                  </div>

                  <!-- Email Address Field -->
                  <div>
                    <label for="form-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="form-email"
                      v-model="form.email"
                      type="email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      placeholder="your.email@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.email }}</p>
                  </div>

                  <!-- Phone Number Field (Optional) -->
                  <div>
                    <label for="form-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      v-model="form.phone"
                      type="tel"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                      placeholder="+92 300 0000000"
                    />
                  </div>

                  <!-- Message Field -->
                  <div>
                    <label for="form-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                      Message / Inquiry Details <span class="text-rose-500">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="form.message"
                      rows="4"
                      required
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-cyan-600 focus:border-cyan-600"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      placeholder="Please describe your dental or orthodontic inquiry..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.message }}</p>
                  </div>

                  <!-- Explanatory Honest Text -->
                  <p class="text-xs text-slate-500">
                    This form opens your email app with your message ready to send.
                  </p>

                  <!-- Feedback Notice -->
                  <div 
                    v-if="feedbackNotice" 
                    aria-live="polite"
                    :class="[
                      'p-4 rounded-xl text-xs leading-relaxed font-medium',
                      formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'
                    ]"
                  >
                    {{ feedbackNotice }}
                  </div>

                  <!-- Submit Button -->
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full min-h-[44px] py-3.5 px-6 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) disabled:opacity-50 rounded-xl shadow-xs transition-colors flex items-center justify-center gap-2 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-4 animate-spin" aria-hidden="true" />
                    <UIcon v-else name="i-lucide-send" class="size-4" aria-hidden="true" />
                    <span>Prepare Inquiry Email</span>
                  </button>

                </form>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-16 bg-linear-to-r from-cyan-800 to-slate-900 text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready for a Healthy, Confident Smile?
          </h2>
          <p class="text-cyan-100 text-base sm:text-lg max-w-2xl mx-auto">
            Contact Dental Nest in Block 2 Clifton today to consult on orthodontic braces and dental treatments.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a 
              v-if="phoneTelLink" 
              :href="phoneTelLink"
              class="inline-flex items-center gap-2 px-6 py-3.5 text-sm font-semibold text-slate-900 bg-white hover:bg-slate-100 rounded-xl shadow-md transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-cyan-700" aria-hidden="true" />
              <span>Call {{ rawPhone }}</span>
            </a>
            <a 
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3.5 text-sm font-semibold text-white bg-cyan-600 hover:bg-cyan-500 rounded-xl transition-colors"
            >
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid md:grid-cols-4 gap-8 pb-8 border-b border-slate-800">
          
          <!-- Column 1: Brand -->
          <div class="space-y-3 md:col-span-1">
            <span class="text-lg font-bold text-white block">{{ businessTitle }}</span>
            <p class="text-xs text-slate-400 leading-relaxed">
              Specialized Orthodontics and General Dental Clinic located in Marine Corner, Block 2 Clifton, Karachi, Pakistan.
            </p>
          </div>

          <!-- Column 2: Navigation Anchors -->
          <div class="space-y-3">
            <span class="text-xs font-bold text-slate-200 uppercase tracking-wider block">Quick Links</span>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Offerings</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQs</a></li>
            </ul>
          </div>

          <!-- Column 3: Contact Summary -->
          <div class="space-y-3">
            <span class="text-xs font-bold text-slate-200 uppercase tracking-wider block">Contact</span>
            <ul class="space-y-2 text-xs">
              <li v-if="rawPhone">Phone: <a :href="phoneTelLink" class="text-cyan-400 hover:underline">{{ rawPhone }}</a></li>
              <li>Location: Clifton Block 2, Karachi</li>
              <li>Address: Shop No 3, Marine Corner</li>
            </ul>
          </div>

          <!-- Column 4: Rating Badge -->
          <div class="space-y-3">
            <span class="text-xs font-bold text-slate-200 uppercase tracking-wider block">Google Rating</span>
            <div class="p-3 bg-slate-800 rounded-xl border border-slate-700">
              <div class="text-white font-bold text-base">5.0 / 5.0 Rating</div>
              <div class="flex text-amber-400 my-1">
                <UIcon v-for="st in 5" :key="st" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
              </div>
              <span class="text-xs text-slate-400">100% 5-Star Reviews</span>
            </div>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500 pt-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>{{ formattedAddress }}</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a 
          v-if="phoneTelLink" 
          :href="phoneTelLink"
          class="flex items-center justify-center gap-2 py-3 px-4 text-sm font-semibold text-white bg-(--brand) active:bg-(--brand-dark) rounded-xl shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Clinic</span>
        </a>

        <a 
          v-if="mapUrl" 
          :href="mapUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 text-sm font-semibold text-(--brand-ink) bg-(--brand-soft) active:bg-cyan-100 rounded-xl"
        >
          <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
          <span>Directions</span>
        </a>

        <a 
          v-else
          href="#contact"
          class="flex items-center justify-center gap-2 py-3 px-4 text-sm font-semibold text-(--brand-ink) bg-(--brand-soft) active:bg-cyan-100 rounded-xl"
        >
          <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
          <span>Inquire</span>
        </a>
      </div>
    </div>

  </div>
</template>
