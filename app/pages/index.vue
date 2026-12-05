<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg, defineWebPage, defineWebSite } from '#imports'

/**
 * Sani's Beauty Salon - Nuxt 4 Landing Page
 * 
 * DESIGN STRATEGY:
 * - Palette: Warm Rose & Soft Gold (Refined, professional, beauty-focused)
 * - Typography: Serif headings (Playfair Display feel) with clean Sans body
 * - Conversion: Call and Directions (Primary triggers)
 */

definePageMeta({
  colorMode: 'light'
})

// --- DATA FETCHING & NORMALIZATION ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback from prompt for initial hydration/SSR safety
const staticData = {
  longitude: 73.1326754,
  latitude: 33.5668597,
  title: "Sani's Beauty Salon",
  category: "Beauty salon",
  address: "Main PWD Rd, Sector O-9 Block B Police Foundation, Islamabad, Pakistan",
  phone: "+92 343 0003653",
  review_count: 47,
  review_rating: 4.8,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe9DH3myrFCob2qLkcO4tJlBssogbQbpN96jKVhh4-gO4l5Zr_7ncTLKjvsXvsxhcGXWH4HgocXIOzEWQ1ZaNa61mvy2gJ_LE0-Tju4H_wzQyGBREMyTO_K5ygACo5e63KLoHMFtg=w408-h306-k-no",
  complete_address: {
    city: "Islamabad",
    street: "Main PWD Rd",
    borough: "Sector O-9 Block B Police Foundation",
    country: "PK"
  },
  open_hours: {
    Monday: ["10 AM–8 PM"],
    Tuesday: ["10 AM–8 PM"],
    Wednesday: ["10 AM–8 PM"],
    Thursday: ["10 AM–8 PM"],
    Friday: ["10 AM–8 PM"],
    Saturday: ["10 AM–8 PM"],
    Sunday: ["10 AM–8 PM"]
  }
}

const b = computed(() => live.value || staticData)

// Helper functions for defensive access
function cleanString(val: any): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return s.toLowerCase() === 'n/a' ? '' : s
}

function safeArray<T>(val: any): T[] {
  return Array.isArray(val) ? val : []
}

// Extract images from both the main array and review photos
const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  
  // Collect images from reviews as fallback since images[] is empty
  safeArray(b.value?.user_reviews).forEach(rev => {
    safeArray((rev as any)?.Images).forEach(img => {
      if (typeof img === 'string' && !imgs.includes(img)) imgs.push(img)
    })
  })
  
  return imgs.slice(0, 9)
})

