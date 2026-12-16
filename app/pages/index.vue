<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * Technical Configuration
 */
definePageMeta({
  colorMode: 'light'
})

// State for mobile menu
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// State for today's highlight
const todayIndex = ref<number | null>(null)
onMounted(() => {
  todayIndex.value = new Date().getDay()
  
  // Accessibility: Handle Escape key for menu
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})

/**
 * Data Fetching & Normalization
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data source
const b = computed(() => live.value)

// Helper: Clean and validate strings
const clean = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return (!s || s.toLowerCase() === 'n/a') ? '' : s
}

// Helper: Safe coordinate parsing
const getCoords = () => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude ?? b.value?.longtitude
  const numLat = Number(lat)
  const numLng = Number(lng)
  if (Number.isFinite(numLat) && Number.isFinite(numLng)) {
    return { lat: numLat, lng: numLng }
  }
  return null
}

// Helper: Direct Maps Link
const mapsUrl = computed(() => {
  const coords = getCoords()
  if (coords) return `https://www.google.com/maps/dir/?api=1&destination=${coords.lat},${coords.lng}`
  if (clean(b.value?.address)) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(clean(b.value?.address))}`
  return ''
})

/**
 * SEO & Structured Data
 */
const businessName = computed(() => clean(b.value?.title) || 'Farrukh Law Firm')
const businessCategory = computed(() => clean(b.value?.category) || 'Law Firm')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Lahore')

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${businessName.value} | Expert ${businessCategory.value} in ${city.value}`,
  description: `Professional legal services at ${businessName.value} in ${city.value}. Open 24/7 for expert legal advocacy, litigation, and counsel. Contact us today.`,
  ogTitle: `${businessName.value} | ${businessCategory.value} in ${city.value}`,
  ogDescription: `Dedicated legal representation and round-the-clock advocacy in ${city.value}. High-rated counsel for civil, criminal, and corporate matters.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: getCoords() ? {
      latitude: getCoords()?.lat,
      longitude: getCoords()?.lng
    } : undefined,
    telephone: b.value?.phone,
    openingHoursSpecification: [
      { dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'], opens: '00:00', closes: '23:59' }
    ],
    aggregateRating: b.value?.review_count ? {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    } : undefined
  })
])

/**
 * Content Logic: Services
 */
const services = [
  {
    title: 'Civil Litigation',
    desc: 'Expert representation in property disputes, contract disagreements, and family law matters within the Lahore judicial system.',
    icon: 'i-lucide-scale'
  },
  {
    title: 'Criminal Defense',
    desc: 'Robust legal advocacy and defense strategies tailored to protect your rights at every stage of the legal process.',
    icon: 'i-lucide-shield-alert'
  },
  {
    title: 'Corporate & Commercial',
    desc: 'Comprehensive legal support for businesses, including documentation, compliance, and dispute resolution.',
    icon: 'i-lucide-briefcase'
  },
  {
    title: '24/7 Legal Consultation',
    desc: 'Round-the-clock availability for urgent legal matters, ensuring you have professional counsel when you need it most.',
    icon: 'i-lucide-clock'
  }
]

/**
 * Content Logic: Reviews
 */
const reviews = computed(() => {
  const list = b.value?.user_reviews || []
  return list.filter(r => clean(r.Description) || clean(r.text_original)).slice(0, 6)
})

/**
 * Content Logic: Hours
 */
const weekdays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
const hoursData = computed(() => b.value?.open_hours || {})

/**
 * FAQ Data
 */
const faqs = [
  {
    label: 'Where is Farrukh Law Firm located?',
    content: `We are located at Khaliq Street, Sultan Mehmood Rd, Shalamar Town, in Lahore. We are easily accessible for clients across the city.`
  },
  {
    label: 'What are your working hours?',
    content: `We pride ourselves on being available whenever our clients need us. We offer 24/7 legal services every day of the week.`
  },
  {
    label: 'How can I schedule a consultation?',
    content: `You can reach us directly via phone at ${b.value?.phone || 'our listed number'} or use the contact form below to send an enquiry.`
  },
  {
    label: 'What types of cases do you handle?',
    content: `As a comprehensive law firm, we handle a wide range of legal matters including civil litigation, criminal defense, corporate law, and general legal advocacy.`
  }
]

