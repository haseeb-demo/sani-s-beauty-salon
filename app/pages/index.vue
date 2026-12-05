<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

interface ReviewItem {
  review_id?: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  rating_float?: number
  Description?: string
  text_original?: string
  text_translated?: string
  Images?: string[] | null
  When?: string
  published_at?: string
  language?: string
  author_url?: string
}

interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  address?: string
  complete_address?: {
    street?: string
    city?: string
    state?: string
    postal_code?: string
    country?: string
    borough?: string
  }
  latitude?: number
  longitude?: number
  longtitude?: number
  phone?: string
  open_hours?: Record<string, string[]>
  timezone?: string
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  thumbnail?: string
  images?: string[]
  user_reviews?: ReviewItem[]
  user_reviews_extended?: ReviewItem[] | null
  link?: string
  web_site?: string
  emails?: string[] | null
}

const fallbackData: BusinessData = {
  title: "Sani's Beauty Salon",
  category: 'Beauty salon',
  categories: ['Beauty salon'],
  address: 'Main PWD Rd, Sector O-9 Block B Police Foundation, Islamabad, Pakistan',
  complete_address: {
    street: 'Main PWD Rd',
    borough: 'Sector O-9 Block B Police Foundation',
    city: 'Islamabad',
    country: 'PK'
  },
  latitude: 33.5668597,
  longitude: 73.1326754,
  phone: '+92 343 0003653',
  review_count: 47,
  review_rating: 4.8,
  reviews_per_rating: {
    '1': 2,
    '2': 0,
    '3': 1,
    '4': 0,
    '5': 44
  },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLe9DH3myrFCob2qLkcO4tJlBssogbQbpN96jKVhh4-gO4l5Zr_7ncTLKjvsXvsxhcGXWH4HgocXIOzEWQ1ZaNa61mvy2gJ_LE0-Tju4H_wzQyGBREMyTO_K5ygACo5e63KLoHMFtg=w408-h306-k-no',
  timezone: 'Asia/Karachi',
  link: "https://www.google.com/maps/place/Sani%27s+Beauty+Salon/data=!4m7!3m6!1s0x38dfed4f95eb7b63:0x4f6616c784da8bc8!8m2!3d33.5668597!4d73.1326754!16s%2Fg%2F11p5t38w0y!19sChIJY3vrlU_t3zgRyIvahMcWZk8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  open_hours: {
    Friday: ['10 AM–8 PM'],
    Monday: ['10 AM–8 PM'],
    Saturday: ['10 AM–8 PM'],
    Sunday: ['10 AM–8 PM'],
    Thursday: ['10 AM–8 PM'],
    Tuesday: ['10 AM–8 PM'],
    Wednesday: ['10 AM–8 PM']
  },
  user_reviews: [
    {
      Name: '-ハーン',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocI7KcfN2Y8DGho-DZbbxKXPy0VAaECVjl-AJ6vEDcEArmOq-0sW=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'for cutting me and my 2 sisters and niece always go to Sani saloon due to his perfect cutting expertise....since 2019, we never changed this saloon...Saani is a lovely person and highly nice and staff and environment is so remarkable...I have attached my cutting taken during different years. furthermore, cutting charges are so reasonable',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfbZA66LXkzLl0k4WXagXlnDT5xjfcycfp9hWuuAweG7UnxYXWjOXrhRciGJqIjFnaSZSdCQg-Vn-ZJz_qqVaZmzEoPdmrAcCCDxwWlQFqqgeXMztw1YCWadBNCHFtrSwxCEIPxydWP-vcK=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLeDwpu06cqEtn3mKH_9GM2xf5A_yjDiIUxnABbgZ4cQTfDq9d30Js0q5z_KxV0DcNqCKiTc2puDKmYWjFt9KVdEA43tgNaerCmSV48rR3FpASyuEsXeJQI9taa02TGGF9F5C0N_Rnw1q9fT=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfDXdHdm1Nsh8RIu658KeuzOTaKqLwCbBuhdhzh0RqwRhvUIAjkxCgstpEmjx3kmOovsJQ4Mg01N3t0g_rPC9UfjYXZZ0WrwAvY5dEdiwz5ylA84G8xNGCg2zjQW772ikh-Hle_Y0wqpGMF=k-no'
      ],
      When: 'a week ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2pkaVQwVnZPVk55YURoMmRsZHhZamx5UW1veE9GRRAB',
      language: 'en',
      text_original: 'for cutting me and my 2 sisters and niece always go to Sani saloon due to his perfect cutting expertise....since 2019, we never changed this saloon...Saani is a lovely person and highly nice and staff and environment is so remarkable...I have attached my cutting taken during different years. furthermore, cutting charges are so reasonable',
      published_at: '2026-11-21T16:27:23.993792Z'
    },
    {
      Name: 'Nawal Mirza',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLW3j5QgG0v6CqtSHjHfFJbtc_71mXTZKjESoSK9uP8JowM=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I had an amazing experience at this salon! I got a balayage done and I absolutely love the results. The color was blended so beautifully and turned out even better than I expected.\n\nThe staff was incredibly polite, friendly, and very cooperative throughout the whole process. They made sure I was comfortable and really listened to what I wanted.\n\nHighly recommend this salon for anyone looking for great service and beautiful results. I will definitely be coming back! ✨',
      Images: null,
      When: '8 months ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2pjdFdqVkhha3hIYkMxc2VsbzJTSEZDVDBOVFRIYxAB',
      language: 'en',
      text_original: 'I had an amazing experience at this salon! I got a balayage done and I absolutely love the results. The color was blended so beautifully and turned out even better than I expected.\n\nThe staff was incredibly polite, friendly, and very cooperative throughout the whole process. They made sure I was comfortable and really listened to what I wanted.\n\nHighly recommend this salon for anyone looking for great service and beautiful results. I will definitely be coming back! ✨',
      published_at: '2026-03-18T22:53:36.454948Z'
    },
    {
      Name: 'Peace Maker',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIymVUbbAwVW7qlYaDrdyFYGjkZrhgDyvSy6iA8a71eBuypaQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Amazing service,detail oriented work and complete customer satisfaction,this was my first good experience at a salon, and it was absolutely outstanding! I am truly at a loss for words to describe the hard work, dedication, and commitment to customer satisfaction demonstrated by the hard working staff.\n\nI received the best hair transformation here, and I deeply appreciate their exceptional service. Moreover, their hospitality was remarkable. Overall, I would give them 100 stars for their attention to detail and top-notch services!\nKeep up the good work and excellence❤️❤️❤️',
      Images: null,
      When: 'a year ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnTUR3dGNxdWV3EAE',
      language: 'en',
      text_original: 'Amazing service,detail oriented work and complete customer satisfaction,this was my first good experience at a salon, and it was absolutely outstanding! I am truly at a loss for words to describe the hard work, dedication, and commitment to customer satisfaction demonstrated by the hard working staff.\n\nI received the best hair transformation here, and I deeply appreciate their exceptional service. Moreover, their hospitality was remarkable. Overall, I would give them 100 stars for their attention to detail and top-notch services!\nKeep up the good work and excellence❤️❤️❤️',
      published_at: '2025-03-27T10:46:49.742918Z'
    },
    {
      Name: 'Mashu',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLCTid1kWcStiIAEbv4bZsXNKelt4gNIvt4l6vRgkveMDPFGPE=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Had a great experience at this salon! Loved my haircut and blow dry, exactly what I wanted. The staff were super friendly and cooperative. Also got my mai wax done and that was great too. Highly recommend!',
      Images: null,
      When: 'a year ago',
      review_id: 'ChdDSUhNMG9nS0VQVDYwY25Rc2FURC13RRAB',
      language: 'en',
      text_original: 'Had a great experience at this salon! Loved my haircut and blow dry, exactly what I wanted. The staff were super friendly and cooperative. Also got my mai wax done and that was great too. Highly recommend!',
      published_at: '2025-06-03T12:55:23.892373Z'
    },
    {
      Name: 'Tanya Imran',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKxx8e4Htq9OmmGsmzjuz-G9H2R7yRfHZYfWwUtTgNby_358Q=s120-c-rp-mo-br100',
      Rating: 5,
      Description: "I recently visited this Salon for a root touch-up and haircut, and I must say, I am beyond impressed with the service I received.\n\nI highly recommend it to anyone in search of top-notch hair care services. Whether it's a simple touch-up or a complete transformation, you can trust their talented team to deliver exceptional results every time. I'll definitely be returning for all my future hair needs!",
      Images: null,
      When: '2 years ago',
      review_id: 'ChZDSUhNMG9nS0VJQ0FnSUM5Mk11c1F3EAE',
      language: 'en',
      text_original: "I recently visited this Salon for a root touch-up and haircut, and I must say, I am beyond impressed with the service I received.\n\nI highly recommend it to anyone in search of top-notch hair care services. Whether it's a simple touch-up or a complete transformation, you can trust their talented team to deliver exceptional results every time. I'll definitely be returning for all my future hair needs!",
      published_at: '2024-03-01T14:04:52.227288Z'
    }
  ]
}

