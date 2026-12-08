<script setup lang="ts">
import { computed, ref, onMounted } from 'vue'

/**
 * TECHNICAL CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & DEFENSIVE NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source
const b = computed(() => live.value || null)

// Reusable normalization helpers
const cleanStr = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

const safeArr = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []
const safeNum = (val: unknown): number | null => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Derived properties for UI logic
const businessName = computed(() => cleanStr(b.value?.title) || 'Basit Waheed Advocate House')
const businessCategory = computed(() => cleanStr(b.value?.category) || 'Criminal Justice Attorney')
const phoneNumber = computed(() => cleanStr(b.value?.phone))
const fullAddress = computed(() => cleanStr(b.value?.address))
const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'Lahore')
const rating = computed(() => safeNum(b.value?.review_rating))
const reviewCount = computed(() => safeNum(b.value?.review_count))

// Timezone and Hours Logic
const isMounted = ref(false)
const todayDay = ref('')
onMounted(() => {
  isMounted.ref = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const date = b.value?.timezone 
      ? new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: b.value.timezone }).format(new Date())
      : days[new Date().getDay()]
    todayDay.value = date
  } catch {
    todayDay.value = days[new Date().getDay()]
  }
})

/**
 * SEO & OG DATA
 */
useSeoMeta({
  title: `${businessName.value} | Legal Excellence in ${city.value}`,
  description: `Professional ${businessCategory.value} in ${city.value}. High-rated legal petitions and corporate legal services with over 10 years of panel expertise.`,
  ogTitle: `${businessName.value} - Criminal Justice Attorney`,
  ogDescription: `Trusted legal expert in ${city.value} specializing in criminal justice and corporate petitions.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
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
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK',
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    telephone: phoneNumber.value,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] ? hours[0].split('–')[0] : '',
      closes: Array.isArray(hours) && hours[0] ? hours[0].split('–')[1] : '',
    })),
  })
])

/**
 * UI STATE
 */
const isMobileMenuOpen = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContact = () => {
  if (contactForm.value.website) {
    contactStatus.value = 'success'
    return
  }
  
  const recipient = 'waheedbasit.law@example.com' // Fallback derived placeholder as no email in JSON
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone}\n\n` +
    `Message:\n${contactForm.value.message}`
  )
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  contactStatus.value = 'success'
}

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

// Nav links based on data
const navLinks = computed(() => {
  const links = [
    { label: 'About', to: '#about' },
    { label: 'Reviews', to: '#reviews' },
    { label: 'Location', to: '#location' }
  ]
  return links
})

const services = [
  { 
    title: 'Criminal Defense', 
    desc: 'Expert representation for legal petitions and criminal justice proceedings in Lahore.',
    icon: 'i-lucide-shield-alert'
  },
  { 
    title: 'Legal Petitions', 
    desc: 'Serious and thorough preparation of legal documents and court petitions.',
    icon: 'i-lucide-file-text'
  },
  { 
    title: 'Corporate Advisory', 
    desc: 'Trusted legal support for major corporations and panel expertise.',
    icon: 'i-lucide-building-2'
  }
]

const reviews = computed(() => {
  return safeArr<any>(b.value?.user_reviews)
    .filter(r => cleanStr(r.Description) || cleanStr(r.text_original))
    .slice(0, 6)
})

const faqs = computed(() => {
  const items = []
  if (phoneNumber.value) items.push({ q: 'How can I schedule a consultation?', a: `You can reach Basit Waheed Advocate at ${phoneNumber.value}. Appointments are recommended for all legal consultations.` })
  if (b.value?.open_hours) items.push({ q: 'What are your office hours?', a: 'The office typically operates in the evening from 6:00 PM to 10:00 PM on weekdays. Please check the specific hours section for daily details.' })
  if (fullAddress.value) items.push({ q: 'Where is the legal practice located?', a: `We are located at ${fullAddress.value} in the Allama Iqbal Town area of Lahore.` })
  items.push({ q: 'What legal areas do you specialize in?', a: 'The practice focuses on criminal justice, legal petitions, and corporate panel representation.' })
  return items
})