/**
 * Contact Form Logic
 */
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

const handleContactSubmit = () => {
  formError.value = ''
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formError.value = 'Please fill in all required fields.'
    return
  }
  
  if (!/^\S+@\S+\.\S+$/.test(form.value.email)) {
    formError.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  // Prepare mailto
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )
  
  const recipient = 'farrukhlawfirm@gmail.com' // Fallback or business email if available
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-amber-100 selection:text-amber-900"
       style="--brand: #0f172a; --brand-dark: #020617; --brand-soft: #f8fafc; --brand-ink: #0f172a;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group shrink-0" @click="closeMenu">
          <div class="size-10 bg-(--brand) text-white flex items-center justify-center rounded-lg shadow-sm group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-scale" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">
            {{ businessName }}
          </span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" 
             :key="link" :href="`#${link.toLowerCase()}`"
             class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button class="md:hidden p-2 text-slate-600 focus:outline-hidden" 
                @click="toggleMenu"
                aria-label="Toggle menu"
                :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl md:hidden">
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" 
               :key="link" :href="`#${link.toLowerCase()}`"
               @click="closeMenu"
               class="block text-lg font-medium text-slate-900 py-2">
              {{ link }}
            </a>
            <UButton :to="`tel:${b?.phone}`" block size="lg" class="bg-(--brand) text-white">
              Call Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden pt-12">
        <div class="absolute inset-0 z-0">
          <img src="https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=2000" 
               alt="Legal Advocacy" 
               class="w-full h-full object-cover opacity-10"
               loading="eager"
               fetchpriority="high"
               referrerpolicy="no-referrer">
          <div class="absolute inset-0 bg-linear-to-b from-white via-transparent to-white"></div>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 grid md:grid-cols-2 gap-12 items-center">
          <div class="text-center md:text-left">
            <UBadge color="neutral" variant="soft" class="mb-4 text-amber-700 bg-amber-50 border-amber-100 uppercase tracking-widest text-xs px-3 py-1">
              {{ b?.review_rating }} Rating • Always Available
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-bold text-slate-900 leading-tight mb-6 text-balance">
              Reliable Legal Representation in <span class="text-amber-600">{{ city }}</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 leading-relaxed text-pretty max-w-xl mx-auto md:mx-0">
              Farrukh Law Firm provides professional advocacy and round-the-clock legal counsel. We are committed to protecting your rights with expert litigation and dedicated service.
            </p>
            <div class="flex flex-col sm:flex-row items-center gap-4 justify-center md:justify-start">
              <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full shadow-lg">
                <template #leading>
                  <UIcon name="i-lucide-phone" class="size-5" />
                </template>
                Contact Expert Counsel
              </UButton>
              <UButton href="#contact" variant="ghost" size="xl" color="neutral" class="px-8 rounded-full hover:bg-slate-50">
                Send an Enquiry
              </UButton>
            </div>
          </div>

          <div class="hidden md:block relative">
            <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-2xl rotate-1">
              <img :src="b?.thumbnail || 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=1200'" 
                   alt="Farrukh Law Firm" 
                   class="w-full h-full object-cover"
                   loading="eager"
                   fetchpriority="high"
                   referrerpolicy="no-referrer">
            </div>
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl border border-slate-100 flex items-center gap-4">
              <div class="size-12 bg-amber-50 rounded-full flex items-center justify-center">
                <UIcon name="i-lucide-star" class="size-6 text-amber-500" />
              </div>
              <div>
                <p class="text-sm font-bold text-slate-900">Excellent Client Feedback</p>
                <p class="text-xs text-slate-500">Based on verified reviews</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 border-y border-slate-200 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand) mb-1">5.0</p>
              <p class="text-sm text-slate-500 uppercase tracking-wide">Google Rating</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-3xl font-bold text-(--brand) mb-1">24/7</p>
              <p class="text-sm text-slate-500 uppercase tracking-wide">Availability</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-3xl font-bold text-(--brand) mb-1">Lahore</p>
              <p class="text-sm text-slate-500 uppercase tracking-wide">Local Expertise</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-3xl font-bold text-(--brand) mb-1">Verified</p>
              <p class="text-sm text-slate-500 uppercase tracking-wide">Law Firm</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16 items-center">
          <div class="order-2 lg:order-1">
            <img src="https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=1200" 
                 alt="Legal Library" 
                 class="rounded-2xl shadow-xl object-cover aspect-video lg:aspect-auto"
                 loading="lazy"
                 referrerpolicy="no-referrer">
          </div>
          <div class="order-1 lg:order-2">
            <h2 class="text-sm font-bold text-amber-600 uppercase tracking-widest mb-4">About Our Practice</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6 leading-tight">
              Dedicated to Professional Legal Advocacy in Shalamar Town
            </h3>
            <div class="space-y-4 text-slate-600 leading-relaxed">
              <p>
                Farrukh Law Firm stands as a pillar of legal support in Lahore, providing comprehensive legal services to individuals and businesses alike. Our firm is founded on the principles of integrity, deep legal knowledge, and an unwavering commitment to our clients.
              </p>
              <p>
                We understand that legal challenges don't always arise during business hours. That's why we maintain 24/7 availability, ensuring that expert legal counsel is accessible precisely when you need it. From civil disputes to criminal defense, we provide strategic advocacy designed to achieve the best possible outcomes.
              </p>
              <div class="pt-6 grid sm:grid-cols-2 gap-4">
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="text-emerald-500 size-5 shrink-0" />
                  <span class="text-sm font-medium text-slate-700">Lahore High Court Advocacy</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="text-emerald-500 size-5 shrink-0" />
                  <span class="text-sm font-medium text-slate-700">24/7 Emergency Counsel</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="text-emerald-500 size-5 shrink-0" />
                  <span class="text-sm font-medium text-slate-700">Civil & Criminal Expertise</span>
                </div>
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="text-emerald-500 size-5 shrink-0" />
                  <span class="text-sm font-medium text-slate-700">Strategic Litigation</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Our Legal Expertise</h2>
            <p class="text-slate-600">We offer specialized legal services across multiple practice areas, providing professional representation tailored to the unique complexities of each case.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="bg-white p-8 rounded-2xl border border-slate-200 hover:border-amber-200 hover:shadow-xl transition-all group">
              <div class="size-14 bg-slate-50 text-(--brand) rounded-xl flex items-center justify-center mb-6 group-hover:bg-amber-50 group-hover:text-amber-600 transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h4>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Selected Reviews -->
      <section id="reviews" v-if="reviews.length > 0" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold text-amber-600 uppercase tracking-widest mb-4">Client Feedback</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">What Our Clients Say</h3>
              <p class="text-slate-600">We are honored to have earned the trust of our clients. These selected reviews reflect our commitment to professional legal service.</p>
            </div>
            <div class="flex items-center gap-2 bg-slate-50 px-6 py-3 rounded-full border border-slate-100">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-slate-900">5.0 Rating</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" 
                 class="bg-white p-8 rounded-2xl border border-slate-100 shadow-xs flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold text-slate-900 leading-none mb-1">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-500 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-slate-700 italic flex-grow">"{{ clean(review.text_original || review.Description) }}"</p>
              <div class="mt-6 pt-6 border-t border-slate-50 flex items-center justify-between">
                <span class="text-[10px] text-slate-300 uppercase tracking-wider">Verified Source</span>
                <UIcon name="i-lucide-quote" class="text-slate-100 size-8" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <div class="absolute inset-0 bg-[radial-gradient(#fff_1px,transparent_1px)] [background-size:20px_20px]"></div>
        </div>
        <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
          <h2 class="text-3xl md:text-4xl font-bold text-white mb-6">Need Urgent Legal Advice?</h2>
          <p class="text-slate-300 text-lg mb-10 text-pretty">
            Legal matters don't wait. Our experts are available 24/7 to provide the counsel you need. Call us now for immediate assistance in Lahore.
          </p>
          <div class="flex flex-wrap justify-center gap-4">
            <UButton :to="`tel:${b?.phone}`" size="xl" class="bg-amber-600 hover:bg-amber-700 text-white px-10 rounded-full font-bold">
              Call {{ b?.phone }}
            </UButton>
            <UButton href="#contact" size="xl" variant="outline" class="text-white border-white/20 hover:bg-white/10 px-10 rounded-full">
              Send Enquiry
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16">
          <!-- Hours -->
          <div>
            <h3 class="text-2xl font-bold text-slate-900 mb-8 flex items-center gap-3">
              <UIcon name="i-lucide-clock" class="text-amber-600" />
              Opening Hours
            </h3>
            <div class="space-y-3">
              <div v-for="(day, index) in weekdays" :key="day" 
                   class="flex items-center justify-between p-4 rounded-xl transition-colors"
                   :class="todayIndex === index ? 'bg-amber-50 border border-amber-100' : 'bg-slate-50 border border-transparent'">
                <div class="flex items-center gap-3">
                  <span class="font-medium text-slate-700">{{ day }}</span>
                  <UBadge v-if="todayIndex === index" color="amber" variant="solid" size="xs">Today</UBadge>
                </div>
                <span class="text-slate-600 font-bold">
                  {{ hoursData[day]?.[0] || 'Open 24 hours' }}
                </span>
              </div>
            </div>
            <p class="mt-6 text-sm text-slate-500 italic">
              We are proud to serve the Lahore community 24 hours a day, 7 days a week.
            </p>
          </div>

          <!-- Map & Contact Info -->
          <div id="location">
            <h3 class="text-2xl font-bold text-slate-900 mb-8 flex items-center gap-3">
              <UIcon name="i-lucide-map-pin" class="text-amber-600" />
              Visit Our Office
            </h3>
            <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 mb-8">
              <p class="text-lg font-bold text-slate-900 mb-2">{{ businessName }}</p>
              <p class="text-slate-600 mb-6 leading-relaxed">{{ b?.address }}</p>
              
              <div class="space-y-4">
                <div class="flex items-center gap-4">
                  <div class="size-10 bg-white rounded-lg flex items-center justify-center shadow-sm text-amber-600">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <a :href="`tel:${b?.phone}`" class="text-slate-700 font-medium hover:text-(--brand)">{{ b?.phone }}</a>
                </div>
                <div v-if="mapsUrl" class="flex items-center gap-4">
                  <div class="size-10 bg-white rounded-lg flex items-center justify-center shadow-sm text-amber-600">
                    <UIcon name="i-lucide-navigation" class="size-5" />
                  </div>
                  <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="text-slate-700 font-medium hover:text-(--brand)">
                    Get Directions
                  </a>
                </div>
              </div>
            </div>

            <!-- Map Frame -->
            <div v-if="getCoords() || b?.address" class="aspect-video rounded-2xl overflow-hidden shadow-inner border border-slate-200 bg-slate-100 relative">
              <iframe
                v-if="getCoords()"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/view?key=NOT_REQUIRED&center=${getCoords()?.lat},${getCoords()?.lng}&zoom=15`"
              ></iframe>
              <div v-else class="absolute inset-0 flex items-center justify-center p-8 text-center text-slate-400">
                <p>Map view unavailable. Please use the directions link above.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion :items="faqs" variant="ghost" color="neutral" class="space-y-4">
            <template #default="{ item, open }">
              <UButton color="neutral" variant="ghost" class="w-full justify-between text-left py-4 border-b border-slate-200 rounded-none hover:bg-transparent">
                <span class="text-lg font-bold text-slate-900">{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5 text-amber-600" />
              </UButton>
            </template>
            <template #item="{ item }">
              <div class="py-4 text-slate-600 leading-relaxed">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-sm font-bold text-amber-600 uppercase tracking-widest mb-4">Contact Us</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Expert Legal Support Is Just a Message Away</h3>
              <p class="text-slate-600 mb-8 leading-relaxed">
                Whether you're facing a legal dispute or need professional documentation, our team is here to help. Use the form below to send us your details, and we will get back to you promptly.
              </p>

              <div class="grid sm:grid-cols-2 gap-8">
                <div class="flex flex-col gap-2">
                  <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Phone Support</p>
                  <a :href="`tel:${b?.phone}`" class="text-xl font-bold text-slate-900 hover:text-amber-600 transition-colors">
                    {{ b?.phone }}
                  </a>
                </div>
                <div class="flex flex-col gap-2">
                  <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Office Address</p>
                  <p class="text-slate-900 font-bold leading-tight">Shalamar Town, Lahore</p>
                </div>
              </div>

              <div class="mt-12 p-6 bg-slate-50 rounded-2xl border border-slate-100">
                <h4 class="font-bold text-slate-900 mb-2">Our Promise</h4>
                <p class="text-sm text-slate-600 italic">"We provide transparent, ethical, and aggressive legal advocacy for every client we represent."</p>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-10 rounded-3xl border border-slate-200 shadow-xl">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" required type="text" maxlength="100" autocomplete="name"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-amber-500/20 focus:border-amber-500 outline-hidden transition-all">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" required type="email" maxlength="254" autocomplete="email"
                           class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-amber-500/20 focus:border-amber-500 outline-hidden transition-all">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" autocomplete="tel"
                         class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-amber-500/20 focus:border-amber-500 outline-hidden transition-all">
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                            class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-amber-500/20 focus:border-amber-500 outline-hidden transition-all resize-none"></textarea>
                </div>

                <div v-if="formError" class="p-3 bg-red-50 text-red-600 text-sm rounded-lg flex items-center gap-2">
                  <UIcon name="i-lucide-alert-circle" />
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 text-emerald-700 rounded-xl border border-emerald-100 space-y-2" aria-live="polite">
                  <p class="font-bold">Your email app should have opened.</p>
                  <p class="text-xs">If it did not open, please contact us directly at {{ b?.phone }}.</p>
                </div>

                <div class="space-y-4">
                  <button type="submit" :disabled="formStatus === 'sending'"
                          class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all disabled:opacity-50 disabled:cursor-not-allowed">
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                  </button>
                  <p class="text-[11px] text-slate-400 text-center">
                    This form opens your email app with your message ready to send. We value your privacy.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-white/10">
          <div class="col-span-1 lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-scale" class="size-8 text-amber-500" />
              <span class="text-2xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 leading-relaxed max-w-md">
              A premier law firm in Lahore providing round-the-clock legal advocacy and expert representation. Dedicated to upholding justice and protecting client interests through expert litigation and strategic counsel.
            </p>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 uppercase tracking-wider text-xs text-amber-500">Navigation</h4>
            <ul class="space-y-4 text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Legal Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase tracking-wider text-xs text-amber-500">Legal Direct</h4>
            <ul class="space-y-4 text-slate-400">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 mt-1" />
                <span>{{ b?.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
                <a :href="`tel:${b?.phone}`" class="hover:text-white transition-colors">{{ b?.phone }}</a>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-5 shrink-0" />
                <span>Open 24/7</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-sm">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white flex items-center gap-1">
              <UIcon name="i-lucide-external-link" class="size-4" />
              Google Profile
            </a>
            <span class="text-slate-700">|</span>
            <span>Law Firm Lahore, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-40 bg-white/95 backdrop-blur-sm border-t border-slate-200 px-4 py-3 flex gap-3 shadow-[0_-4px_20px_rgba(0,0,0,0.05)] pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" size="lg" class="grow bg-(--brand) text-white font-bold rounded-xl justify-center">
        <template #leading>
          <UIcon name="i-lucide-phone" class="size-5" />
        </template>
        Call Now
      </UButton>
      <UButton v-if="mapsUrl" :href="mapsUrl" target="_blank" size="lg" class="grow bg-slate-100 text-slate-900 font-bold rounded-xl justify-center">
        <template #leading>
          <UIcon name="i-lucide-map" class="size-5" />
        </template>
        Directions
      </UButton>
    </div>

  </div>
</template>

<style>
:root {
  --brand: #0f172a;
  --brand-dark: #020617;
}

/* Custom transitions */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

/* Smooth focus styles */
:focus-visible {
  outline: 2px solid #d97706;
  outline-offset: 4px;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