const { data: liveData } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessData>(() => liveData.value || fallbackData)

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function isValidHttpUrl(url: unknown): boolean {
  if (typeof url !== 'string') return false
  const trimmed = url.trim()
  return trimmed.startsWith('http://') || trimmed.startsWith('https://')
}

const title = computed(() => cleanString(b.value?.title) || "Sani's Beauty Salon")
const category = computed(() => cleanString(b.value?.category) || 'Beauty salon')
const phone = computed(() => cleanString(b.value?.phone))
const rawPhoneClean = computed(() => phone.value.replace(/[^+\d]/g, ''))
const address = computed(() => cleanString(b.value?.address))
const borough = computed(() => cleanString(b.value?.complete_address?.borough))
const city = computed(() => cleanString(b.value?.complete_address?.city))
const street = computed(() => cleanString(b.value?.complete_address?.street))
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))
const mapsLink = computed(() => {
  const link = cleanString(b.value?.link)
  return isValidHttpUrl(link) ? link : ''
})

const validLat = computed(() => safeNumber(b.value?.latitude))
const validLng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const embedMapUrl = computed(() => {
  if (validLat.value !== null && validLng.value !== null) {
    return `https://maps.google.com/maps?q=${validLat.value},${validLng.value}&z=16&output=embed`
  }
  if (address.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(address.value)}&z=16&output=embed`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (mapsLink.value) return mapsLink.value
  if (validLat.value !== null && validLng.value !== null) {
    return `https://www.google.com/maps/dir/?api=1&destination=${validLat.value},${validLng.value}`
  }
  if (address.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address.value)}`
  }
  return ''
})

const heroImg = computed(() => {
  const thumb = cleanString(b.value?.thumbnail)
  return isValidHttpUrl(thumb) ? thumb : ''
})

const galleryImages = computed(() => {
  const imgs: Array<{ url: string; alt: string; source: 'customer' }> = []
  const seen = new Set<string>()

  const allReviews = [
    ...safeArray<ReviewItem>(b.value?.user_reviews),
    ...safeArray<ReviewItem>(b.value?.user_reviews_extended)
  ]

  for (const rev of allReviews) {
    const revImgs = safeArray<string>(rev?.Images)
    for (const imgUrl of revImgs) {
      const cleanUrl = cleanString(imgUrl)
      if (isValidHttpUrl(cleanUrl) && !seen.has(cleanUrl)) {
        seen.add(cleanUrl)
        imgs.push({
          url: cleanUrl,
          alt: `Hair cutting & styling client photo shared by ${cleanString(rev?.Name) || 'client'}`,
          source: 'customer'
        })
      }
    }
  }

  return imgs.slice(0, 6)
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const openHoursFormatted = computed(() => {
  const hoursMap = b.value?.open_hours
  if (!hoursMap || typeof hoursMap !== 'object') return []

  return daysOrder.map((day) => {
    const rawTimes = hoursMap[day]
    const times = safeArray<string>(rawTimes)
      .map((t) => cleanString(t))
      .filter((t) => t.length > 0)

    return {
      day,
      hours: times.length > 0 ? times.join(', ') : 'Closed',
      isClosed: times.length === 0 || times.some((t) => t.toLowerCase() === 'closed')
    }
  })
})

const currentDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: tz
    })
    currentDayName.value = formatter.format(new Date())
  } catch {
    currentDayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const todayHours = computed(() => {
  if (!currentDayName.value) return null
  return openHoursFormatted.value.find((item) => item.day === currentDayName.value) || null
})

interface ProcessedReview {
  id: string
  name: string
  rating: number
  dateText: string
  text: string
  avatar: string
  initials: string
}

const cleanedReviews = computed<ProcessedReview[]>(() => {
  const rawList = [
    ...safeArray<ReviewItem>(b.value?.user_reviews),
    ...safeArray<ReviewItem>(b.value?.user_reviews_extended)
  ]

  const seenIds = new Set<string>()
  const list: ProcessedReview[] = []

  for (const r of rawList) {
    const id = cleanString(r?.review_id) || cleanString(r?.Description) || Math.random().toString()
    if (seenIds.has(id)) continue
    seenIds.add(id)

    const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
    if (!text) continue

    const name = cleanString(r?.Name) || 'Verified Client'
    const rRating = safeNumber(r?.Rating ?? r?.rating_float) ?? 5

    let dateText = ''
    if (r?.published_at) {
      try {
        const d = new Date(r.published_at)
        if (!isNaN(d.getTime())) {
          dateText = d.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
        }
      } catch {
        dateText = ''
      }
    }
    if (!dateText) {
      dateText = cleanString(r?.When)
    }

    const avatarUrl = cleanString(r?.ProfilePicture)
    const validAvatar = isValidHttpUrl(avatarUrl) ? avatarUrl : ''

    const initials = name
      .split(' ')
      .filter(Boolean)
      .slice(0, 2)
      .map((n) => n[0]?.toUpperCase() || '')
      .join('') || 'C'

    list.push({
      id,
      name,
      rating: rRating,
      dateText,
      text,
      avatar: validAvatar,
      initials
    })
  }

  return list.slice(0, 6)
})

const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

const imageErrorState = ref<Record<string, boolean>>({})
function onImageError(key: string) {
  imageErrorState.value[key] = true
}

const ratingDistribution = computed(() => {
  const dist = b.value?.reviews_per_rating
  if (!dist || typeof dist !== 'object') return null
  const total = reviewCount.value || 47
  return [
    { stars: 5, count: safeNumber(dist['5']) ?? 0, percent: Math.round(((safeNumber(dist['5']) ?? 0) / total) * 100) },
    { stars: 4, count: safeNumber(dist['4']) ?? 0, percent: Math.round(((safeNumber(dist['4']) ?? 0) / total) * 100) },
    { stars: 3, count: safeNumber(dist['3']) ?? 0, percent: Math.round(((safeNumber(dist['3']) ?? 0) / total) * 100) },
    { stars: 2, count: safeNumber(dist['2']) ?? 0, percent: Math.round(((safeNumber(dist['2']) ?? 0) / total) * 100) },
    { stars: 1, count: safeNumber(dist['1']) ?? 0, percent: Math.round(((safeNumber(dist['1']) ?? 0) / total) * 100) }
  ]
})

const offerings = [
  {
    title: 'Hair Cutting & Restyling',
    summary: 'Precision haircuts and styling backed by long-standing client loyalty since 2019.',
    points: ['Layered and precision haircuts', 'Complete blow dry and finish', 'Hair restyling for all lengths']
  },
  {
    title: 'Hair Color & Balayage',
    summary: 'Seamless color blends, root touch-ups, and modern hair color transformations.',
    points: ['Balayage and custom color blending', 'Root touch-ups & grey coverage', 'Glossing and tonal color refreshes']
  },
  {
    title: 'Hair Treatments & Blow Dry',
    summary: 'Restorative salon care designed for smooth texture, manageable shine, and lasting health.',
    points: ['Volume and sleek blowouts', 'Nourishing hair care treatments', 'Post-cut texturizing and care']
  },
  {
    title: 'Waxing & Grooming Care',
    summary: 'Hygienic and cooperative grooming treatments performed by trained salon staff.',
    points: ['Waxing services', 'Clean hygienic environment', 'Attentive personal care']
  }
]

const faqs = computed(() => [
  {
    question: `Where is ${title.value} located?`,
    answer: address.value
      ? `${title.value} is located on ${address.value}. You can get directions directly using the Google Maps link on this page.`
      : `The salon is located in Sector O-9, Police Foundation, Islamabad, Pakistan.`
  },
  {
    question: 'What are the salon opening hours?',
    answer: openHoursFormatted.value.length > 0
      ? `The salon is open 7 days a week, Monday through Sunday, from 10:00 AM to 8:00 PM.`
      : 'The salon typically operates seven days a week. Please call ahead to confirm.'
  },
  {
    question: 'What hair and beauty services do customers most frequently highlight?',
    answer: 'Client reviews highlight expertise in precision hair cutting, blow drying, custom balayage and color blending, root touch-ups, and grooming waxing.'
  },
  {
    question: 'How do I book an appointment or check availability?',
    answer: phone.value
      ? `You can call or WhatsApp the salon directly at ${phone.value} to schedule an appointment or ask about service availability.`
      : 'Please call or reach out via the contact form on this page to check availability.'
  },
  {
    question: 'Is the salon open on Sundays?',
    answer: 'Yes, based on the regular salon schedule, doors are open on Sunday from 10:00 AM to 8:00 PM.'
  }
])

const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formHoneypot = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedback = ref('')

const businessEmail = computed(() => {
  const emails = safeArray<string>(b.value?.emails)
  return emails.length > 0 ? cleanString(emails[0]) : ''
})

function validateForm(): boolean {
  const errors: Record<string, string> = {}
  const name = formName.value.trim().replace(/\s+/g, ' ')
  const email = formEmail.value.trim()
  const userPhone = formPhone.value.trim()
  const msg = formMessage.value.trim()

  if (!name) {
    errors.name = 'Please provide your full name.'
  } else if (name.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email) {
    errors.email = 'Please provide your email address.'
  } else if (!emailRegex.test(email)) {
    errors.email = 'Please enter a valid email address.'
  } else if (email.length > 254) {
    errors.email = 'Email address is too long.'
  }

  if (userPhone && userPhone.length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!msg) {
    errors.message = 'Please provide details for your appointment or enquiry.'
  } else if (msg.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  if (formHoneypot.value) {
    formStatus.value = 'success'
    formFeedback.value = 'Your message draft has been prepared.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the highlighted errors before submitting.'
    return
  }

  const recipient = businessEmail.value || 'info@example.com'
  const subject = `Enquiry from ${formName.value.trim()} via website`
  const bodyContent = [
    `Name: ${formName.value.trim()}`,
    `Email: ${formEmail.value.trim()}`,
    formPhone.value.trim() ? `Phone: ${formPhone.value.trim()}` : null,
    '',
    'Message:',
    formMessage.value.trim()
  ]
    .filter((line) => line !== null)
    .join('\n')

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyContent)}`

  formStatus.value = 'success'
  if (businessEmail.value) {
    formFeedback.value = `Your email app should have opened. If it did not, contact us directly at ${businessEmail.value}.`
  } else {
    formFeedback.value = `Your email app should have opened. You can also reach our desk directly at ${phone.value}.`
  }

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }
}

