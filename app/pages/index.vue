<script setup lang="ts">
const business = {
  name: "Sani's Beauty Salon",
  category: "Beauty salon",
  address: "Main PWD Rd, Sector O-9 Block B Police Foundation, Islamabad, Pakistan",
  phone: "+92 343 0003653",
  rating: 4.8,
  reviewCount: 47,
  hours: {
    "Monday": "10 AM – 8 PM",
    "Tuesday": "10 AM – 8 PM",
    "Wednesday": "10 AM – 8 PM",
    "Thursday": "10 AM – 8 PM",
    "Friday": "10 AM – 8 PM",
    "Saturday": "10 AM – 8 PM",
    "Sunday": "10 AM – 8 PM"
  },
  reviews: [
    { name: "-ハーン", rating: 5, text: "for cutting me and my 2 sisters and niece always go to Sani saloon due to his perfect cutting expertise....since 2019, we never changed this saloon...Saani is a lovely person and highly nice and staff and environment is so remarkable.", date: "a week ago" },
    { name: "Nawal Mirza", rating: 5, text: "I had an amazing experience at this salon! I got a balayage done and I absolutely love the results. The color was blended so beautifully.", date: "8 months ago" },
    { name: "Peace Maker", rating: 5, text: "Amazing service, detail oriented work and complete customer satisfaction, this was my first good experience at a salon, and it was absolutely outstanding!", date: "a year ago" }
  ]
}

useSeoMeta({
  title: `${business.name} | ${business.category} in Islamabad`,
  description: `Visit ${business.name} in Islamabad for professional hair and beauty services. Highly rated salon with 4.8 stars from 47 reviews.`,
  ogTitle: business.name,
  ogDescription: `Professional beauty services in Islamabad. Experience expert haircuts, styling, and color treatments.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

const isMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <div class="text-2xl font-bold text-gray-900">{{ business.name }}</div>
        
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-gray-600 hover:text-gray-900">About</a>
          <a href="#services" class="text-gray-600 hover:text-gray-900">Services</a>
          <a href="#reviews" class="text-gray-600 hover:text-gray-900">Reviews</a>
          <a :href="`tel:${business.phone}`" class="bg-gray-900 text-white px-5 py-2 rounded-full font-medium hover:bg-gray-800 transition">
            Call Now
          </a>
        </div>
        
        <button class="md:hidden" @click="isMenuOpen = !isMenuOpen">
          <UIcon name="i-lucide-menu" class="w-6 h-6" />
        </button>
      </nav>
    </header>

    <main class="max-w-7xl mx-auto px-6 py-12">
      <!-- Hero -->
      <section class="grid md:grid-cols-2 gap-12 items-center mb-24">
        <div>
          <span class="inline-block px-3 py-1 bg-gray-100 text-gray-700 rounded-full text-sm font-medium mb-4">
            {{ business.category }}
          </span>
          <h1 class="text-5xl md:text-6xl font-bold leading-tight mb-6">Experience Beauty at {{ business.name }}</h1>
          <p class="text-xl text-gray-600 mb-8">Professional salon services in the heart of Islamabad. Dedicated to providing you with the perfect look and exceptional care.</p>
          <div class="flex flex-wrap gap-4">
            <a :href="`tel:${business.phone}`" class="bg-gray-900 text-white px-8 py-4 rounded-full font-semibold hover:bg-gray-800 transition">Book Appointment</a>
            <a href="#location" class="border border-gray-300 px-8 py-4 rounded-full font-semibold hover:bg-gray-50 transition">Get Directions</a>
          </div>
        </div>
        <div class="bg-gray-100 rounded-3xl aspect-square overflow-hidden">
          <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLe9DH3myrFCob2qLkcO4tJlBssogbQbpN96jKVhh4-gO4l5Zr_7ncTLKjvsXvsxhcGXWH4HgocXIOzEWQ1ZaNa61mvy2gJ_LE0-Tju4H_wzQyGBREMyTO_K5ygACo5e63KLoHMFtg=w408-h306-k-no" 
               alt="Sani's Beauty Salon interior" class="w-full h-full object-cover" />
        </div>
      </section>

      <!-- Trust -->
      <section class="mb-24 grid grid-cols-2 md:grid-cols-4 gap-8">
        <div class="p-6 bg-gray-50 rounded-2xl">
          <div class="text-3xl font-bold mb-1">{{ business.rating }}</div>
          <div class="text-sm text-gray-600">Google Rating</div>
        </div>
        <div class="p-6 bg-gray-50 rounded-2xl">
          <div class="text-3xl font-bold mb-1">{{ business.reviewCount }}</div>
          <div class="text-sm text-gray-600">Happy Clients</div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="mb-24">
        <h2 class="text-3xl font-bold mb-12">Client Testimonials</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.name" class="p-8 bg-white border border-gray-200 rounded-2xl hover:border-gray-300 transition">
            <div class="flex gap-1 mb-4">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 text-yellow-400" />
            </div>
            <p class="text-gray-600 mb-6 italic line-clamp-4">"{{ review.text }}"</p>
            <div class="font-semibold">{{ review.name }}</div>
            <div class="text-sm text-gray-500">{{ review.date }}</div>
          </div>
        </div>
      </section>

      <!-- Location / Hours -->
      <section id="location" class="grid md:grid-cols-2 gap-12 bg-gray-50 p-12 rounded-3xl">
        <div>
          <h2 class="text-3xl font-bold mb-6">Visit Us</h2>
          <p class="text-lg text-gray-700 mb-6">{{ business.address }}</p>
          <a :href="`tel:${business.phone}`" class="block text-xl font-semibold text-gray-900 mb-8 underline">{{ business.phone }}</a>
          <a href="#" class="inline-block bg-white border border-gray-300 px-6 py-3 rounded-full hover:bg-gray-100 transition">Get Directions</a>
        </div>
        <div>
          <h3 class="text-xl font-bold mb-6">Opening Hours</h3>
          <div class="space-y-3">
            <div v-for="(hours, day) in business.hours" :key="day" class="flex justify-between border-b border-gray-200 py-2">
              <span class="font-medium">{{ day }}</span>
              <span class="text-gray-600">{{ hours }}</span>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="bg-gray-50 border-t border-gray-200 mt-24">
      <div class="max-w-7xl mx-auto px-6 py-12 text-center text-gray-600">
        <p class="font-bold text-gray-900 text-lg mb-2">{{ business.name }}</p>
        <p>&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>
