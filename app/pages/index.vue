<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded business data JSON fallback
const EMBEDDED_BUSINESS_DATA = {
  "longitude": 74.4089935,
  "input_id": "50b2c616-565c-4247-9830-675ec6b96e30",
  "link": "https://www.google.com/maps/place/Lawyer+Sami+Jadoon+Advocate/data=!4m7!3m6!1s0x39190f278218eadd:0x9278714e9085f27d!8m2!3d31.5440053!4d74.4089935!16s%2Fg%2F11vc54fxjk!19sChIJ3eoYgicPGTkRffKFkE5xeJI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "10554310308988842621",
  "title": "Lawyer Sami Jadoon Advocate",
  "categories": [
    "Attorney",
    "Criminal justice attorney",
    "Divorce lawyer",
    "Family law attorney",
    "Immigration attorney",
    "Real estate attorney",
    "Tax attorney"
  ],
  "category": "Attorney",
  "address": "D, Street# 13, Alamdar Rd, near Rangers Teaching Hospital Gate, Sector Cantt, Lahore, Pakistan",
  "open_hours": {
    "Friday": ["Open 24 hours"],
    "Monday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["Open 24 hours"],
    "Thursday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 333 4422067",
  "plus_code": "GCV5+JH Lahore, Pakistan",
  "review_count": 1,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  },
  "latitude": 31.5440053,
  "longtitude": 74.4089935,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLe-gWt1d-wC2ymX6Ghmao-BH4Ingae_5_w3LdMonYHCvwl8mck5w20mNeBFekAixicBrcuARpcJPzMLa2IpGH27NlBdSjBN1UaLjR9oHfY3NRFpzLPQp9-DNXM_VD6q-gdZoZv3=w408-h839-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x39190f278218eadd:0x9278714e9085f27d",
  "street_view_url": "",
  "place_id": "ChIJ3eoYgicPGTkRffKFkE5xeJI",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": { "link": "", "source": "" },
  "owner": {
    "id": "111212513801229685920",
    "name": "Lawyer Sami Jadoon Advocate (Owner)",
    "link": "https://www.google.com/maps/contrib/111212513801229685920"
  },
  "complete_address": {
    "borough": "Sector Cantt",
    "street": "D, Street# 13, Alamdar Rd, near Rangers Teaching Hospital Gate",
    "city": "Lahore",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Mahmood Uz Zafar Faizi",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjV16OSmlrsBjfxJC8pQjvzWTKgv1JzujYuaSibOoRc3N1ZXNFj2=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Excellent services, highly recommend",
      "Images": null,
      "When": "3 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUM1NFpLYzlnRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/115943914074072823861/reviews?hl=en-US",
      "posted_at_unix_micros": 1697296021885982,
      "updated_at_unix_micros": 1697296021885982,
      "language": "en",
      "translated_lang": "",
      "text_original": "Excellent services, highly recommend",
      "text_translated": "",
      "published_at": "2023-10-14T15:07:01.885982Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

// Single data source architecture
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || EMBEDDED_BUSINESS_DATA)

// Defensive Helper Functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived business properties
const businessTitle = computed(() => cleanString(b.value?.title) || 'Lawyer Sami Jadoon Advocate')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Attorney')
const businessCategories = computed(() => {
  const cats = safeArray<string>(b.value?.categories).map(c => cleanString(c)).filter(Boolean)
  return cats.length > 0 ? cats : ['Attorney', 'Legal Consultant']
})

const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Sector Cantt')
const fullAddress = computed(() => cleanString(b.value?.address) || cleanString(b.value?.complete_address?.street) || 'Sector Cantt, Lahore, Pakistan')
const rawPhone = computed(() => cleanString(b.value?.phone))
const formattedPhone = computed(() => rawPhone.value || '+92 333 4422067')
const telLink = computed(() => formattedPhone.value ? `tel:${formattedPhone.value.replace(/\s+/g, '')}` : '')

const mapsUrl = computed(() => {
  const directLink = cleanString(b.value?.link)
  if (directLink && (directLink.startsWith('http://') || directLink.startsWith('https://'))) {
    return directLink
  }
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? (b.value as Record<string, unknown>)?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude ?? (b.value as Record<string, unknown>)?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=15&output=embed`
  }
  return ''
})

const thumbnailImg = computed(() => {
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && (thumb.startsWith('http://') || thumb.startsWith('https://'))) {
    return thumb
  }
  return ''
})

const ratingVal = computed(() => safeNumber(b.value?.review_rating) ?? 5)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) ?? 1)

// Reviews
const processedReviews = computed(() => {
  const rawList = [
    ...safeArray<Record<string, unknown>>(b.value?.user_reviews),
    ...safeArray<Record<string, unknown>>(b.value?.user_reviews_extended)
  ]
  const seen = new Set<string>()
  const result = []

  for (const item of rawList) {
    if (!item || typeof item !== 'object') continue
    const id = cleanString(item.review_id) || cleanString(item.Name)
    if (id && seen.has(id)) continue
    if (id) seen.add(id)

    const text = cleanString(item.text_original) || cleanString(item.text_translated) || cleanString(item.Description)
    if (!text) continue

    const name = cleanString(item.Name) || 'Verified Client'
    const rating = safeNumber(item.Rating ?? item.rating_float) ?? 5
    const profilePic = cleanString(item.ProfilePicture)
    const pubDate = cleanString(item.published_at) ? cleanString(item.published_at).split('T')[0] : (cleanString(item.When) || 'Recently')

    result.push({
      id: id || String(Math.random()),
      name,
      rating,
      text,
      profilePic,
      pubDate,
      initials: name.split(' ').map(n => n[0]).slice(0, 2).join('').toUpperCase() || 'VC'
    })
  }

  return result.slice(0, 6)
})

// Opening Hours
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const parsedHours = computed(() => {
  const rawHours = (b.value?.open_hours || {}) as Record<string, unknown>
  return daysOrder.map(day => {
    const hoursVal = rawHours[day]
    let formattedStr = 'Closed'
    if (Array.isArray(hoursVal) && hoursVal.length > 0) {
      formattedStr = hoursVal.map(h => cleanString(h)).filter(Boolean).join(', ')
    } else if (typeof hoursVal === 'string' && cleanString(hoursVal)) {
      formattedStr = cleanString(hoursVal)
    }
    return {
      day,
      hours: formattedStr || 'Open 24 hours'
    }
  })
})

const todayDayName = ref<string>('')
onMounted(() => {
  const now = new Date()
  const dayIndex = now.getDay()
  const mapIndexToDay = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDayName.value = mapIndexToDay[dayIndex] || ''
})

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Contact Form Reactive State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  formErrors.value = { name: '', email: '', message: '' }
  let isValid = true

  const nameVal = cleanString(formState.value.name)
  if (!nameVal) {
    formErrors.value.name = 'Full name is required.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const emailVal = cleanString(formState.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Email address is required.'
    isValid = false
  } else if (!emailRegex.test(emailVal)) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  } else if (emailVal.length > 254) {
    formErrors.value.email = 'Email must be 254 characters or fewer.'
    isValid = false
  }

  const msgVal = cleanString(formState.value.message)
  if (!msgVal) {
    formErrors.value.message = 'Please enter your message or legal inquiry.'
    isValid = false
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. Thank you for your inquiry.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  formStatus.value = 'sending'

  const senderName = cleanString(formState.value.name)
  const senderEmail = cleanString(formState.value.email)
  const senderPhone = cleanString(formState.value.phone)
  const senderMessage = cleanString(formState.value.message)

  const emailRecipient = cleanString(safeArray<string>(b.value?.emails)[0]) || ''
  const subject = `Legal Enquiry from ${senderName} via Website`
  
  const bodyText = `Name: ${senderName}\nEmail: ${senderEmail}${senderPhone ? `\nPhone: ${senderPhone}` : ''}\n\nLegal Inquiry:\n${senderMessage}`

  const mailtoUrl = `mailto:${encodeURIComponent(emailRecipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    if (typeof window !== 'undefined') {
      window.location.href = mailtoUrl
    }
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application should have opened with your inquiry prepared. If it did not open, please call us directly at ${formattedPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to open email client automatically. Please call us directly at ${formattedPhone.value}.`
  }
}

// SEO Setup
const seoTitle = `${businessTitle.value} | Legal Advocate in ${city.value}`
const seoDescription = `${businessTitle.value} provides 24/7 legal representation and consultation in ${city.value}, specializing in ${businessCategories.value.slice(0, 4).join(', ')}. Contact for trusted advice.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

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

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: seoTitle,
    description: seoDescription
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessTitle.value,
    description: seoDescription,
    telephone: formattedPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: fullAddress.value,
      addressLocality: city.value,
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: safeNumber(b.value?.latitude) ?? 31.5440053,
      longitude: safeNumber(b.value?.longitude ?? (b.value as Record<string, unknown>)?.longtitude) ?? 74.4089935
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '00:00',
        closes: '23:59'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    }
  })
])

// Detailed Category Descriptions for Practice Areas
const practiceAreaDetails: Record<string, string> = {
  'Attorney': 'Comprehensive legal advisory and courtroom representation across civil, criminal, and administrative legal matters in Pakistan.',
  'Criminal justice attorney': 'Rigorous defense strategy, bail representation, and advocacy for clients facing criminal investigations and court proceedings.',
  'Divorce lawyer': 'Compassionate and assertive legal counseling for marital dissolution, khula, alimony, and marital settlement agreements.',
  'Family law attorney': 'Dedicated legal protection for child custody, guardianship, inheritance disputes, and family governance matters.',
  'Immigration attorney': 'Expert legal assistance with visa applications, residency documentation, citizenship claims, and immigration appeals.',
  'Real estate attorney': 'Thorough verification of property titles, land acquisition contracts, commercial leasing, and property litigation.',
  'Tax attorney': 'Strategic tax planning, compliance guidance, revenue authority dispute resolution, and appellate legal representation.'
}
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-slate-800 selection:text-white"
    style="--brand: #0f172a; --brand-dark: #020617; --brand-soft: #f8fafc; --brand-ink: #0f172a;"
  >
    <!-- Accessibility Skip Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-amber-600 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Emergency / 24-7 Announcement Bar -->
    <div class="bg-slate-950 text-slate-300 text-xs sm:text-sm py-2 px-4 border-b border-slate-800">
      <div class="max-w-7xl mx-auto flex flex-wrap justify-between items-center gap-2">
        <div class="flex items-center gap-2">
          <span class="inline-block size-2 rounded-full bg-emerald-500 animate-pulse"></span>
          <span>Available 24 Hours / 7 Days a Week for Urgent Legal Consultations</span>
        </div>
        <div class="flex items-center gap-4 text-xs">
          <span>📍 {{ borough }}, {{ city }}</span>
          <a :href="telLink" class="font-medium text-amber-400 hover:text-amber-300 transition-colors">
            📞 Call Now: {{ formattedPhone }}
          </a>
        </div>
      </div>
    </div>

    <!-- Sticky Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <!-- Logo / Business Title -->
          <a href="#hero" class="flex items-center gap-3 group">
            <div class="size-11 rounded-lg bg-slate-900 flex items-center justify-center text-amber-400 font-serif font-bold text-xl shadow-xs group-hover:bg-slate-800 transition-colors">
              ⚖️
            </div>
            <div class="flex flex-col">
              <span class="font-serif font-bold text-lg sm:text-xl text-slate-900 leading-tight tracking-tight">
                {{ businessTitle }}
              </span>
              <span class="text-xs text-amber-700 font-medium uppercase tracking-wider">
                Advocate High Court & Legal Practice
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-8">
            <a href="#about" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">Practice Areas</a>
            <a href="#why-us" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">Why Choose Us</a>
            <a href="#reviews" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">Reviews</a>
            <a href="#hours" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">Hours</a>
            <a href="#location" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">Location</a>
            <a href="#faq" class="text-sm font-medium text-slate-700 hover:text-slate-900 transition-colors">FAQ</a>
          </nav>

          <!-- Desktop CTA -->
          <div class="hidden md:flex items-center gap-3">
            <a 
              :href="telLink" 
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white font-medium text-sm transition-all shadow-xs hover:shadow-md focus:outline-hidden focus:ring-2 focus:ring-slate-950 focus:ring-offset-2"
            >
              <span>Call Legal Helpline</span>
            </a>
          </div>

          <!-- Mobile Navigation Toggle -->
          <button 
            type="button" 
            class="md:hidden p-2.5 rounded-lg text-slate-700 hover:text-slate-900 hover:bg-slate-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-slate-900" 
            :aria-expanded="isMobileMenuOpen" 
            aria-controls="mobile-menu" 
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 shadow-xl"
      >
        <div class="flex flex-col space-y-3">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100">About Practice</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100">Practice Areas</a>
          <a href="#why-us" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100">Why Choose Us</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100">Client Feedback</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100">Opening Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100">Office Location</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100">Frequently Asked Questions</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100">Direct Contact</a>
          
          <div class="pt-4 border-t border-slate-200 flex flex-col gap-2">
            <a 
              :href="telLink" 
              class="w-full text-center py-3 rounded-lg bg-slate-900 text-white font-medium text-base shadow-xs"
              @click="closeMobileMenu"
            >
              📞 Call Now: {{ formattedPhone }}
            </a>
          </div>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- 2. Hero Section -->
      <section id="hero" class="scroll-mt-24 relative bg-slate-900 text-white overflow-hidden py-16 sm:py-24 lg:py-32">
        <!-- Subtle Decorative Background Overlay -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#e2e8f0_1px,transparent_1px)] [background-size:16px_16px] pointer-events-none"></div>
        <div class="absolute top-0 right-0 -translate-y-12 translate-x-12 size-96 rounded-full bg-amber-500/10 blur-3xl pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <!-- Category Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-slate-800 border border-slate-700 text-amber-400 text-xs sm:text-sm font-medium">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>24/7 Professional Legal Representation in {{ city }}</span>
              </div>

              <!-- Main H1 Heading -->
              <h1 class="font-serif text-3xl sm:text-5xl lg:text-6xl font-extrabold text-white tracking-tight leading-tight text-balance">
                {{ businessTitle }}
              </h1>

              <!-- Subtitle Statement -->
              <p class="text-base sm:text-lg lg:text-xl text-slate-300 max-w-2xl mx-auto lg:mx-0 leading-relaxed text-pretty">
                Providing legal counsel and courtroom advocacy across {{ businessCategories.length }} specialized practice areas in {{ borough }}, {{ city }}. Dedicated to protecting client rights around the clock.
              </p>

              <!-- Rating Badge -->
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
                <span class="text-sm font-medium text-slate-200">
                  <strong class="text-white font-semibold">{{ ratingVal }}.0</strong> Ratings • 100% Client Satisfaction
                </span>
              </div>

              <!-- Action CTAs -->
              <div class="pt-4 flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <a 
                  :href="telLink" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-7 py-4 rounded-xl bg-amber-600 hover:bg-amber-500 text-white font-semibold text-base transition-all shadow-lg hover:shadow-amber-500/20 focus:outline-hidden focus:ring-2 focus:ring-amber-500 focus:ring-offset-2 focus:ring-offset-slate-900"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call Now for Consultation</span>
                </a>
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-100 font-medium text-base border border-slate-700 transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-file-text" class="size-5" />
                  <span>Send Legal Inquiry</span>
                </a>
              </div>
            </div>

            <!-- Visual Showcase Column -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md">
                <div class="absolute -inset-1 rounded-2xl bg-gradient-to-r from-amber-500 to-slate-700 opacity-30 blur-lg"></div>
                <div class="relative bg-slate-800 border border-slate-700 rounded-2xl p-6 sm:p-8 shadow-2xl text-slate-100">
                  
                  <div v-if="thumbnailImg" class="mb-6 rounded-xl overflow-hidden aspect-4/3 bg-slate-950 border border-slate-700">
                    <img 
                      :src="thumbnailImg" 
                      :alt="`${businessTitle} Office Thumbnail`" 
                      width="408" 
                      height="306" 
                      loading="eager" 
                      fetchpriority="high"
                      decoding="async" 
                      referrerpolicy="no-referrer"
                      class="w-full h-full object-cover" 
                      @error="(e) => { (e.target as HTMLElement).style.display = 'none' }"
                    />
                  </div>

                  <div class="space-y-4">
                    <div class="flex items-center gap-3 border-b border-slate-700/80 pb-3">
                      <div class="size-10 rounded-lg bg-amber-500/10 text-amber-400 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-map-pin" class="size-5" />
                      </div>
                      <div>
                        <div class="text-xs text-slate-400">Office Location</div>
                        <div class="text-sm font-medium text-white leading-tight">{{ fullAddress }}</div>
                      </div>
                    </div>

                    <div class="flex items-center gap-3 border-b border-slate-700/80 pb-3">
                      <div class="size-10 rounded-lg bg-emerald-500/10 text-emerald-400 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-clock" class="size-5" />
                      </div>
                      <div>
                        <div class="text-xs text-slate-400">Availability</div>
                        <div class="text-sm font-semibold text-emerald-400">Open 24 Hours (Mon – Sun)</div>
                      </div>
                    </div>

                    <div class="flex items-center gap-3">
                      <div class="size-10 rounded-lg bg-blue-500/10 text-blue-400 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-scale" class="size-5" />
                      </div>
                      <div>
                        <div class="text-xs text-slate-400">Primary Practice</div>
                        <div class="text-sm font-medium text-white">Full Legal & Trial Representation</div>
                      </div>
                    </div>
                  </div>

                  <div class="mt-6 pt-4 border-t border-slate-700/60 text-center">
                    <a 
                      :href="mapsUrl" 
                      target="_blank" 
                      rel="noopener noreferrer" 
                      class="inline-flex items-center gap-2 text-xs font-semibold text-amber-400 hover:text-amber-300 transition-colors"
                    >
                      <span>View Location on Google Maps</span>
                      <UIcon name="i-lucide-external-link" class="size-3.5" />
                    </a>
                  </div>

                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- 3. Business Highlights Bar -->
      <section class="bg-white border-y border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">24/7</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Continuous Counsel</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">{{ businessCategories.length }}</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Practice Specializations</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">{{ ratingVal }}.0 ★</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Client Rating</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">{{ city }}</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Sector Cantt Jurisdiction</div>
            </div>

          </div>
        </div>
      </section>

      <!-- 4. About Section -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-12">
            <span class="text-xs font-bold tracking-widest text-amber-700 uppercase">Legal Practice Overview</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2">
              Dedicated Advocacy & Professional Legal Representation
            </h2>
            <div class="h-1 w-20 bg-amber-600 mx-auto mt-4 rounded-full"></div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-5 text-slate-700 leading-relaxed text-base sm:text-lg">
              <p>
                <strong class="text-slate-900 font-semibold">{{ businessTitle }}</strong> is an established legal advocacy practice based in {{ borough }}, {{ city }}. Operating near Rangers Teaching Hospital Gate on Alamdar Road, the office offers specialized legal consultation and legal court representation across Pakistan.
              </p>
              <p>
                Whether navigating complex criminal legal procedures, family and divorce proceedings, real estate transactions, tax litigation, or immigration matters, clients receive tailored and outcome-focused legal advice. 
              </p>
              <p>
                The office remains open 24 hours a day, 7 days a week, ensuring that urgent legal emergencies, bail applications, and critical consultations receive immediate legal attention when time is of the essence.
              </p>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm space-y-6">
                <h3 class="font-serif text-xl font-bold text-slate-900 border-b border-slate-100 pb-3">
                  Core Legal Pillars
                </h3>

                <div class="space-y-4">
                  <div class="flex gap-4">
                    <div class="size-10 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center shrink-0 font-bold">1</div>
                    <div>
                      <h4 class="font-semibold text-slate-900">24-Hour Emergency Legal Assistance</h4>
                      <p class="text-sm text-slate-600 mt-1">Round-the-clock availability for urgent legal notices, arrest bail filings, and emergency consultations.</p>
                    </div>
                  </div>

                  <div class="flex gap-4">
                    <div class="size-10 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center shrink-0 font-bold">2</div>
                    <div>
                      <h4 class="font-semibold text-slate-900">Multi-Disciplinary Legal Knowledge</h4>
                      <p class="text-sm text-slate-600 mt-1">Covering criminal law, family & marital law, tax litigation, property legalities, and immigration compliance.</p>
                    </div>
                  </div>

                  <div class="flex gap-4">
                    <div class="size-10 rounded-lg bg-slate-900 text-amber-400 flex items-center justify-center shrink-0 font-bold">3</div>
                    <div>
                      <h4 class="font-semibold text-slate-900">Cantt Lahore Location</h4>
                      <p class="text-sm text-slate-600 mt-1">Accessible law office located in Sector Cantt, Lahore near Rangers Teaching Hospital Gate.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Services / Practice Areas Section -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold tracking-widest text-amber-700 uppercase">Areas of Legal Practice</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2">
              Comprehensive Legal Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg mt-3">
              Representing individual clients, families, and businesses in {{ city }} across several distinct legal domains.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="cat in businessCategories" 
              :key="cat" 
              class="bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 hover:border-slate-400 hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-xl bg-slate-900 text-amber-400 flex items-center justify-center mb-6 shadow-xs">
                  <UIcon name="i-lucide-scale" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-slate-900 mb-3">
                  {{ cat }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ practiceAreaDetails[cat] || 'Professional legal advisory, documentation, and court advocacy tailored to your specific case requirements.' }}
                </p>
              </div>

              <div class="mt-6 pt-4 border-t border-slate-200/80 flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-700">Lahore Jurisdiction</span>
                <a 
                  :href="telLink" 
                  class="text-xs font-bold text-amber-700 hover:text-amber-800 inline-flex items-center gap-1"
                >
                  <span>Inquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Why Choose Us Section -->
      <section id="why-us" class="scroll-mt-24 py-16 sm:py-24 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold tracking-widest text-amber-400 uppercase">Trust & Professional Reliability</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-2">
              Why Clients Choose {{ businessTitle }}
            </h2>
            <div class="h-1 w-20 bg-amber-500 mx-auto mt-4 rounded-full"></div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-slate-800/80 border border-slate-700 rounded-2xl p-8 text-center space-y-4">
              <div class="size-14 rounded-full bg-amber-500/10 text-amber-400 flex items-center justify-center mx-auto">
                <UIcon name="i-lucide-clock" class="size-7" />
              </div>
              <h3 class="font-serif text-xl font-bold text-white">24/7 Continuous Availability</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Legal challenges do not strictly occur during traditional office hours. Our 24-hour service structure guarantees that urgent legal matters receive immediate attention.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700 rounded-2xl p-8 text-center space-y-4">
              <div class="size-14 rounded-full bg-amber-500/10 text-amber-400 flex items-center justify-center mx-auto">
                <UIcon name="i-lucide-award" class="size-7" />
              </div>
              <h3 class="font-serif text-xl font-bold text-white">Verified Client Satisfaction</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Reviewers highlight excellent legal service delivery and highly recommend our legal advisory work in Lahore.
              </p>
            </div>

            <div class="bg-slate-800/80 border border-slate-700 rounded-2xl p-8 text-center space-y-4">
              <div class="size-14 rounded-full bg-amber-500/10 text-amber-400 flex items-center justify-center mx-auto">
                <UIcon name="i-lucide-map-pin" class="size-7" />
              </div>
              <h3 class="font-serif text-xl font-bold text-white">Accessible Cantt Location</h3>
              <p class="text-slate-300 text-sm leading-relaxed">
                Conveniently situated in Sector Cantt on Alamdar Road, easily accessible for clients seeking in-person case discussions in {{ city }}.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- 7. Mid-Page CTA Band -->
      <section class="bg-amber-600 text-white py-12 sm:py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="font-serif text-2xl sm:text-4xl font-bold text-white">
            Need Immediate Legal Advice or Courtroom Advocacy?
          </h2>
          <p class="text-amber-100 text-base sm:text-lg max-w-2xl mx-auto mt-3">
            Get in touch directly with {{ businessTitle }} to discuss your case confidentiality and options.
          </p>
          <div class="mt-8 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a 
              :href="telLink" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-slate-900 hover:bg-slate-950 text-white font-bold text-base transition-all shadow-lg"
            >
              <UIcon name="i-lucide-phone-call" class="size-5" />
              <span>Call {{ formattedPhone }}</span>
            </a>
            <a 
              href="#contact" 
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-white hover:bg-slate-100 text-slate-900 font-bold text-base transition-all shadow-md"
            >
              <UIcon name="i-lucide-mail" class="size-5" />
              <span>Submit Legal Inquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- 8. Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold tracking-widest text-amber-700 uppercase">Selected Client Feedback</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2">
              Client Testimonials
            </h2>
            <div class="flex items-center justify-center gap-2 mt-4 text-amber-500">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-amber-500" />
              <span class="text-slate-900 font-bold text-lg ml-2">{{ ratingVal }}.0 out of 5</span>
            </div>
          </div>

          <div v-if="processedReviews.length > 0" class="max-w-3xl mx-auto space-y-6">
            <div 
              v-for="rev in processedReviews" 
              :key="rev.id" 
              class="bg-white border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-xs"
            >
              <div class="flex items-start justify-between gap-4 mb-4">
                <div class="flex items-center gap-3">
                  <div v-if="rev.profilePic" class="size-12 rounded-full overflow-hidden bg-slate-100 shrink-0">
                    <img 
                      :src="rev.profilePic" 
                      :alt="`${rev.name} Profile Picture`" 
                      width="48" 
                      height="48"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="size-full object-cover"
                      @error="(e) => { (e.target as HTMLElement).style.display = 'none' }"
                    />
                  </div>
                  <div v-else class="size-12 rounded-full bg-slate-900 text-amber-400 font-bold flex items-center justify-center shrink-0 text-sm">
                    {{ rev.initials }}
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900 text-base">{{ rev.name }}</h3>
                    <div class="text-xs text-slate-500">{{ rev.pubDate }}</div>
                  </div>
                </div>

                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
              </div>

              <blockquote class="text-slate-700 italic text-base leading-relaxed">
                "{{ rev.text }}"
              </blockquote>
            </div>
          </div>

          <div v-else class="text-center text-slate-500 italic">
            Client feedback is collected directly at our office in Sector Cantt, Lahore.
          </div>
        </div>
      </section>

      <!-- 9. Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-12">
            <span class="text-xs font-bold tracking-widest text-amber-700 uppercase">Availability Schedule</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2">
              Office Hours
            </h2>
            <p class="text-slate-600 text-base mt-2">
              Lawyer Sami Jadoon Advocate provides 24-hour continuous service for legal assistance.
            </p>
          </div>

          <div class="max-w-2xl mx-auto bg-slate-50 border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-xs">
            <div class="divide-y divide-slate-200">
              <div 
                v-for="item in parsedHours" 
                :key="item.day" 
                class="py-3.5 flex justify-between items-center text-sm sm:text-base px-2 rounded-lg transition-colors"
                :class="{ 'bg-amber-50 font-bold text-slate-900 border border-amber-200/60': item.day === todayDayName }"
              >
                <span class="font-medium text-slate-800 flex items-center gap-2">
                  <span>{{ item.day }}</span>
                  <span v-if="item.day === todayDayName" class="text-xs font-semibold text-amber-800 bg-amber-200/70 px-2 py-0.5 rounded-full">Today</span>
                </span>
                <span class="font-semibold text-emerald-700">{{ item.hours }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 10. Location Section -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-12">
            <span class="text-xs font-bold tracking-widest text-amber-700 uppercase">Office Directions</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2">
              Location & Contact Details
            </h2>
            <p class="text-slate-600 text-base mt-2">
              Visit our office in Sector Cantt, Lahore near Rangers Teaching Hospital Gate.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <!-- Left Info Card -->
            <div class="lg:col-span-5 bg-white border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-xs flex flex-col justify-between">
              <div class="space-y-6">
                <h3 class="font-serif text-2xl font-bold text-slate-900 border-b border-slate-100 pb-3">
                  Office Information
                </h3>

                <div class="space-y-4 text-slate-700 text-sm sm:text-base">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-amber-700 shrink-0 mt-1" />
                    <div>
                      <div class="font-semibold text-slate-900">Address</div>
                      <div>{{ fullAddress }}</div>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-amber-700 shrink-0 mt-1" />
                    <div>
                      <div class="font-semibold text-slate-900">Telephone</div>
                      <a :href="telLink" class="text-amber-800 font-semibold hover:underline">{{ formattedPhone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="size-5 text-amber-700 shrink-0 mt-1" />
                    <div>
                      <div class="font-semibold text-slate-900">Operational Hours</div>
                      <div class="text-emerald-700 font-medium">Open 24 Hours Daily</div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-6 border-t border-slate-100 mt-6">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Google Maps Directions</span>
                </a>
              </div>
            </div>

            <!-- Right Map Embed -->
            <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-xs min-h-[350px]">
              <iframe 
                v-if="mapEmbedUrl" 
                :src="mapEmbedUrl" 
                width="100%" 
                height="100%" 
                style="border:0;" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade" 
                title="Google Maps Location of Lawyer Sami Jadoon Advocate" 
                class="w-full h-full min-h-[350px]"
              ></iframe>
              <div v-else class="w-full h-full min-h-[350px] flex items-center justify-center bg-slate-100 text-slate-500">
                Map view unavailable
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 11. FAQ Section -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold tracking-widest text-amber-700 uppercase">Client Queries</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="max-w-3xl mx-auto space-y-4">
            <details class="group bg-slate-50 border border-slate-200 rounded-xl p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-semibold text-slate-900 text-base sm:text-lg cursor-pointer">
                <span>What are the legal practice specializations of Lawyer Sami Jadoon Advocate?</span>
                <span class="transition group-open:rotate-180 text-slate-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                The practice specializes in Criminal Justice law, Divorce and Family law, Tax law, Real Estate law, and Immigration law representation in {{ city }}.
              </p>
            </details>

            <details class="group bg-slate-50 border border-slate-200 rounded-xl p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-semibold text-slate-900 text-base sm:text-lg cursor-pointer">
                <span>Are legal consultation services available 24 hours a day?</span>
                <span class="transition group-open:rotate-180 text-slate-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                Yes. The office operates 24 hours a day, 7 days a week, accommodating urgent legal emergencies, bail matters, and client inquiries at any time.
              </p>
            </details>

            <details class="group bg-slate-50 border border-slate-200 rounded-xl p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-semibold text-slate-900 text-base sm:text-lg cursor-pointer">
                <span>Where is the office located in Lahore?</span>
                <span class="transition group-open:rotate-180 text-slate-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                The law office is located at D, Street# 13, Alamdar Rd, near Rangers Teaching Hospital Gate, Sector Cantt, Lahore, Pakistan.
              </p>
            </details>

            <details class="group bg-slate-50 border border-slate-200 rounded-xl p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between font-semibold text-slate-900 text-base sm:text-lg cursor-pointer">
                <span>How can I schedule a legal consultation?</span>
                <span class="transition group-open:rotate-180 text-slate-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm sm:text-base leading-relaxed">
                You can call directly at {{ formattedPhone }} or fill out the legal inquiry contact form on this website to prepare your message.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- 12. Contact Section & Contact Form -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <span class="text-xs font-bold tracking-widest text-amber-700 uppercase">Get In Touch</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2">
              Send a Legal Inquiry
            </h2>
            <p class="text-slate-600 text-base mt-2">
              Fill out your details below to prepare your consultation request directly.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Direct Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-xs space-y-6">
                <h3 class="font-serif text-xl font-bold text-slate-900 border-b border-slate-100 pb-3">
                  Direct Helpline
                </h3>

                <p class="text-sm text-slate-600 leading-relaxed">
                  For immediate assistance regarding urgent court filings or arrest bail representation, contact our helpline directly.
                </p>

                <div class="p-4 rounded-xl bg-slate-900 text-white space-y-2">
                  <div class="text-xs text-amber-400 font-semibold uppercase tracking-wider">Phone Consultation</div>
                  <a :href="telLink" class="text-xl font-bold text-white hover:text-amber-300 block">
                    {{ formattedPhone }}
                  </a>
                  <div class="text-xs text-slate-400">Lines monitored 24/7</div>
                </div>

                <div class="space-y-3 pt-2">
                  <div class="flex items-center gap-3 text-sm text-slate-700">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-amber-700 shrink-0" />
                    <span>Confidential Case Reviews</span>
                  </div>
                  <div class="flex items-center gap-3 text-sm text-slate-700">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-amber-700 shrink-0" />
                    <span>High Court & Trial Advocacy</span>
                  </div>
                  <div class="flex items-center gap-3 text-sm text-slate-700">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-amber-700 shrink-0" />
                    <span>Civil & Criminal Defense</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Form -->
            <div class="lg:col-span-7">
              <div class="bg-white border border-slate-200 rounded-2xl p-6 sm:p-8 shadow-xs">
                <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                  
                  <!-- Honeypot Field -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input 
                      type="text" 
                      id="website-hp" 
                      v-model="formState.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <div>
                    <label for="form-name" class="block text-sm font-semibold text-slate-900 mb-1">
                      Full Name <span class="text-red-600">*</span>
                    </label>
                    <input 
                      type="text" 
                      id="form-name" 
                      v-model="formState.name" 
                      required 
                      maxlength="100" 
                      autocomplete="name" 
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden text-sm text-slate-900"
                      :aria-invalid="!!formErrors.name" 
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      placeholder="Your complete name"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-red-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div>
                      <label for="form-email" class="block text-sm font-semibold text-slate-900 mb-1">
                        Email Address <span class="text-red-600">*</span>
                      </label>
                      <input 
                        type="email" 
                        id="form-email" 
                        v-model="formState.email" 
                        required 
                        maxlength="254" 
                        autocomplete="email" 
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden text-sm text-slate-900"
                        :aria-invalid="!!formErrors.email" 
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                        placeholder="you@example.com"
                      />
                      <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-red-600 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="form-phone" class="block text-sm font-semibold text-slate-900 mb-1">
                        Phone Number (Optional)
                      </label>
                      <input 
                        type="tel" 
                        id="form-phone" 
                        v-model="formState.phone" 
                        maxlength="30" 
                        autocomplete="tel" 
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden text-sm text-slate-900"
                        placeholder="+92 300 0000000"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="form-message" class="block text-sm font-semibold text-slate-900 mb-1">
                      Legal Inquiry / Case Overview <span class="text-red-600">*</span>
                    </label>
                    <textarea 
                      id="form-message" 
                      v-model="formState.message" 
                      required 
                      rows="4" 
                      maxlength="2000" 
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:ring-2 focus:ring-slate-900 focus:border-slate-900 outline-hidden text-sm text-slate-900 resize-y"
                      :aria-invalid="!!formErrors.message" 
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      placeholder="Briefly describe your legal concern..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-red-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <div class="text-xs text-slate-500 italic">
                    Note: Submitting this form opens your email application with your prepared message ready to send.
                  </div>

                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'" 
                    class="w-full min-h-[44px] px-6 py-3.5 rounded-xl bg-slate-900 hover:bg-slate-800 disabled:bg-slate-400 text-white font-semibold text-base transition-colors shadow-xs focus:outline-hidden focus:ring-2 focus:ring-slate-900"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Open Email App & Submit Inquiry</span>
                  </button>

                  <div 
                    v-if="formFeedbackMessage" 
                    aria-live="polite" 
                    class="p-4 rounded-lg text-sm"
                    :class="formStatus === 'error' ? 'bg-red-50 text-red-800 border border-red-200' : 'bg-emerald-50 text-emerald-800 border border-emerald-200'"
                  >
                    {{ formFeedbackMessage }}
                  </div>

                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 border-t border-slate-800 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8">
          <div class="space-y-3 md:col-span-2">
            <div class="text-white font-serif font-bold text-xl">{{ businessTitle }}</div>
            <p class="text-sm text-slate-400 max-w-md leading-relaxed">
              Advocate High Court legal representation and legal consultancy office in {{ borough }}, {{ city }}. Dedicated to protecting client interests with professional integrity 24 hours a day.
            </p>
          </div>

          <div>
            <div class="text-white font-semibold text-sm uppercase tracking-wider mb-3">Quick Anchors</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-amber-400 transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-amber-400 transition-colors">Practice Specializations</a></li>
              <li><a href="#reviews" class="hover:text-amber-400 transition-colors">Client Reviews</a></li>
              <li><a href="#location" class="hover:text-amber-400 transition-colors">Office Location</a></li>
            </ul>
          </div>

          <div>
            <div class="text-white font-semibold text-sm uppercase tracking-wider mb-3">Direct Contact</div>
            <ul class="space-y-2 text-sm">
              <li>📍 {{ fullAddress }}</li>
              <li>📞 <a :href="telLink" class="text-amber-400 hover:underline">{{ formattedPhone }}</a></li>
              <li>⏰ Open 24 Hours Daily</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row justify-between items-center text-xs text-slate-500 gap-4">
          <div>
            © {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
          </div>
          <div class="flex gap-4">
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-slate-400">Google Maps Profile</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a 
        :href="telLink" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-lg bg-amber-600 text-white font-bold text-sm shadow-xs active:bg-amber-700"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a 
        :href="mapsUrl" 
        target="_blank" 
        rel="noopener noreferrer" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-lg bg-slate-900 text-white font-bold text-sm shadow-xs active:bg-slate-950"
      >
        <UIcon name="i-lucide-navigation" class="size-4" />
        <span>Directions</span>
      </a>
    </div>
  </div>
</template>