const seoTitle = computed(() => `${title.value} | ${category.value} in ${city.value || 'Islamabad'}`)
const seoDesc = computed(() => {
  const count = reviewCount.value || 47
  const rat = rating.value || 4.8
  return `${title.value} is a ${category.value.toLowerCase()} located on Main PWD Road in Islamabad, rated ${rat}/5 by ${count} clients. Haircut, balayage, styling and waxing.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDesc.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDesc.value
})

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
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
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: title.value,
    description: seoDesc.value,
    telephone: phone.value || undefined,
    url: mapsLink.value || undefined,
    image: heroImg.value || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: street.value || 'Main PWD Rd',
      addressLocality: city.value || 'Islamabad',
      addressRegion: borough.value || 'Sector O-9 Block B Police Foundation',
      addressCountry: 'PK'
    },
    geo: (validLat.value !== null && validLng.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: validLat.value,
      longitude: validLng.value
    } : undefined,
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '10:00',
        closes: '20:00'
      }
    ],
    aggregateRating: (rating.value && reviewCount.value) ? {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value,
      bestRating: 5,
      worstRating: 1
    } : undefined
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-stone-50 text-stone-900 antialiased selection:bg-rose-100 selection:text-rose-950"
    style="
      --brand: #9f1239;
      --brand-dark: #881337;
      --brand-soft: #fff1f2;
      --brand-ink: #881337;
    "
  >
    <!-- Skip to content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-stone-900 focus:px-4 focus:py-2 focus:text-sm focus:font-medium focus:text-white focus:shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar -->
    <aside
      aria-label="Salon schedule notice"
      class="border-b border-rose-100 bg-(--brand-soft) px-4 py-2 text-xs font-medium text-(--brand-ink)"
    >
      <div class="mx-auto flex max-w-7xl items-center justify-between gap-4">
        <div class="flex items-center gap-2">
          <UIcon name="i-lucide-clock" class="size-3.5 shrink-0" aria-hidden="true" />
          <span>
            Open daily 10:00 AM – 8:00 PM
            <span v-if="todayHours" class="ml-1 text-stone-600">({{ todayHours.day }} hours active)</span>
          </span>
        </div>
        <div class="hidden items-center gap-4 sm:flex">
          <span class="flex items-center gap-1.5 text-stone-700">
            <UIcon name="i-lucide-map-pin" class="size-3.5 shrink-0 text-rose-700" aria-hidden="true" />
            <span>Main PWD Rd, Islamabad</span>
          </span>
          <a
            v-if="rawPhoneClean"
            :href="`tel:${rawPhoneClean}`"
            class="font-semibold text-rose-900 hover:underline"
          >
            {{ phone }}
          </a>
        </div>
      </div>
    </aside>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 border-b border-stone-200/80 bg-white/95 backdrop-blur-md">
      <div class="mx-auto flex h-18 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <!-- Logo / Salon Identity -->
        <a href="#hero" class="group flex items-center gap-3 focus-visible:rounded-md focus-visible:outline-2 focus-visible:outline-rose-800">
          <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink) ring-1 ring-rose-200 group-hover:bg-rose-100 transition-colors">
            <UIcon name="i-lucide-scissors" class="size-5" aria-hidden="true" />
          </div>
          <div>
            <span class="block font-serif text-lg font-semibold tracking-tight text-stone-900 sm:text-xl">
              {{ title }}
            </span>
            <span class="block text-xs font-normal text-stone-500">
              {{ category }} &bull; Islamabad
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav aria-label="Main navigation" class="hidden items-center gap-7 lg:flex">
          <a
            href="#about"
            class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-md focus-visible:outline-2 focus-visible:outline-rose-800"
          >
            About
          </a>
          <a
            href="#offerings"
            class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-md focus-visible:outline-2 focus-visible:outline-rose-800"
          >
            Services
          </a>
          <a
            v-if="galleryImages.length >= 3"
            href="#gallery"
            class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-md focus-visible:outline-2 focus-visible:outline-rose-800"
          >
            Client Work
          </a>
          <a
            href="#reviews"
            class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-md focus-visible:outline-2 focus-visible:outline-rose-800"
          >
            Reviews
          </a>
          <a
            href="#hours"
            class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-md focus-visible:outline-2 focus-visible:outline-rose-800"
          >
            Hours
          </a>
          <a
            href="#location"
            class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-md focus-visible:outline-2 focus-visible:outline-rose-800"
          >
            Location
          </a>
          <a
            href="#faq"
            class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-md focus-visible:outline-2 focus-visible:outline-rose-800"
          >
            FAQ
          </a>
          <a
            href="#contact"
            class="text-sm font-medium text-stone-600 transition-colors hover:text-(--brand-ink) focus-visible:rounded-md focus-visible:outline-2 focus-visible:outline-rose-800"
          >
            Contact
          </a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden items-center gap-3 sm:flex">
          <a
            v-if="rawPhoneClean"
            :href="`tel:${rawPhoneClean}`"
            class="inline-flex h-10 items-center justify-center gap-2 rounded-lg bg-(--brand) px-4 text-sm font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-rose-800"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="inline-flex size-11 items-center justify-center rounded-lg border border-stone-300 text-stone-700 transition-colors hover:bg-stone-100 lg:hidden focus-visible:outline-2 focus-visible:outline-rose-800"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation-drawer"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        v-if="isMobileMenuOpen"
        id="mobile-navigation-drawer"
        class="border-b border-stone-200 bg-white px-4 pt-3 pb-6 shadow-lg lg:hidden"
      >
        <nav aria-label="Mobile navigation" class="flex flex-col space-y-3">
          <a
            href="#about"
            class="rounded-md px-3 py-2 text-base font-medium text-stone-700 hover:bg-rose-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            About
          </a>
          <a
            href="#offerings"
            class="rounded-md px-3 py-2 text-base font-medium text-stone-700 hover:bg-rose-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Services &amp; Offerings
          </a>
          <a
            v-if="galleryImages.length >= 3"
            href="#gallery"
            class="rounded-md px-3 py-2 text-base font-medium text-stone-700 hover:bg-rose-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Client Work Gallery
          </a>
          <a
            href="#reviews"
            class="rounded-md px-3 py-2 text-base font-medium text-stone-700 hover:bg-rose-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Client Reviews
          </a>
          <a
            href="#hours"
            class="rounded-md px-3 py-2 text-base font-medium text-stone-700 hover:bg-rose-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Opening Hours
          </a>
          <a
            href="#location"
            class="rounded-md px-3 py-2 text-base font-medium text-stone-700 hover:bg-rose-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Location &amp; Directions
          </a>
          <a
            href="#faq"
            class="rounded-md px-3 py-2 text-base font-medium text-stone-700 hover:bg-rose-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            FAQ
          </a>
          <a
            href="#contact"
            class="rounded-md px-3 py-2 text-base font-medium text-stone-700 hover:bg-rose-50 hover:text-(--brand-ink)"
            @click="closeMobileMenu"
          >
            Contact Desk
          </a>
          <div class="pt-3">
            <a
              v-if="rawPhoneClean"
              :href="`tel:${rawPhoneClean}`"
              class="flex h-11 w-full items-center justify-center gap-2 rounded-lg bg-(--brand) px-4 text-center text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark)"
              @click="closeMobileMenu"
            >
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
              <span>Call {{ phone }}</span>
            </a>
          </div>
        </nav>
      </div>
    </header>

    <!-- Main Page Content -->
    <main id="main-content">
      <!-- 1. Hero Section -->
      <section
        id="hero"
        class="relative overflow-hidden border-b border-stone-200 bg-linear-to-b from-stone-100 via-rose-50/20 to-white py-14 sm:py-20 lg:py-24"
      >
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-12">
            <!-- Hero Text Content -->
            <div class="lg:col-span-7">
              <!-- Rating pill -->
              <div
                v-if="rating"
                class="inline-flex items-center gap-2 rounded-full border border-rose-200 bg-white px-3.5 py-1.5 shadow-xs"
              >
                <div class="flex items-center text-amber-500" aria-hidden="true">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-xs font-semibold text-stone-900">
                  {{ rating }} out of 5
                </span>
                <span v-if="reviewCount" class="text-xs text-stone-500">
                  ({{ reviewCount }} verified reviews)
                </span>
              </div>

              <!-- Main H1 Heading -->
              <h1 class="mt-5 font-serif text-3xl font-bold tracking-tight text-stone-950 sm:text-5xl lg:text-6xl text-balance">
                {{ title }}
              </h1>

              <p class="mt-4 text-base leading-relaxed text-stone-700 sm:text-lg sm:leading-8 text-pretty">
                Dedicated hair cutting, bespoke balayage, and restorative beauty services on Main PWD Road in Islamabad. Delivering detailed artistry, attentive hospitality, and long-standing client loyalty since 2019.
              </p>

              <!-- Quick Meta Highlights -->
              <div class="mt-6 flex flex-wrap items-center gap-y-2 gap-x-4 text-sm text-stone-600">
                <span class="inline-flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-rose-700" aria-hidden="true" />
                  <span>Sector O-9, Police Foundation, Islamabad</span>
                </span>
                <span class="inline-flex items-center gap-1.5">
                  <UIcon name="i-lucide-calendar-days" class="size-4 shrink-0 text-rose-700" aria-hidden="true" />
                  <span>Open 7 Days (10 AM &ndash; 8 PM)</span>
                </span>
              </div>

              <!-- Hero CTAs -->
              <div class="mt-8 flex flex-col gap-3 sm:flex-row sm:items-center">
                <a
                  v-if="rawPhoneClean"
                  :href="`tel:${rawPhoneClean}`"
                  class="inline-flex h-12 items-center justify-center gap-2 rounded-lg bg-(--brand) px-6 text-base font-semibold text-white shadow-sm transition-colors hover:bg-(--brand-dark) focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-rose-800"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" aria-hidden="true" />
                  <span>Call to Book Appointment</span>
                </a>

                <a
                  v-if="directionsUrl"
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex h-12 items-center justify-center gap-2 rounded-lg border border-stone-300 bg-white px-6 text-base font-semibold text-stone-800 shadow-xs transition-colors hover:bg-stone-100 focus-visible:outline-2 focus-visible:outline-rose-800"
                >
                  <UIcon name="i-lucide-navigation" class="size-5 shrink-0 text-stone-600" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Reassurances from Verified Client Feedback -->
              <div class="mt-8 border-t border-stone-200/80 pt-6">
                <p class="text-xs font-semibold uppercase tracking-wider text-stone-500">
                  Highlighting Client Satisfaction
                </p>
                <div class="mt-3 flex flex-wrap gap-2">
                  <UBadge color="neutral" variant="subtle" size="md">
                    Precision Hair Cutting
                  </UBadge>
                  <UBadge color="neutral" variant="subtle" size="md">
                    Seamless Balayage Blending
                  </UBadge>
                  <UBadge color="neutral" variant="subtle" size="md">
                    Polite &amp; Attentive Staff
                  </UBadge>
                  <UBadge color="neutral" variant="subtle" size="md">
                    Clean &amp; Comfortable Setting
                  </UBadge>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual Element -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="overflow-hidden rounded-2xl border border-stone-200/90 bg-stone-100 shadow-md">
                  <img
                    v-if="heroImg && !imageErrorState['hero']"
                    :src="heroImg"
                    :alt="`${title} storefront on Main PWD Road, Islamabad`"
                    width="408"
                    height="306"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="h-72 w-full object-cover sm:h-96"
                    @error="onImageError('hero')"
                  />
                  <!-- Elegant fallback if thumbnail fails -->
                  <div
                    v-else
                    class="flex h-72 flex-col items-center justify-center bg-stone-100 p-8 text-center sm:h-96"
                  >
                    <div class="flex size-16 items-center justify-center rounded-full bg-rose-100 text-rose-900">
                      <UIcon name="i-lucide-sparkles" class="size-8" aria-hidden="true" />
                    </div>
                    <span class="mt-4 font-serif text-xl font-semibold text-stone-900">{{ title }}</span>
                    <span class="mt-1 text-sm text-stone-500">Main PWD Road, Islamabad</span>
                  </div>
                </div>

                <!-- Floating Testimonial Snippet -->
                <div class="mt-4 rounded-xl border border-stone-200 bg-white p-4 shadow-sm">
                  <div class="flex items-start gap-3">
                    <div class="flex size-9 shrink-0 items-center justify-center rounded-full bg-rose-50 text-rose-900">
                      <UIcon name="i-lucide-quote" class="size-4" aria-hidden="true" />
                    </div>
                    <div>
                      <p class="text-xs text-stone-700 italic">
                        &ldquo;Since 2019, we never changed this salon... perfect cutting expertise and staff is so remarkable.&rdquo;
                      </p>
                      <p class="mt-1 text-[11px] font-semibold text-stone-500">
                        &mdash; Verified Client Review
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 2. Highlights Bar -->
      <section aria-label="Business highlights" class="border-b border-stone-200 bg-white py-8">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-6 sm:grid-cols-4 lg:gap-8">
            <!-- Stat 1: Rating -->
            <div class="border-l-2 border-rose-800 pl-4">
              <div class="flex items-baseline gap-1">
                <span class="text-2xl font-bold tracking-tight text-stone-900 sm:text-3xl">{{ rating || '4.8' }}</span>
                <span class="text-xs font-semibold text-rose-800">/ 5.0</span>
              </div>
              <p class="mt-1 text-xs text-stone-500">Google Review Score</p>
            </div>

            <!-- Stat 2: Review Count -->
            <div class="border-l-2 border-stone-300 pl-4">
              <div class="flex items-baseline gap-1">
                <span class="text-2xl font-bold tracking-tight text-stone-900 sm:text-3xl">{{ reviewCount || '47' }}</span>
                <span class="text-xs font-semibold text-stone-500">reviews</span>
              </div>
              <p class="mt-1 text-xs text-stone-500">Client Ratings</p>
            </div>

            <!-- Stat 3: Loyalty Record -->
            <div class="border-l-2 border-stone-300 pl-4">
              <div class="text-2xl font-bold tracking-tight text-stone-900 sm:text-3xl">2019</div>
              <p class="mt-1 text-xs text-stone-500">Client loyalty documented since</p>
            </div>

            <!-- Stat 4: Schedule -->
            <div class="border-l-2 border-stone-300 pl-4">
              <div class="text-2xl font-bold tracking-tight text-stone-900 sm:text-3xl">7 Days</div>
              <p class="mt-1 text-xs text-stone-500">Open 10 AM &ndash; 8 PM daily</p>
            </div>
          </div>
        </div>
      </section>

      <!-- 3. About Section -->
      <section id="about" class="scroll-mt-24 border-b border-stone-200 bg-stone-50 py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-start gap-12 lg:grid-cols-12">
            <!-- Left Editorial Text -->
            <div class="lg:col-span-7">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                About The Salon
              </span>
              <h2 class="mt-2 font-serif text-2xl font-bold tracking-tight text-stone-950 sm:text-4xl text-balance">
                Precision Hair Artistry &amp; Friendly Personal Care
              </h2>
              <div class="mt-6 space-y-4 text-base leading-relaxed text-stone-700">
                <p>
                  {{ title }} is an established beauty salon serving residents of Sector O-9, Police Foundation, and surrounding areas along Main PWD Road in Islamabad.
                </p>
                <p>
                  Clients repeatedly commend the salon for remarkable haircuts, seamless color transformations such as balayage and root touch-ups, and thorough attention to detail. The team places comfort and active listening at the center of every session, ensuring your styling preferences turn out exactly as envisioned.
                </p>
                <p>
                  Whether visiting for regular maintenance, routine waxing, or a complete restyle, you are welcomed into a warm, hygienic environment managed by polite and experienced professionals.
                </p>
              </div>

              <!-- Location Quick Info Box -->
              <div class="mt-8 rounded-xl border border-stone-200 bg-white p-5 shadow-xs">
                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-stone-900">Convenient PWD Road Location</h3>
                    <p class="mt-1 text-sm text-stone-600">
                      {{ address }}
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Key Pillars -->
            <div class="lg:col-span-5">
              <div class="space-y-4">
                <div class="rounded-xl border border-stone-200 bg-white p-6 shadow-xs">
                  <div class="flex items-center gap-3">
                    <div class="flex size-9 items-center justify-center rounded-md bg-rose-50 text-rose-900">
                      <UIcon name="i-lucide-scissors" class="size-5" aria-hidden="true" />
                    </div>
                    <h3 class="font-serif text-lg font-semibold text-stone-900">
                      Cutting Expertise
                    </h3>
                  </div>
                  <p class="mt-3 text-sm leading-relaxed text-stone-600">
                    Documented client praise for tailored cutting techniques that hold their shape and structure across multiple years of regular salon visits.
                  </p>
                </div>

                <div class="rounded-xl border border-stone-200 bg-white p-6 shadow-xs">
                  <div class="flex items-center gap-3">
                    <div class="flex size-9 items-center justify-center rounded-md bg-rose-50 text-rose-900">
                      <UIcon name="i-lucide-palette" class="size-5" aria-hidden="true" />
                    </div>
                    <h3 class="font-serif text-lg font-semibold text-stone-900">
                      Color &amp; Balayage
                    </h3>
                  </div>
                  <p class="mt-3 text-sm leading-relaxed text-stone-600">
                    Artistic balayage blending and accurate root touch-up application focused on even transitions, healthy shine, and true-to-tone shade results.
                  </p>
                </div>

                <div class="rounded-xl border border-stone-200 bg-white p-6 shadow-xs">
                  <div class="flex items-center gap-3">
                    <div class="flex size-9 items-center justify-center rounded-md bg-rose-50 text-rose-900">
                      <UIcon name="i-lucide-heart-handshake" class="size-5" aria-hidden="true" />
                    </div>
                    <h3 class="font-serif text-lg font-semibold text-stone-900">
                      Attentive Hospitality
                    </h3>
                  </div>
                  <p class="mt-3 text-sm leading-relaxed text-stone-600">
                    Reviewers consistently celebrate the polite, cooperative staff that listens attentively to individual styling goals and maintains a comfortable setting.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 4. Services / Offerings -->
      <section id="offerings" class="scroll-mt-24 border-b border-stone-200 bg-white py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              Salon Services
            </span>
            <h2 class="mt-2 font-serif text-2xl font-bold tracking-tight text-stone-950 sm:text-4xl text-balance">
              Offerings &amp; Styling Specializations
            </h2>
            <p class="mt-4 text-base text-stone-600">
              Services tailored to everyday grooming, special events, and hair care, as highlighted by client feedback and salon practice.
            </p>
          </div>

          <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
            <div
              v-for="item in offerings"
              :key="item.title"
              class="flex flex-col justify-between rounded-xl border border-stone-200 bg-stone-50/50 p-6 transition-all hover:border-rose-200 hover:bg-white hover:shadow-sm"
            >
              <div>
                <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon name="i-lucide-check" class="size-5" aria-hidden="true" />
                </div>
                <h3 class="mt-4 font-serif text-lg font-semibold text-stone-900">
                  {{ item.title }}
                </h3>
                <p class="mt-2 text-sm leading-relaxed text-stone-600">
                  {{ item.summary }}
                </p>

                <ul class="mt-4 space-y-2 border-t border-stone-200/60 pt-4 text-xs text-stone-700">
                  <li v-for="point in item.points" :key="point" class="flex items-center gap-2">
                    <span class="size-1.5 rounded-full bg-rose-700" />
                    <span>{{ point }}</span>
                  </li>
                </ul>
              </div>

              <div class="mt-6 pt-4 border-t border-stone-200/50">
                <a
                  v-if="rawPhoneClean"
                  :href="`tel:${rawPhoneClean}`"
                  class="inline-flex items-center gap-1.5 text-xs font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>Inquire by phone</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 5. Gallery (Client Photography from Reviews) -->
      <section
        v-if="galleryImages.length >= 3"
        id="gallery"
        class="scroll-mt-24 border-b border-stone-200 bg-stone-50 py-16 sm:py-20"
      >
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              Real Client Transformations
            </span>
            <h2 class="mt-2 font-serif text-2xl font-bold tracking-tight text-stone-950 sm:text-4xl text-balance">
              Hair Cutting Results Shared by Clients
            </h2>
            <p class="mt-4 text-base text-stone-600">
              Photographs submitted by verified clients illustrating hair cutting, layer styling, and finished salon work over time.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div
              v-for="(photo, index) in galleryImages"
              :key="photo.url"
              class="group relative overflow-hidden rounded-2xl border border-stone-200 bg-stone-100 shadow-xs"
            >
              <img
                v-if="!imageErrorState[`gal-${index}`]"
                :src="photo.url"
                :alt="photo.alt"
                width="400"
                height="300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="h-72 w-full object-cover transition-transform duration-300 group-hover:scale-102"
                @error="onImageError(`gal-${index}`)"
              />
              <div class="absolute bottom-0 inset-x-0 bg-linear-to-t from-stone-950/80 via-stone-950/40 to-transparent p-4 text-white">
                <span class="inline-flex items-center gap-1.5 rounded-full bg-white/20 backdrop-blur-xs px-2.5 py-0.5 text-[11px] font-medium text-white">
                  <UIcon name="i-lucide-camera" class="size-3" aria-hidden="true" />
                  <span>Client-shared photo</span>
                </span>
                <p class="mt-1 text-xs text-stone-200">
                  Precision hair cutting and styling
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 6. Why Choose Us -->
      <section class="border-b border-stone-200 bg-white py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              Why Choose Sani's
            </span>
            <h2 class="mt-2 font-serif text-2xl font-bold tracking-tight text-stone-950 sm:text-4xl text-balance">
              Supported by Genuine Customer Experiences
            </h2>
          </div>

          <div class="mt-12 grid gap-8 sm:grid-cols-3">
            <div class="rounded-xl border border-stone-200 bg-stone-50/50 p-6">
              <div class="flex size-11 items-center justify-center rounded-lg bg-rose-100 text-rose-900">
                <UIcon name="i-lucide-award" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-4 font-serif text-lg font-semibold text-stone-900">
                Established Client Trust
              </h3>
              <p class="mt-2 text-sm leading-relaxed text-stone-600">
                Families and repeat clients have returned to the salon consistently since 2019, specifically relying on its steady haircutting and restyling technique.
              </p>
            </div>

            <div class="rounded-xl border border-stone-200 bg-stone-50/50 p-6">
              <div class="flex size-11 items-center justify-center rounded-lg bg-rose-100 text-rose-900">
                <UIcon name="i-lucide-sparkle" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-4 font-serif text-lg font-semibold text-stone-900">
                Tailored Color &amp; Balayage
              </h3>
              <p class="mt-2 text-sm leading-relaxed text-stone-600">
                Clients celebrate results that exceed expectations &mdash; seamless transitions, harmonious blends, and personalized shade selection for every skin tone.
              </p>
            </div>

            <div class="rounded-xl border border-stone-200 bg-stone-50/50 p-6">
              <div class="flex size-11 items-center justify-center rounded-lg bg-rose-100 text-rose-900">
                <UIcon name="i-lucide-smile" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-4 font-serif text-lg font-semibold text-stone-900">
                Polite &amp; Clean Environment
              </h3>
              <p class="mt-2 text-sm leading-relaxed text-stone-600">
                Customer feedback specifically notes the remarkable salon environment, cooperative staff attitudes, and reasonable pricing structure for quality services.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- 7. Mid-Page Call to Action -->
      <section class="border-b border-rose-950 bg-stone-950 py-14 text-white sm:py-18">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-3xl text-center">
            <h2 class="font-serif text-2xl font-bold tracking-tight sm:text-4xl text-balance">
              Ready for Your Next Haircut or Color Refresh?
            </h2>
            <p class="mt-4 text-base text-stone-300 text-pretty">
              Contact our desk directly on Main PWD Road in Islamabad to book your slot, discuss balayage shades, or confirm current daily availability.
            </p>
            <div class="mt-8 flex flex-col justify-center gap-4 sm:flex-row">
              <a
                v-if="rawPhoneClean"
                :href="`tel:${rawPhoneClean}`"
                class="inline-flex h-12 items-center justify-center gap-2 rounded-lg bg-rose-700 px-6 text-base font-semibold text-white shadow-sm transition-colors hover:bg-rose-800 focus-visible:outline-2 focus-visible:outline-rose-400"
              >
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                <span>Call {{ phone }}</span>
              </a>
              <a
                href="#contact"
                class="inline-flex h-12 items-center justify-center gap-2 rounded-lg border border-stone-700 bg-stone-900 px-6 text-base font-semibold text-stone-200 transition-colors hover:bg-stone-800 focus-visible:outline-2 focus-visible:outline-stone-400"
              >
                <UIcon name="i-lucide-mail" class="size-5 shrink-0" aria-hidden="true" />
                <span>Send An Enquiry</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- 8. Customer Reviews Section -->
      <section id="reviews" class="scroll-mt-24 border-b border-stone-200 bg-stone-50 py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <!-- Section Heading -->
          <div class="flex flex-col items-start justify-between gap-6 md:flex-row md:items-end">
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                Client Feedback
              </span>
              <h2 class="mt-2 font-serif text-2xl font-bold tracking-tight text-stone-950 sm:text-4xl">
                Selected Client Reviews
              </h2>
              <p class="mt-2 text-base text-stone-600">
                Direct quotes from verified client visits on Google Maps.
              </p>
            </div>

            <div v-if="mapsLink" class="shrink-0">
              <a
                :href="mapsLink"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-2 rounded-lg border border-stone-300 bg-white px-4 py-2 text-sm font-semibold text-stone-700 shadow-xs hover:bg-stone-100"
              >
                <span>View on Google Maps</span>
                <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
              </a>
            </div>
          </div>

          <!-- Overall Rating & Distribution Summary -->
          <div class="mt-10 grid gap-8 rounded-2xl border border-stone-200 bg-white p-6 shadow-xs lg:grid-cols-12 lg:p-8">
            <div class="flex flex-col justify-center border-b border-stone-200 pb-6 lg:col-span-4 lg:border-r lg:border-b-0 lg:pr-8 lg:pb-0">
              <div class="flex items-baseline gap-2">
                <span class="font-serif text-5xl font-bold tracking-tight text-stone-950">{{ rating || '4.8' }}</span>
                <span class="text-base font-semibold text-stone-500">/ 5.0</span>
              </div>
              <div class="mt-2 flex items-center text-amber-500" aria-hidden="true">
                <UIcon
                  v-for="i in 5"
                  :key="i"
                  name="i-lucide-star"
                  class="size-5 fill-current"
                />
              </div>
              <p class="mt-2 text-sm text-stone-600">
                Based on <strong class="font-semibold text-stone-900">{{ reviewCount || '47' }}</strong> customer ratings
              </p>
              <p class="mt-1 text-xs text-stone-500">
                44 out of 47 ratings are 5-star reviews
              </p>
            </div>

            <!-- Distribution Bars -->
            <div class="flex flex-col justify-center lg:col-span-8">
              <div v-if="ratingDistribution" class="space-y-2">
                <div
                  v-for="row in ratingDistribution"
                  :key="row.stars"
                  class="flex items-center gap-3 text-xs"
                >
                  <span class="w-12 font-medium text-stone-600">{{ row.stars }} stars</span>
                  <div class="h-2.5 grow overflow-hidden rounded-full bg-stone-100">
                    <div
                      class="h-full bg-amber-500 rounded-full"
                      :style="{ width: `${row.percent}%` }"
                    />
                  </div>
                  <span class="w-12 text-right font-medium text-stone-600">{{ row.count }}</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="mt-10 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <article
              v-for="rev in cleanedReviews"
              :key="rev.id"
              class="flex flex-col justify-between rounded-xl border border-stone-200 bg-white p-6 shadow-xs"
            >
              <div>
                <!-- Reviewer Header -->
                <div class="flex items-center gap-3">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-full bg-rose-100 font-semibold text-rose-950">
                    <img
                      v-if="rev.avatar && !imageErrorState[`rev-${rev.id}`]"
                      :src="rev.avatar"
                      :alt="rev.name"
                      class="size-10 rounded-full object-cover"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="onImageError(`rev-${rev.id}`)"
                    />
                    <span v-else>{{ rev.initials }}</span>
                  </div>
                  <div class="min-w-0 grow">
                    <h3 class="truncate text-sm font-semibold text-stone-900">
                      {{ rev.name }}
                    </h3>
                    <p class="text-xs text-stone-500">
                      {{ rev.dateText }}
                    </p>
                  </div>
                </div>

                <!-- Stars -->
                <div class="mt-3 flex items-center text-amber-500" aria-label="Rating: 5 out of 5 stars">
                  <UIcon
                    v-for="s in rev.rating"
                    :key="s"
                    name="i-lucide-star"
                    class="size-4 fill-current"
                    aria-hidden="true"
                  />
                </div>

                <!-- Review Text -->
                <div class="mt-3">
                  <p
                    class="text-sm leading-relaxed text-stone-700 whitespace-pre-line"
                    :class="{ 'line-clamp-4': !expandedReviews[rev.id] && rev.text.length > 220 }"
                  >
                    &ldquo;{{ rev.text }}&rdquo;
                  </p>
                  <button
                    v-if="rev.text.length > 220"
                    type="button"
                    class="mt-2 text-xs font-semibold text-rose-900 hover:underline"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read more' }}
                  </button>
                </div>
              </div>

              <!-- Review Footer -->
              <div class="mt-4 pt-3 border-t border-stone-100 flex items-center justify-between text-xs text-stone-500">
                <span class="inline-flex items-center gap-1">
                  <UIcon name="i-lucide-badge-check" class="size-3.5 text-emerald-600" aria-hidden="true" />
                  <span>Verified Google Review</span>
                </span>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- 9. Opening Hours -->
      <section id="hours" class="scroll-mt-24 border-b border-stone-200 bg-white py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              Salon Schedule
            </span>
            <h2 class="mt-2 font-serif text-2xl font-bold tracking-tight text-stone-950 sm:text-4xl text-balance">
              Opening Hours
            </h2>
            <p class="mt-3 text-base text-stone-600">
              Open seven days a week to accommodate work schedules and weekend visits.
            </p>
          </div>

          <div class="mx-auto mt-10 max-w-xl overflow-hidden rounded-2xl border border-stone-200 bg-stone-50 shadow-xs">
            <ul class="divide-y divide-stone-200" role="list">
              <li
                v-for="item in openHoursFormatted"
                :key="item.day"
                class="flex items-center justify-between px-6 py-4 text-sm transition-colors"
                :class="{
                  'bg-rose-50/80 font-semibold text-rose-950 ring-1 ring-inset ring-rose-200': currentDayName === item.day,
                  'text-stone-700': currentDayName !== item.day
                }"
              >
                <div class="flex items-center gap-3">
                  <span>{{ item.day }}</span>
                  <span
                    v-if="currentDayName === item.day"
                    class="rounded-full bg-rose-800 px-2 py-0.5 text-[10px] font-bold text-white uppercase tracking-wider"
                  >
                    Today
                  </span>
                </div>
                <div class="font-medium">
                  <span v-if="item.isClosed" class="text-stone-400">Closed</span>
                  <span v-else>{{ item.hours }}</span>
                </div>
              </li>
            </ul>

            <div class="border-t border-stone-200 bg-white p-4 text-center text-xs text-stone-500">
              Times displayed according to Pakistan Standard Time (Asia/Karachi).
            </div>
          </div>
        </div>
      </section>

      <!-- 10. Location Section with Embedded Map -->
      <section id="location" class="scroll-mt-24 border-b border-stone-200 bg-stone-50 py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-start gap-12 lg:grid-cols-12">
            <!-- Location Details Column -->
            <div class="lg:col-span-5">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                Visit Us
              </span>
              <h2 class="mt-2 font-serif text-2xl font-bold tracking-tight text-stone-950 sm:text-4xl text-balance">
                Location &amp; Directions
              </h2>

              <p class="mt-4 text-base leading-relaxed text-stone-700">
                Easily accessible on Main PWD Road, nestled within Sector O-9 Block B Police Foundation in Islamabad.
              </p>

              <div class="mt-8 space-y-4">
                <div class="flex items-start gap-4 rounded-xl border border-stone-200 bg-white p-4 shadow-xs">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold uppercase tracking-wider text-stone-500">Address</h3>
                    <p class="mt-1 text-sm font-semibold text-stone-900 leading-snug">
                      {{ address }}
                    </p>
                    <p class="mt-1 text-xs text-stone-500">
                      Sector O-9, Police Foundation, Islamabad
                    </p>
                  </div>
                </div>

                <div v-if="phone" class="flex items-start gap-4 rounded-xl border border-stone-200 bg-white p-4 shadow-xs">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold uppercase tracking-wider text-stone-500">Direct Phone</h3>
                    <p class="mt-1 text-sm font-semibold text-stone-900">
                      <a :href="`tel:${rawPhoneClean}`" class="hover:text-rose-900 hover:underline">
                        {{ phone }}
                      </a>
                    </p>
                    <p class="mt-1 text-xs text-stone-500">
                      Call desk for directions or inquiries
                    </p>
                  </div>
                </div>
              </div>

              <div class="mt-8 flex flex-col gap-3 sm:flex-row">
                <a
                  v-if="directionsUrl"
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex h-11 items-center justify-center gap-2 rounded-lg bg-(--brand) px-5 text-sm font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus-visible:outline-2 focus-visible:outline-rose-800"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 shrink-0" aria-hidden="true" />
                  <span>Open in Google Maps</span>
                </a>

                <a
                  v-if="rawPhoneClean"
                  :href="`tel:${rawPhoneClean}`"
                  class="inline-flex h-11 items-center justify-center gap-2 rounded-lg border border-stone-300 bg-white px-5 text-sm font-semibold text-stone-700 shadow-xs hover:bg-stone-100"
                >
                  <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
                  <span>Call Salon</span>
                </a>
              </div>
            </div>

            <!-- Map Column -->
            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-2xl border border-stone-300 bg-white shadow-md">
                <iframe
                  v-if="embedMapUrl"
                  :src="embedMapUrl"
                  title="Google Maps location of Sani's Beauty Salon on Main PWD Road, Islamabad"
                  width="100%"
                  height="420"
                  style="border:0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  class="h-80 w-full sm:h-105"
                />
                <div
                  v-else
                  class="flex h-80 flex-col items-center justify-center bg-stone-100 p-6 text-center sm:h-105"
                >
                  <UIcon name="i-lucide-map-pin" class="size-8 text-rose-800" aria-hidden="true" />
                  <p class="mt-2 text-sm font-semibold text-stone-900">{{ address }}</p>
                  <a
                    v-if="directionsUrl"
                    :href="directionsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="mt-4 text-xs font-semibold text-rose-900 underline"
                  >
                    Open Google Maps
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 11. FAQ Section -->
      <section id="faq" class="scroll-mt-24 border-b border-stone-200 bg-white py-16 sm:py-20">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              Common Questions
            </span>
            <h2 class="mt-2 font-serif text-2xl font-bold tracking-tight text-stone-950 sm:text-4xl text-balance">
              Frequently Asked Questions
            </h2>
            <p class="mt-3 text-base text-stone-600">
              Clear answers regarding services, scheduling, and visiting the salon.
            </p>
          </div>

          <div class="mt-10 space-y-4">
            <details
              v-for="(faq, idx) in faqs"
              :key="idx"
              class="group rounded-xl border border-stone-200 bg-stone-50 p-5 transition-colors open:bg-white open:shadow-xs"
            >
              <summary class="flex cursor-pointer list-none items-center justify-between text-base font-semibold text-stone-900 focus-visible:outline-2 focus-visible:outline-rose-800">
                <span>{{ faq.question }}</span>
                <span class="ml-4 flex size-7 shrink-0 items-center justify-center rounded-full bg-stone-200 text-stone-700 transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-4" aria-hidden="true" />
                </span>
              </summary>
              <div class="mt-4 pt-3 border-t border-stone-200/60 text-sm leading-relaxed text-stone-700">
                {{ faq.answer }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- 12. Contact Section & Enquiry Form -->
      <section id="contact" class="scroll-mt-24 bg-stone-50 py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-start gap-12 lg:grid-cols-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5">
              <span class="text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                Direct Assistance
              </span>
              <h2 class="mt-2 font-serif text-2xl font-bold tracking-tight text-stone-950 sm:text-4xl text-balance">
                Get in Touch
              </h2>
              <p class="mt-4 text-base leading-relaxed text-stone-700">
                Have questions about haircut styling, color services, or appointment availability? Call directly or prepare an email enquiry using our contact form.
              </p>

              <div class="mt-8 space-y-4">
                <div v-if="phone" class="rounded-xl border border-stone-200 bg-white p-5 shadow-xs">
                  <div class="flex items-center gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <h3 class="text-xs font-bold uppercase tracking-wider text-stone-500">Phone &amp; WhatsApp</h3>
                      <a :href="`tel:${rawPhoneClean}`" class="text-base font-semibold text-stone-900 hover:text-rose-900 hover:underline">
                        {{ phone }}
                      </a>
                    </div>
                  </div>
                </div>

                <div class="rounded-xl border border-stone-200 bg-white p-5 shadow-xs">
                  <div class="flex items-center gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <h3 class="text-xs font-bold uppercase tracking-wider text-stone-500">Working Hours</h3>
                      <p class="text-sm font-semibold text-stone-900">
                        Monday &ndash; Sunday: 10:00 AM &ndash; 8:00 PM
                      </p>
                    </div>
                  </div>
                </div>

                <div class="rounded-xl border border-stone-200 bg-white p-5 shadow-xs">
                  <div class="flex items-center gap-4">
                    <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                      <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <h3 class="text-xs font-bold uppercase tracking-wider text-stone-500">Address</h3>
                      <p class="text-sm font-medium text-stone-800">
                        {{ address }}
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl border border-stone-200 bg-white p-6 shadow-sm sm:p-8">
                <h3 class="font-serif text-xl font-bold text-stone-900 sm:text-2xl">
                  Send a Service Enquiry
                </h3>
                <p class="mt-2 text-sm text-stone-600">
                  Fill in your details and styling preferences. This form prepares your email with your message ready to send.
                </p>

                <form class="mt-6 space-y-4" @submit.prevent="handleFormSubmit">
                  <!-- Honeypot Field (Spam Protection) -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="honeypot-website">Do not fill this field</label>
                    <input
                      id="honeypot-website"
                      v-model="formHoneypot"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Full Name -->
                  <div>
                    <label for="contact-name" class="block text-sm font-semibold text-stone-900">
                      Full Name <span class="text-rose-700">*</span>
                    </label>
                    <input
                      id="contact-name"
                      v-model="formName"
                      type="text"
                      autocomplete="name"
                      required
                      maxlength="100"
                      class="mt-1 block w-full rounded-lg border border-stone-300 px-3.5 py-2.5 text-sm text-stone-900 placeholder:text-stone-400 focus:border-rose-800 focus:ring-1 focus:ring-rose-800 focus:outline-hidden"
                      :class="{ 'border-rose-600': formErrors.name }"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'contact-name-error' : undefined"
                      placeholder="e.g. Ayesha Khan"
                    />
                    <p v-if="formErrors.name" id="contact-name-error" class="mt-1 text-xs text-rose-700">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Address -->
                  <div>
                    <label for="contact-email" class="block text-sm font-semibold text-stone-900">
                      Email Address <span class="text-rose-700">*</span>
                    </label>
                    <input
                      id="contact-email"
                      v-model="formEmail"
                      type="email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      class="mt-1 block w-full rounded-lg border border-stone-300 px-3.5 py-2.5 text-sm text-stone-900 placeholder:text-stone-400 focus:border-rose-800 focus:ring-1 focus:ring-rose-800 focus:outline-hidden"
                      :class="{ 'border-rose-600': formErrors.email }"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'contact-email-error' : undefined"
                      placeholder="you@example.com"
                    />
                    <p v-if="formErrors.email" id="contact-email-error" class="mt-1 text-xs text-rose-700">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Number -->
                  <div>
                    <label for="contact-phone" class="block text-sm font-semibold text-stone-900">
                      Phone Number <span class="text-xs font-normal text-stone-500">(Optional)</span>
                    </label>
                    <input
                      id="contact-phone"
                      v-model="formPhone"
                      type="tel"
                      autocomplete="tel"
                      maxlength="30"
                      class="mt-1 block w-full rounded-lg border border-stone-300 px-3.5 py-2.5 text-sm text-stone-900 placeholder:text-stone-400 focus:border-rose-800 focus:ring-1 focus:ring-rose-800 focus:outline-hidden"
                      :class="{ 'border-rose-600': formErrors.phone }"
                      :aria-invalid="!!formErrors.phone"
                      :aria-describedby="formErrors.phone ? 'contact-phone-error' : undefined"
                      placeholder="+92 300 0000000"
                    />
                    <p v-if="formErrors.phone" id="contact-phone-error" class="mt-1 text-xs text-rose-700">
                      {{ formErrors.phone }}
                    </p>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="contact-message" class="block text-sm font-semibold text-stone-900">
                      Message &amp; Preferred Services <span class="text-rose-700">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="formMessage"
                      rows="4"
                      required
                      maxlength="2000"
                      class="mt-1 block w-full rounded-lg border border-stone-300 px-3.5 py-2.5 text-sm text-stone-900 placeholder:text-stone-400 focus:border-rose-800 focus:ring-1 focus:ring-rose-800 focus:outline-hidden"
                      :class="{ 'border-rose-600': formErrors.message }"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'contact-message-error' : undefined"
                      placeholder="Please let us know your desired service (haircut, balayage, styling) or preferred day."
                    />
                    <p v-if="formErrors.message" id="contact-message-error" class="mt-1 text-xs text-rose-700">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Notice regarding mail client -->
                  <p class="text-xs text-stone-500">
                    This form opens your email app with your message ready to send.
                  </p>

                  <!-- Live Accessible Feedback Status -->
                  <div
                    v-if="formFeedback"
                    role="status"
                    aria-live="polite"
                    class="rounded-lg p-3 text-sm"
                    :class="formStatus === 'error' ? 'bg-rose-50 text-rose-900' : 'bg-emerald-50 text-emerald-900 border border-emerald-200'"
                  >
                    {{ formFeedback }}
                  </div>

                  <!-- Submit Button -->
                  <button
                    type="submit"
                    class="inline-flex h-11 w-full items-center justify-center gap-2 rounded-lg bg-(--brand) px-6 text-sm font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-rose-800 sm:w-auto"
                  >
                    <UIcon name="i-lucide-send" class="size-4 shrink-0" aria-hidden="true" />
                    <span>Open Email Draft</span>
                  </button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-stone-200 bg-white py-12 text-sm text-stone-600">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-4">
          <!-- Column 1: Identity -->
          <div>
            <div class="flex items-center gap-2">
              <div class="flex size-8 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-scissors" class="size-4" aria-hidden="true" />
              </div>
              <span class="font-serif text-lg font-bold text-stone-900">{{ title }}</span>
            </div>
            <p class="mt-3 text-xs leading-relaxed text-stone-500">
              Professional beauty salon and hair styling destination on Main PWD Road, Islamabad. Rated 4.8/5 by verified clients.
            </p>
          </div>

          <!-- Column 2: Quick Links -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-stone-900">
              Navigation
            </h4>
            <ul class="mt-3 space-y-2 text-xs" role="list">
              <li>
                <a href="#about" class="hover:text-rose-900 hover:underline">About Sani's</a>
              </li>
              <li>
                <a href="#offerings" class="hover:text-rose-900 hover:underline">Hair &amp; Beauty Services</a>
              </li>
              <li>
                <a href="#reviews" class="hover:text-rose-900 hover:underline">Customer Reviews</a>
              </li>
              <li>
                <a href="#hours" class="hover:text-rose-900 hover:underline">Salon Schedule</a>
              </li>
              <li>
                <a href="#location" class="hover:text-rose-900 hover:underline">Location &amp; Map</a>
              </li>
              <li>
                <a href="#contact" class="hover:text-rose-900 hover:underline">Contact Desk</a>
              </li>
            </ul>
          </div>

          <!-- Column 3: Contact & Location -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-stone-900">
              Contact &amp; Location
            </h4>
            <div class="mt-3 space-y-2 text-xs text-stone-600">
              <p>{{ address }}</p>
              <p v-if="phone">
                <a :href="`tel:${rawPhoneClean}`" class="font-semibold text-stone-900 hover:text-rose-900">
                  {{ phone }}
                </a>
              </p>
              <p v-if="directionsUrl">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="text-rose-900 underline">
                  Google Maps Directions
                </a>
              </p>
            </div>
          </div>

          <!-- Column 4: Hours Summary -->
          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-stone-900">
              Daily Hours
            </h4>
            <p class="mt-3 text-xs text-stone-600">
              Monday &ndash; Sunday<br />
              <strong class="font-semibold text-stone-900">10:00 AM &ndash; 8:00 PM</strong>
            </p>
            <p class="mt-3 text-xs text-stone-500">
              Appointments and walk-ins welcome during working hours.
            </p>
          </div>
        </div>

        <div class="mt-12 border-t border-stone-200 pt-6 text-center text-xs text-stone-400">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div
      class="fixed bottom-0 inset-x-0 z-30 border-t border-stone-200 bg-white/95 px-4 py-3 shadow-lg backdrop-blur-md md:hidden pb-[env(safe-area-inset-bottom)]"
    >
      <div class="grid grid-cols-2 gap-3">
        <a
          v-if="rawPhoneClean"
          :href="`tel:${rawPhoneClean}`"
          class="flex h-11 items-center justify-center gap-2 rounded-lg bg-(--brand) px-4 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark) focus-visible:outline-2 focus-visible:outline-rose-800"
        >
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
          <span>Call Now</span>
        </a>

        <a
          v-if="directionsUrl"
          :href="directionsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex h-11 items-center justify-center gap-2 rounded-lg border border-stone-300 bg-white px-4 text-sm font-semibold text-stone-800 shadow-xs hover:bg-stone-100 focus-visible:outline-2 focus-visible:outline-rose-800"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-rose-800" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Scoped adjustments for smooth in-page experience */
:root {
  scroll-behavior: smooth;
}
</style>