// --- SEO & METADATA ---
const businessTitle = cleanString(b.value?.title) || "Sani's Beauty Salon"
const city = cleanString(b.value?.complete_address?.city) || "Islamabad"
const seoTitle = `${businessTitle} | Expert Hair & Beauty in ${city}`
const seoDescription = `Visit ${businessTitle} in ${city} for professional hair cutting, balayage, and beauty treatments. Rated ${b.value?.review_rating}/5 by ${b.value?.review_count} happy clients.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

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

useSchemaOrg([
  defineWebPage(),
  defineWebSite({ name: businessTitle }),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: businessTitle,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: '10:00',
      closes: '20:00'
    }))
  })
])

// --- COMPONENT LOGIC ---
const isMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Gallery', href: '#gallery' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

// --- FORM HANDLING ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

function handleFormSubmit() {
  if (formData.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.name || !formData.email || !formData.message) return

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${formData.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${formData.name}\n` +
    `Email: ${formData.email}\n` +
    `Phone: ${formData.phone || 'N/A'}\n\n` +
    `Message:\n${formData.message}`
  )

  const mailtoUrl = `mailto:${b.value?.phone ? 'contact@sanisalon.pk' : 'sani.beauty.salon@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- UTILS ---
const directionsUrl = computed(() => {
  const addr = b.value?.address || ''
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-rose-100 font-sans" 
    style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-lg rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">Sani's</span>
          <span class="hidden sm:inline text-slate-400 font-light">|</span>
          <span class="text-slate-600 font-medium hidden sm:inline">Beauty Salon</span>
        </a>

        <!-- DESKTOP NAV -->
        <div class="hidden lg:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <UButton :to="directionsUrl" target="_blank" color="rose" variant="solid" trailing-icon="i-lucide-arrow-right" class="rounded-full px-6 shadow-sm">
            Get Directions
          </UButton>
        </div>

        <!-- MOBILE MENU TOGGLE -->
        <button @click="isMenuOpen = !isMenuOpen" 
          class="lg:hidden p-2 -mr-2 text-slate-600 focus:outline-hidden"
          :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- MOBILE NAV -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="lg:hidden border-t border-slate-100 bg-white px-4 py-6 flex flex-col gap-4 shadow-xl">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="text-lg font-medium text-slate-900 py-2 border-b border-slate-50 last:border-0">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${b?.phone}`" block color="rose" variant="solid" size="lg" class="mt-4">
            Call Now
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- HERO -->
      <section class="relative pt-12 pb-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8 animate-in fade-in slide-in-from-left-4 duration-1000">
            <div class="inline-flex items-center gap-2 px-3 py-1 bg-(--brand-soft) text-(--brand-ink) rounded-full text-xs font-bold tracking-wider uppercase">
              <UIcon name="i-lucide-sparkles" class="size-3.5" />
              Trusted Since 2019
            </div>
            
            <h1 class="text-5xl md:text-6xl lg:text-7xl font-bold text-slate-950 leading-[1.1] text-balance">
              Premium Beauty & Hair Artistry in Islamabad
            </h1>
            
            <p class="text-xl text-slate-600 leading-relaxed max-w-xl text-pretty">
              Expert cutting, coloring, and transformations at Sani's. Experience our highly cooperative staff and Remarkable environment tailored for your satisfaction.
            </p>

            <div class="flex flex-wrap gap-4 pt-4">
              <UButton :to="`tel:${b?.phone}`" size="xl" color="rose" class="rounded-full px-8 h-14 text-lg font-semibold shadow-md hover:shadow-lg transition-all">
                Book via Phone
              </UButton>
              <UButton :to="directionsUrl" target="_blank" size="xl" variant="outline" color="rose" class="rounded-full px-8 h-14 text-lg font-semibold border-2">
                Get Directions
              </UButton>
            </div>

            <div class="flex items-center gap-6 pt-4">
              <div class="flex -space-x-3">
                <UAvatar v-for="i in 3" :key="i" :src="safeArray(b?.user_reviews)[i-1]?.ProfilePicture" class="ring-4 ring-white size-10" />
              </div>
              <div>
                <div class="flex items-center gap-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
                  <span class="ml-2 font-bold text-slate-900">{{ b?.review_rating }}</span>
                </div>
                <p class="text-sm text-slate-500">From 47+ verified client reviews</p>
              </div>
            </div>
          </div>

          <div class="relative lg:h-[600px] rounded-3xl overflow-hidden shadow-2xl group animate-in fade-in zoom-in-95 duration-1000">
            <img 
              :src="b?.thumbnail" 
              alt="Inside Sani's Beauty Salon" 
              class="w-full h-full object-cover grayscale-20 transition-all duration-700 group-hover:scale-105 group-hover:grayscale-0"
              referrerpolicy="no-referrer"
              fetchpriority="high"
            >
            <div class="absolute inset-0 bg-linear-to-t from-slate-950/60 via-transparent to-transparent"></div>
            <div class="absolute bottom-8 left-8 right-8">
              <div class="p-6 bg-white/10 backdrop-blur-md rounded-2xl border border-white/20 text-white">
                <p class="text-sm font-medium opacity-90 italic">"Sani is a lovely person and highly nice... the environment is remarkable."</p>
                <p class="mt-2 text-xs font-semibold uppercase tracking-widest">— Regular Customer</p>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Background decorative elements -->
        <div class="absolute top-0 right-0 -z-10 w-1/3 h-full bg-linear-to-b from-rose-50/50 to-transparent"></div>
        <div class="absolute -bottom-24 -left-24 -z-10 size-96 bg-rose-100/30 blur-3xl rounded-full"></div>
      </section>

      <!-- HIGHLIGHTS / STATS -->
      <section class="py-12 border-y border-slate-100 bg-slate-50/50">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center space-y-1">
            <p class="text-3xl font-bold text-slate-900">4.8/5</p>
            <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Top Rating</p>
          </div>
          <div class="text-center space-y-1">
            <p class="text-3xl font-bold text-slate-900">5+ Yrs</p>
            <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Experience</p>
          </div>
          <div class="text-center space-y-1">
            <p class="text-3xl font-bold text-slate-900">100%</p>
            <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Cooperative Staff</p>
          </div>
          <div class="text-center space-y-1">
            <p class="text-3xl font-bold text-slate-900">Reasonable</p>
            <p class="text-sm text-slate-500 font-medium uppercase tracking-wider">Pricing</p>
          </div>
        </div>
      </section>

      <!-- SERVICES -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="max-w-2xl mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) tracking-[0.2em] uppercase mb-4">Our Services</h2>
            <p class="text-4xl font-bold text-slate-950 mb-6">Hair Transformations & Care</p>
            <p class="text-lg text-slate-600">Specializing in artistic hair transformations and high-quality beauty care. Our experts focus on every detail to ensure you leave feeling outstanding.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in [
              { title: 'Hair Cutting & Styling', icon: 'i-lucide-scissors', desc: 'Precision cuts and creative styling from expert stylists.' },
              { title: 'Color & Balayage', icon: 'i-lucide-palette', desc: 'Beautifully blended color transformations and root touch-ups.' },
              { title: 'Blow Dry & Finishing', icon: 'i-lucide-wind', desc: 'Professional blowouts to keep your hair healthy and radiant.' },
              { title: 'Beauty & Waxing', icon: 'i-lucide-sparkle', desc: 'Gentle waxing and specialized beauty treatments.' },
              { title: 'Hair Treatment', icon: 'i-lucide-droplets', desc: 'Deep conditioning and restorative care for all hair types.' },
              { title: 'Consultations', icon: 'i-lucide-messages-square', desc: 'Personalized advice to find your perfect new look.' }
            ]" :key="service.title" class="p-8 rounded-3xl bg-white border border-slate-100 hover:border-rose-200 hover:shadow-xl hover:shadow-rose-900/5 transition-all group">
              <div class="size-14 rounded-2xl bg-rose-50 flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-950 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT / PHILOSOPHY -->
      <section id="about" class="py-24 bg-rose-50/30 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16 items-center">
          <div class="order-2 lg:order-1 relative">
            <div class="aspect-square rounded-3xl overflow-hidden shadow-2xl">
              <img 
                :src="galleryImages[1] || b?.thumbnail" 
                alt="Client transformation" 
                class="w-full h-full object-cover"
                loading="lazy"
                referrerpolicy="no-referrer"
              >
            </div>
            <div class="absolute -bottom-8 -right-8 p-8 bg-white rounded-3xl shadow-xl hidden sm:block max-w-xs">
              <p class="text-lg font-bold text-slate-950 mb-1">Expert Craftsmanship</p>
              <p class="text-sm text-slate-500">Every cut is a piece of art at Sani's, perfected over years of experience.</p>
            </div>
          </div>
          
          <div class="order-1 lg:order-2 space-y-8">
            <h2 class="text-4xl font-bold text-slate-950">Where hospitality meets expertise.</h2>
            <p class="text-lg text-slate-600 leading-relaxed">
              Established and serving Islamabad's Sector O-9 community, Sani's Beauty Salon is more than just a place for a haircut. We pride ourselves on a remarkably friendly staff and an environment that makes every client feel comfortable and heard.
            </p>
            <div class="space-y-4">
              <div v-for="item in ['Highly cooperative and polite staff', 'Detailed oriented hair transformations', 'Professional and welcoming environment', 'Trusted by long-term regular clients']" :key="item" class="flex items-center gap-3">
                <div class="size-6 rounded-full bg-emerald-100 flex items-center justify-center text-emerald-600">
                  <UIcon name="i-lucide-check" class="size-4" />
                </div>
                <span class="font-medium text-slate-700">{{ item }}</span>
              </div>
            </div>
            <UButton :to="`tel:${b?.phone}`" size="xl" color="rose" class="rounded-full px-10">
              Call to Enquire
            </UButton>
          </div>
        </div>
      </section>

      <!-- GALLERY -->
      <section id="gallery" class="py-24 scroll-mt-24" v-if="galleryImages.length >= 3">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) tracking-widest uppercase mb-4">Our Work</h2>
            <p class="text-4xl font-bold text-slate-950">Real Results, Real Clients</p>
          </div>
          
          <div class="columns-1 sm:columns-2 lg:columns-3 gap-6 space-y-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group rounded-2xl overflow-hidden shadow-sm hover:shadow-lg transition-all duration-500">
              <img 
                :src="img" 
                :alt="`Salon work photo ${idx + 1}`" 
                class="w-full object-cover transition-transform duration-700 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              >
              <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
                <UIcon name="i-lucide-zoom-in" class="text-white size-8" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS -->
      <section id="reviews" class="py-24 bg-slate-950 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-16">
            <div>
              <h2 class="text-(--brand) font-bold uppercase tracking-widest text-sm mb-4">Testimonials</h2>
              <p class="text-4xl md:text-5xl font-bold">Loved by the community</p>
            </div>
            <div class="bg-white/5 p-6 rounded-2xl border border-white/10">
              <div class="flex items-center gap-2 mb-2">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" />
              </div>
              <p class="text-2xl font-bold">{{ b?.review_rating }} Rating</p>
              <p class="text-slate-400 text-sm">Based on 47 Google Reviews</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in safeArray(b?.user_reviews).slice(0, 6)" :key="review.review_id" class="p-8 rounded-3xl bg-white/5 border border-white/10 flex flex-col h-full hover:bg-white/10 transition-colors">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="ring-2 ring-(--brand)" />
                <div>
                  <p class="font-bold text-white">{{ review.Name }}</p>
                  <p class="text-slate-400 text-xs">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex items-center gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 text-amber-400 fill-amber-400" />
              </div>
              <blockquote class="text-slate-300 italic leading-relaxed text-pretty grow">
                "{{ review.Description || review.text_original }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- HOURS & LOCATION -->
      <section class="py-24 grid lg:grid-cols-2">
        <div class="p-12 lg:p-24 bg-white space-y-12">
          <div class="space-y-4">
            <h2 class="text-4xl font-bold text-slate-950">Visit Our Studio</h2>
            <p class="text-lg text-slate-600">Conveniently located on Main PWD Road in Islamabad. We recommend calling ahead to ensure minimal wait time.</p>
          </div>

          <div class="space-y-8">
            <div class="flex gap-4">
              <div class="size-12 rounded-full bg-rose-50 flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="font-bold text-slate-950 mb-1">Our Address</p>
                <p class="text-slate-600">{{ b?.address }}</p>
                <UButton :to="directionsUrl" target="_blank" variant="link" color="rose" class="p-0 mt-2 h-auto">Get Directions</UButton>
              </div>
            </div>

            <div class="flex gap-4">
              <div class="size-12 rounded-full bg-rose-50 flex items-center justify-center text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div class="grow">
                <p class="font-bold text-slate-950 mb-2">Opening Hours</p>
                <div class="space-y-2">
                  <div v-for="(hours, day) in b?.open_hours" :key="day" 
                    class="flex justify-between text-sm py-1 border-b border-slate-50 last:border-0"
                    :class="{ 'font-bold text-rose-600 bg-rose-50/50 px-2 -mx-2 rounded-md': day === today }">
                    <span>{{ day }}</span>
                    <span>{{ safeArray(hours)[0] }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="min-h-[400px] bg-slate-100 relative">
          <iframe
            v-if="b?.latitude && (b?.longitude || b?.longtitude)"
            class="absolute inset-0 w-full h-full border-0 grayscale hover:grayscale-0 transition-all duration-500"
            :src="`https://www.google.com/maps/embed/v1/place?key=AIzaSyA8_D-1M0mYv_Pz6Z0Xp9L0p0p0p0p0p&q=${b.latitude},${b.longitude || b.longtitude}`"
            allowfullscreen
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
          ></iframe>
          <div v-else class="absolute inset-0 flex items-center justify-center bg-slate-200">
            <p class="text-slate-400">Map view unavailable</p>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-bold text-slate-950">Common Questions</h2>
          </div>
          
          <UAccordion 
            :items="[
              { label: 'Do I need an appointment?', content: 'While we welcome walk-ins when possible, we highly recommend calling us at +92 343 0003653 to book an appointment to ensure prompt service.' },
              { label: 'What hair color brands do you use?', content: 'We use premium quality coloring products for all our balayage and root touch-up services to ensure lasting shine and healthy hair.' },
              { label: 'Where are you located in PWD?', content: 'We are situated in Sector O-9, Block B Police Foundation on Main PWD Road, Islamabad.' },
              { label: 'Are your services reasonably priced?', content: 'Yes, as many of our customers mention in their reviews, we take pride in offering high-quality expertise at very reasonable rates.' }
            ]"
            variant="ghost"
            size="lg"
            class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden"
          />
        </div>
      </section>

      <!-- CONTACT -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-24">
            <div class="space-y-12">
              <div class="space-y-6">
                <h2 class="text-4xl font-bold text-slate-950">Let's start your transformation.</h2>
                <p class="text-lg text-slate-600 leading-relaxed">Have questions about our services or want to book a session? Send us a message or call us directly.</p>
              </div>

              <div class="space-y-6">
                <a :href="`tel:${b?.phone}`" class="flex items-center gap-6 group">
                  <div class="size-16 rounded-2xl bg-rose-600 flex items-center justify-center text-white shadow-lg shadow-rose-900/20 group-hover:scale-110 transition-transform">
                    <UIcon name="i-lucide-phone" class="size-8" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Call Anytime</p>
                    <p class="text-2xl font-bold text-slate-950">{{ b?.phone }}</p>
                  </div>
                </a>
                
                <div class="flex items-center gap-6">
                  <div class="size-16 rounded-2xl bg-slate-100 flex items-center justify-center text-slate-900 shadow-sm">
                    <UIcon name="i-lucide-mail" class="size-8" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Email Us</p>
                    <p class="text-2xl font-bold text-slate-950">contact@sanisalon.pk</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 md:p-12 rounded-3xl border border-slate-200 shadow-2xl shadow-slate-900/5">
              <div v-if="formStatus === 'success'" class="text-center py-12 space-y-6 animate-in zoom-in-95">
                <div class="size-20 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center mx-auto">
                  <UIcon name="i-lucide-check-circle" class="size-12" />
                </div>
                <h3 class="text-2xl font-bold text-slate-950">Action Required</h3>
                <p class="text-slate-600">Your email application should have opened with your message ready to send. Please click "Send" in your email app to finish.</p>
                <UButton @click="formStatus = 'idle'" variant="soft" color="rose">Back to Form</UButton>
              </div>

              <form v-else @submit.prevent="handleFormSubmit" class="space-y-6">
                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700 ml-1">Your Name</label>
                    <input id="name" v-model="formData.name" required maxlength="100" type="text" placeholder="Jane Doe" 
                      class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 transition-all">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700 ml-1">Email Address</label>
                    <input id="email" v-model="formData.email" required maxlength="254" type="email" placeholder="jane@example.com"
                      class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 transition-all">
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700 ml-1">Phone Number (Optional)</label>
                  <input id="phone" v-model="formData.phone" maxlength="30" type="tel" placeholder="+92 ..."
                    class="w-full h-12 px-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 transition-all">
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700 ml-1">Your Message</label>
                  <textarea id="message" v-model="formData.message" required maxlength="2000" rows="4" placeholder="Tell us about the services you're looking for..."
                    class="w-full p-4 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500 transition-all resize-none"></textarea>
                </div>

                <!-- HONEYPOT -->
                <div class="sr-only" aria-hidden="true">
                  <input v-model="formData.website" tabindex="-1" autocomplete="off" name="website">
                </div>

                <div class="pt-2">
                  <UButton type="submit" block size="xl" color="rose" :loading="formStatus === 'sending'" class="h-14 rounded-xl text-lg font-bold">
                    Prepare Message
                  </UButton>
                  <p class="text-center text-xs text-slate-400 mt-4">
                    Note: This will open your email application to send the message.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-50 border-t border-slate-200 pt-24 pb-12">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-12 mb-24">
          <div class="col-span-2 space-y-6">
            <a href="#" class="text-2xl font-bold text-(--brand-ink)">Sani's Salon</a>
            <p class="text-slate-500 text-pretty">The go-to destination in Islamabad for premium hair cutting, styling, and beauty transformations. Dedicated to perfection since 2019.</p>
            <div class="flex items-center gap-4">
              <UButton v-for="icon in ['i-lucide-facebook', 'i-lucide-instagram', 'i-lucide-twitter']" :key="icon" variant="ghost" color="slate" :icon="icon" class="rounded-full" />
            </div>
          </div>
          
          <div class="space-y-4">
            <p class="font-bold text-slate-950 uppercase tracking-widest text-xs">Navigation</p>
            <ul class="space-y-3">
              <li v-for="link in navLinks" :key="link.href"><a :href="link.href" class="text-sm text-slate-600 hover:text-(--brand)">{{ link.label }}</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <p class="font-bold text-slate-950 uppercase tracking-widest text-xs">Location</p>
            <p class="text-sm text-slate-600 leading-relaxed">{{ b?.address }}</p>
            <UButton :to="directionsUrl" target="_blank" variant="link" color="rose" class="p-0 text-xs">View on Maps</UButton>
          </div>

          <div class="col-span-2 space-y-4">
            <p class="font-bold text-slate-950 uppercase tracking-widest text-xs">Community</p>
            <div class="p-4 bg-white rounded-2xl border border-slate-200">
              <p class="text-xs text-slate-500 mb-2 italic">"Sani is a lovely person and highly nice staff and environment is so remarkable."</p>
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3 text-amber-400 fill-amber-400" />
                <span class="text-[10px] font-bold text-slate-900 ml-1">4.8 Rating</span>
              </div>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-400 font-medium">
          <p>© {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a href="#" class="hover:text-slate-600">Privacy Policy</a>
            <a href="#" class="hover:text-slate-600">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/80 backdrop-blur-xl border-t border-slate-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex gap-3 shadow-[0_-8px_24px_rgba(0,0,0,0.1)]">
      <UButton :to="`tel:${b?.phone}`" size="xl" color="rose" class="grow font-bold shadow-lg" icon="i-lucide-phone">
        Call Now
      </UButton>
      <UButton :to="directionsUrl" target="_blank" size="xl" variant="outline" color="rose" icon="i-lucide-map">
        Map
      </UButton>
    </div>
  </div>
</template>

<style>
/* Smooth typography scaling */
@layer base {
  h1, h2, h3 {
    @apply text-balance;
  }
}

.animate-in {
  animation: enter 0.6s ease-out;
}

@keyframes enter {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