const mapUrl = computed(() => {
  const lat = safeNum(b.value?.latitude)
  const lon = safeNum(b.value?.longitude || b.value?.longtitude)
  if (lat && lon) {
    return `https://maps.google.com/maps?q=${lat},${lon}&t=&z=15&ie=UTF8&iwloc=&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  const lat = safeNum(b.value?.latitude)
  const lon = safeNum(b.value?.longitude || b.value?.longtitude)
  if (lat && lon) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100"
    :style="{
      '--brand': '#1e3a8a',
      '--brand-dark': '#172554',
      '--brand-soft': '#eff6ff',
      '--brand-ink': '#1e3a8a'
    }"
  >
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:border-b-2 focus:border-(--brand)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) rounded flex items-center justify-center text-white shadow-sm group-hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <span class="font-bold text-lg tracking-tight text-slate-800">{{ businessName }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a 
            v-for="link in navLinks" 
            :key="link.to" 
            :href="link.to"
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
          >
            {{ link.label }}
          </a>
          <UButton 
            v-if="phoneNumber"
            :to="`tel:${phoneNumber}`"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-full font-semibold shadow-sm transition-all"
          >
            Call for Consultation
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600"
          @click="toggleMobileMenu"
          aria-label="Toggle menu"
          :aria-expanded="isMobileMenuOpen"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-[-10px] opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-[-10px] opacity-0"
      >
        <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-slate-100 px-4 py-6 flex flex-col gap-4 shadow-xl">
          <a 
            v-for="link in navLinks" 
            :key="link.to" 
            :href="link.to"
            class="text-lg font-medium p-2 text-slate-700 active:bg-slate-50 rounded"
            @click="isMobileMenuOpen = false"
          >
            {{ link.label }}
          </a>
          <div class="pt-4 border-t border-slate-100">
            <UButton 
              v-if="phoneNumber"
              :to="`tel:${phoneNumber}`"
              block
              class="bg-(--brand) hover:bg-(--brand-dark) text-white py-3 rounded-lg font-bold"
            >
              Call {{ phoneNumber }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="relative bg-slate-50 pt-16 pb-24 md:pt-24 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 relative z-10">
          <div class="max-w-3xl">
            <UBadge 
              variant="subtle" 
              class="mb-6 bg-blue-50 text-(--brand-ink) border-blue-100 px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider"
            >
              {{ businessCategory }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 leading-tight mb-6 text-balance">
              {{ businessName }}
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
              A trusted legal expert in Lahore known for thorough legal petitions and dedicated criminal justice representation. Serving both individuals and major corporate panels.
            </p>
            
            <div class="flex flex-col sm:flex-row items-center gap-4">
              <UButton 
                v-if="phoneNumber"
                :to="`tel:${phoneNumber}`"
                size="xl"
                class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl shadow-lg hover:shadow-xl transition-all font-bold"
              >
                Schedule Meeting
              </UButton>
              <UButton 
                href="#location"
                variant="outline"
                size="xl"
                class="w-full sm:w-auto border-slate-300 text-slate-700 hover:bg-white px-8 py-4 rounded-xl font-bold transition-all"
              >
                View Directions
              </UButton>
            </div>

            <div v-if="rating" class="mt-12 flex items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" :class="i > Math.floor(rating) ? 'text-slate-200' : ''" />
              </div>
              <span class="text-slate-700 font-semibold">{{ rating }} / 5</span>
              <span class="text-slate-400">|</span>
              <span class="text-slate-600">{{ reviewCount }} Verified Client Reviews</span>
            </div>
          </div>
        </div>

        <!-- Decorative background element -->
        <div class="absolute top-0 right-0 w-1/3 h-full bg-linear-to-bl from-blue-100/50 to-transparent -skew-x-12 translate-x-20 hidden lg:block"></div>
      </section>

      <!-- Highlights/Quick Info -->
      <section class="bg-white border-y border-slate-100 py-12">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex items-start gap-3">
              <div class="size-10 rounded-lg bg-blue-50 flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wide">Location</p>
                <p class="text-sm font-semibold text-slate-700">{{ city }}</p>
              </div>
            </div>
            <div class="flex items-start gap-3">
              <div class="size-10 rounded-lg bg-blue-50 flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wide">Today</p>
                <p class="text-sm font-semibold text-slate-700">
                  <template v-if="isMounted && b?.open_hours?.[todayDay]">
                    {{ b.open_hours[todayDay][0] }}
                  </template>
                  <template v-else>Evening Appts</template>
                </p>
              </div>
            </div>
            <div class="flex items-start gap-3">
              <div class="size-10 rounded-lg bg-blue-50 flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-check-circle" class="size-5" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wide">Status</p>
                <p class="text-sm font-semibold text-slate-700">Practicing</p>
              </div>
            </div>
            <div class="flex items-start gap-3">
              <div class="size-10 rounded-lg bg-blue-50 flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <div>
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wide">Experience</p>
                <p class="text-sm font-semibold text-slate-700">10+ Years</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About & Services -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20 items-center">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8">Professional Integrity in Legal Practice</h2>
              <div class="space-y-6 text-slate-600 leading-relaxed text-pretty">
                <p>
                  Basit Waheed Advocate has built a strong reputation in Lahore as a meticulous and trustworthy legal professional. Specializing in criminal justice and legal petitions, the practice is defined by the seriousness and thoroughness applied to every case.
                </p>
                <p>
                  Beyond individual representation, Basit Waheed provides high-level legal services to major corporations. Notably, he has served on the legal panel for Daewoo for approximately ten years, demonstrating long-term reliability and professional competence in the corporate legal sector.
                </p>
                <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 italic">
                  "Known for the seriousness with which he takes up legal petitions... quickly building his reputation as a good, trustworthy legal expert."
                  <p class="mt-4 text-sm font-bold text-slate-900 not-italic">— Hamid Raza Khan, Client Review</p>
                </div>
              </div>
            </div>
            
            <div class="grid gap-6">
              <div v-for="svc in services" :key="svc.title" class="group bg-white p-8 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-all hover:border-(--brand)/20">
                <div class="size-14 bg-blue-50 rounded-xl flex items-center justify-center text-(--brand-ink) mb-6 transition-colors group-hover:bg-(--brand) group-hover:text-white">
                  <UIcon :name="svc.icon" class="size-8" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">{{ svc.title }}</h3>
                <p class="text-slate-600 leading-relaxed">{{ svc.desc }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Client Testimonials</h2>
              <p class="text-slate-600">Hear from individuals and organizations who have trusted our legal counsel.</p>
            </div>
            <div v-if="rating" class="flex items-center gap-2 bg-white px-4 py-2 rounded-full shadow-sm border border-slate-100">
              <span class="text-lg font-bold text-slate-900">{{ rating }}</span>
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <span class="text-slate-400 text-sm">/ 5 Rating</span>
            </div>
          </div>

          <div v-if="reviews.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in reviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm flex flex-col"
            >
              <div class="flex items-center gap-4 mb-6">
                <img 
                  v-if="review.ProfilePicture" 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  class="size-12 rounded-full bg-slate-100 object-cover"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="size-12 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                  {{ review.Name?.[0] || 'U' }}
                </div>
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400">{{ review.When || 'Recently' }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" :class="i > (review.Rating || 5) ? 'text-slate-100' : ''" />
              </div>
              <p class="text-slate-600 leading-relaxed text-sm grow italic">
                "{{ cleanStr(review.Description || review.text_original) }}"
              </p>
            </div>
          </div>
          <div v-else class="text-center py-12">
            <p class="text-slate-500 italic">No detailed reviews available at this time.</p>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section v-if="faqs.length > 0" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqs" 
              :key="idx"
              class="group border border-slate-100 rounded-2xl overflow-hidden bg-slate-50"
            >
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-800 hover:bg-slate-100 transition-colors">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Location -->
      <section id="location" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold mb-8">Contact Our Chambers</h2>
              <p class="text-slate-400 mb-12 leading-relaxed text-pretty">
                Legal consultations are available by appointment. For serious legal inquiries regarding petitions or corporate advisory, please use the contact information below.
              </p>

              <div class="space-y-8">
                <div v-if="phoneNumber" class="flex items-start gap-6 group">
                  <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center text-blue-400 shrink-0 group-hover:bg-(--brand) transition-colors">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Direct Phone</p>
                    <a :href="`tel:${phoneNumber}`" class="text-2xl font-bold hover:text-blue-400 transition-colors">{{ phoneNumber }}</a>
                  </div>
                </div>

                <div v-if="fullAddress" class="flex items-start gap-6">
                  <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center text-blue-400 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Office Address</p>
                    <p class="text-lg text-slate-300 leading-relaxed">{{ fullAddress }}</p>
                    <UButton 
                      :href="directionsUrl"
                      target="_blank"
                      variant="link"
                      class="p-0 text-blue-400 font-bold mt-2"
                    >
                      Get Directions <UIcon name="i-lucide-external-link" class="ml-1 size-4" />
                    </UButton>
                  </div>
                </div>

                <div v-if="b?.open_hours" class="flex items-start gap-6">
                  <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center text-blue-400 shrink-0">
                    <UIcon name="i-lucide-calendar" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Operating Hours</p>
                    <ul class="grid grid-cols-2 gap-x-8 gap-y-1 text-slate-400 text-sm">
                      <li v-for="(hours, day) in b.open_hours" :key="day" :class="isMounted && todayDay === day ? 'text-white font-bold' : ''">
                        <span class="w-20 inline-block">{{ day }}:</span>
                        <span>{{ hours[0] || 'Closed' }}</span>
                      </li>
                    </ul>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white rounded-3xl p-8 shadow-2xl">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send a Message</h3>
              <p class="text-slate-500 mb-8 text-sm">This form will open your email client with your message ready to send.</p>
              
              <form @submit.prevent="handleContact" class="space-y-5">
                <!-- Honeypot -->
                <input type="text" v-model="contactForm.website" class="hidden" aria-hidden="true" tabindex="-1" autocomplete="off" />
                
                <div class="grid md:grid-cols-2 gap-5">
                  <div class="space-y-2">
                    <label class="block text-sm font-bold text-slate-700" for="name">Your Name</label>
                    <input 
                      id="name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                      placeholder="Full Name"
                    />
                  </div>
                  <div class="space-y-2">
                    <label class="block text-sm font-bold text-slate-700" for="email">Email Address</label>
                    <input 
                      id="email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                      placeholder="your@email.com"
                    />
                  </div>
                </div>
                <div class="space-y-2">
                  <label class="block text-sm font-bold text-slate-700" for="phone">Phone Number (Optional)</label>
                  <input 
                    id="phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all"
                    placeholder="+92..."
                  />
                </div>
                <div class="space-y-2">
                  <label class="block text-sm font-bold text-slate-700" for="message">Your Inquiry</label>
                  <textarea 
                    id="message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)/20 focus:border-(--brand) transition-all resize-none"
                    placeholder="Tell us about your legal requirements..."
                  ></textarea>
                </div>

                <UButton 
                  type="submit"
                  block
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all"
                >
                  Prepare Email
                </UButton>
                
                <p v-if="contactStatus === 'success'" class="text-center text-sm text-green-600 font-bold mt-4" aria-live="polite">
                   Your email app should have opened. If not, contact {{ phoneNumber }} directly.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map -->
      <section v-if="mapUrl" class="h-[450px] bg-slate-100">
        <iframe
          :src="mapUrl"
          width="100%"
          height="100%"
          frameborder="0"
          style="border:0;"
          allowfullscreen=""
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
          title="Office Location Map"
        ></iframe>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 py-16 pb-32 md:pb-16">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-scale" class="size-6 text-(--brand-ink)" />
              <span class="font-bold text-xl text-slate-900">{{ businessName }}</span>
            </div>
            <p class="text-slate-500 max-w-md leading-relaxed text-pretty">
              Professional legal advocacy and consulting based in Lahore. Specialized in criminal justice, petitions, and corporate legal panels with a reputation for seriousness and trust.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold text-slate-900 mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-slate-600 hover:text-(--brand-ink) transition-colors text-sm font-medium">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="font-bold text-slate-900 mb-6">Practice Info</h4>
            <ul class="space-y-4">
              <li class="flex items-center gap-2 text-sm text-slate-600">
                <UIcon name="i-lucide-award" class="size-4" /> 10+ Year Panel Record
              </li>
              <li class="flex items-center gap-2 text-sm text-slate-600">
                <UIcon name="i-lucide-check-circle" class="size-4" /> Trusted Expert
              </li>
              <li class="flex items-center gap-2 text-sm text-slate-600">
                <UIcon name="i-lucide-users" class="size-4" /> Corporate Panelist
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-100 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-sm text-slate-400">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
             <UBadge variant="subtle" class="text-xs">Lahore High Court Bar Associate</UBadge>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 shadow-[0_-8px_30px_rgb(0,0,0,0.12)] p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex gap-3">
      <UButton 
        v-if="phoneNumber"
        :to="`tel:${phoneNumber}`"
        size="lg"
        class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold flex items-center justify-center gap-2 rounded-xl"
      >
        <UIcon name="i-lucide-phone" class="size-5" /> Call Now
      </UButton>
      <UButton 
        :href="directionsUrl"
        target="_blank"
        variant="outline"
        size="lg"
        class="grow border-slate-200 text-slate-700 font-bold flex items-center justify-center gap-2 rounded-xl"
      >
        <UIcon name="i-lucide-map" class="size-5" /> Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Smooth brand transitions */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 300ms;
}

/* Remove default summary marker */
summary::-webkit-details-marker {
  display: none;
}

/* Base focus styles */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}
</style>
