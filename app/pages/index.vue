<script setup lang="ts">
import { ref, computed } from 'vue'

definePageMeta({ colorMode: 'light' })

const business = {
  title: 'Tayyab Event Decor',
  category: 'Event planner',
  categories: [
    'Event planner',
    'Service establishment',
    'Event management company',
    'Party planner',
    'Wedding planner',
    'Wedding service'
  ],
  phone: '+92 316 5768553',
  review_count: 9,
  review_rating: 5,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 0,
    '4': 0,
    '5': 9
  },
  latitude: 33.6161162,
  longitude: 73.086108,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdBVEbLwS-UMvkUSGPbn5hLVcEd7xtozG5ccGbG4snEqwomHC_HRpgHoHI277Rhh8x1vVP1U9apdZ8Ap2qALd2s30ZfvIqKDGwczzGPwcsQZVtuIfBoKP7E27r09uEssSZdU39KMITR1tpR=w408-h580-k-no',
  timezone: 'Asia/Karachi',
  place_id: 'ChIJ8St9gRtlHmARkoGdLSU55TI',
  link: 'https://www.google.com/maps/place/Tayyab+Event+Decor/data=!4m7!3m6!1s0x601e651b817d2bf1:0x32e539252d9d8192!8m2!3d33.6161162!4d73.086108!16s%2Fg%2F11zftws_bs!19sChIJ8St9gRtlHmARkoGdLSU55TI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  user_reviews: [
    {
      Name: 'Mohsin Malik',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIw0wGTDTZLEEGmufAvYh-b-3jI_iSvVfSxkVeIoUfEgaJ5Cw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Tayyab Events Decor is highly recommended! Their event decoration, creativity, quality of work, and attention to detail are truly impressive. The team is professional, cooperative, and committed to making every event memorable. If you’re looking for beautiful and reliable event decoration services, Tayyab Events Decor is definitely a great choice. Highly recommended! ⭐⭐⭐⭐⭐',
      When: 'a month ago',
      published_at: '2026-10-05T08:10:51.105288Z'
    },
    {
      Name: 'Explore with Malak Noor',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUTOEbTJAhLPzkq5jAvD8mE5oZz5zhgZjz8nW84pGeUQHxfe4w=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Best event planner and decorator. Amazing decorations, affordable prices, and excellent service. Highly recommended!',
      When: '5 months ago',
      published_at: '2026-06-17T09:21:28.394427Z'
    },
    {
      Name: 'Muhammad Umar Awan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKOdjfHlK_jXY-kVpM-Q4H8T7ZOA15Drl80LpwrznyFDAN16w=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'The best event decor service in Rawalpindi their work is so elegant nice and beautiful',
      When: '5 months ago',
      published_at: '2026-06-16T16:49:31.056097Z'
    },
    {
      Name: 'Wahab Ktk',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUXOZ6VbtwmnqvDU-ZAyb6MKT8ZCoVq5bsXkTtsneNrB_HDockJ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I am so impress highly recommended',
      When: '2 months ago',
      published_at: '2026-09-29T07:54:29.961511Z'
    },
    {
      Name: 'Ch Salman',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJC_tn1Nq_asxIbVbcwdWmm0Ye75R5gFlpIT1sovNJLhJ28GA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Good experience bro nice work ❤👑✨',
      When: '5 months ago',
      published_at: '2026-06-19T10:03:30.271334Z'
    }
  ]
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: 'Tayyab Event Decor | Event Planner in Rawalpindi',
  description: 'Top-rated event planner and wedding decorator in Rawalpindi. Professional event management, stunning decorations, and meticulous attention to detail.',
  ogTitle: 'Tayyab Event Decor | Event Planner in Rawalpindi',
  ogDescription: 'Top-rated event planner and wedding decorator in Rawalpindi. Professional event management, stunning decorations, and meticulous attention to detail.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Tayyab Event Decor | Event Planner in Rawalpindi',
  twitterDescription: 'Top-rated event planner and wedding decorator in Rawalpindi. Professional event management, stunning decorations, and meticulous attention to detail.'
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
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    },
    url: business.link
  })
])

const mobileMenuOpen = ref(false)
const expandedReviews = ref<Record<number, boolean>>({})

const toggleReview = (index: number) => {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

const cleanedPhone = computed(() => business.phone.replace(/[^\d+]/g, ''))
const telHref = computed(() => `tel:${cleanedPhone.value}`)

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

const mapEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const heroImageUrl = computed(() => {
  return business.thumbnail.replace(/=w\d+-[^k]+/, '=w1200-k-no')
})

const formatDate = (isoString: string) => {
  try {
    const date = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

const getInitials = (name: string) => {
  return name
    .split(' ')
    .map((n) => n[0])
    .join('')
    .substring(0, 2)
    .toUpperCase()
}

const handleImageError = (event: Event) => {
  const target = event.target as HTMLElement
  const container = target.closest('.image-container') || target.parentElement
  if (container) {
    container.style.display = 'none'
  } else {
    target.style.display = 'none'
  }
}
</script>

<template>
  <div 
    class="min-h-dvh bg-white text-stone-900 font-sans selection:bg-amber-100 selection:text-amber-900"
    :style="{
      '--brand': '#b45309',
      '--brand-dark': '#92400e',
      '--brand-soft': '#fef3c7',
      '--brand-ink': '#78350f'
    }"
  >
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-stone-900 focus:text-white focus:rounded-md"
    >
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-bold tracking-tight text-stone-900 flex items-center gap-2">
          <span>Tayyab Event Decor</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a 
            :href="telHref" 
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-full bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-all shadow-xs motion-reduce:transition-none"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 text-stone-700 hover:text-stone-900 rounded-lg focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-stone-900"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
        >
          About
        </a>
        <a 
          href="#services" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
        >
          Reviews
        </a>
        <a 
          href="#contact" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
        >
          Contact
        </a>
        <div class="pt-2">
          <a 
            :href="telHref" 
            class="w-full inline-flex justify-center items-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-all"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden bg-stone-900 text-white py-20 sm:py-32">
        <div class="absolute inset-0 z-0 opacity-40 image-container">
          <img 
            :src="heroImageUrl" 
            alt="Tayyab Event Decor – Event planner" 
            class="w-full h-full object-cover"
            width="1200"
            height="800"
            decoding="async"
            loading="eager"
            fetchpriority="high"
            @error="handleImageError"
          />
          <div class="absolute inset-0 bg-gradient-to-t from-stone-950 via-stone-900/60 to-transparent"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl space-y-6">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-md border border-white/20 text-amber-300 text-xs sm:text-sm font-medium tracking-wide">
              <UIcon name="i-lucide-star" class="size-4 fill-amber-300" />
              <span>Rated 5.0 out of 5 by local clients</span>
            </div>

            <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl font-bold tracking-tight text-balance leading-tight">
              Tayyab Event Decor
            </h1>

            <p class="text-lg sm:text-xl text-stone-200 text-pretty font-light max-w-2xl leading-relaxed">
              Premier event planning, wedding decoration, and creative management services based in Rawalpindi. Transforming your special celebrations into unforgettable experiences.
            </p>

            <div class="flex flex-wrap items-center gap-4 pt-4">
              <a 
                :href="telHref"
                class="inline-flex items-center gap-2 px-6 py-3.5 rounded-full bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-all shadow-lg shadow-amber-900/20"
              >
                <UIcon name="i-lucide-phone" class="size-5" />
                <span>Call +92 316 5768553</span>
              </a>
              <a 
                :href="directionsUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-2 px-6 py-3.5 rounded-full bg-white/10 backdrop-blur-md border border-white/20 text-white font-medium hover:bg-white/20 transition-all"
              >
                <UIcon name="i-lucide-map-pin" class="size-5" />
                <span>Get Directions</span>
              </a>
            </div>

            <div class="pt-8 border-t border-white/10 flex items-center gap-6 text-sm text-stone-300">
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-amber-400" />
                <span>Professional Team</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-amber-400" />
                <span>Attention to Detail</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-amber-400" />
                <span>Custom Decor</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-stone-200 bg-stone-50 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center justify-center md:justify-start gap-3">
              <div class="p-3 rounded-xl bg-amber-100 text-amber-800">
                <UIcon name="i-lucide-star" class="size-6 fill-amber-600 text-amber-600" />
              </div>
              <div>
                <div class="text-2xl font-bold font-serif text-stone-900">5.0 / 5.0</div>
                <div class="text-xs text-stone-500">Based on 9 Google reviews</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-3">
              <div class="p-3 rounded-xl bg-stone-200 text-stone-800">
                <UIcon name="i-lucide-calendar" class="size-6" />
              </div>
              <div>
                <div class="text-2xl font-bold font-serif text-stone-900">Event Planner</div>
                <div class="text-xs text-stone-500">Rawalpindi & Surroundings</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-3">
              <div class="p-3 rounded-xl bg-emerald-100 text-emerald-800">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div>
                <div class="text-2xl font-bold font-serif text-stone-900">Top Rated</div>
                <div class="text-xs text-stone-500">Wedding & Party Decor</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-3">
              <div class="p-3 rounded-xl bg-blue-100 text-blue-800">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <div>
                <div class="text-2xl font-bold font-serif text-stone-900">Direct Contact</div>
                <div class="text-xs text-stone-500">Quick Consultation</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand)">About Our Practice</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Exceptional event decoration & management in Rawalpindi
              </h2>
              <p class="text-stone-600 leading-relaxed text-base sm:text-lg">
                Tayyab Event Decor specializes in crafting elegant, beautiful, and memorable event environments. Reviewers consistently highlight our professional team, creative event styling, and meticulous attention to detail.
              </p>
              <p class="text-stone-600 leading-relaxed text-base">
                Whether you are planning a magnificent wedding, a private celebration, or a corporate gathering, our cooperative team is committed to delivering affordable prices and stellar execution without compromise.
              </p>

              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="p-4 rounded-xl bg-stone-50 border border-stone-100 flex items-start gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Creative Design</h3>
                    <p class="text-xs text-stone-500 mt-1">Unique theme concepts and elegant aesthetic arrangements.</p>
                  </div>
                </div>
                <div class="p-4 rounded-xl bg-stone-50 border border-stone-100 flex items-start gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-stone-900 text-sm">Reliable Service</h3>
                    <p class="text-xs text-stone-500 mt-1">Cooperative and punctual team dedicated to your timeline.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 image-container">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-stone-100 aspect-4/3">
                <img 
                  :src="business.thumbnail" 
                  alt="Tayyab Event Decor setup" 
                  class="w-full h-full object-cover"
                  width="600"
                  height="450"
                  loading="lazy"
                  decoding="async"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 sm:py-28 bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand)">What We Offer</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Our Event Services
            </h2>
            <p class="text-stone-600 text-base">
              Comprehensive event planning and decoration categories supported by our professional team.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(cat, idx) in business.categories" 
              :key="idx"
              class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs hover:border-amber-300 transition-all duration-200 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-serif font-bold text-lg">
                  0{{ idx + 1 }}
                </div>
                <h3 class="font-serif text-xl font-bold text-stone-900">{{ cat }}</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Professional {{ cat.toLowerCase() }} tailored to your specific requirements with elegant aesthetic standards and dependable execution.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-medium text-stone-500 uppercase tracking-wider">Available Now</span>
                <a :href="telHref" class="text-sm font-medium text-(--brand) hover:underline inline-flex items-center gap-1">
                  Inquire <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Review Themes -->
      <section class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand)">Client Experiences</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Why Clients Recommend Us
            </h2>
            <p class="text-stone-600 text-base">
              Insights shared by guests and clients who experienced our decoration and planning services.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-100 space-y-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
              </div>
              <h3 class="font-serif font-bold text-lg text-stone-900">Attention to Detail</h3>
              <p class="text-stone-600 text-sm italic">
                "Their event decoration, creativity, quality of work, and attention to detail are truly impressive."
              </p>
              <div class="text-xs text-stone-500 font-medium">— Mohsin Malik</div>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-100 space-y-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
              </div>
              <h3 class="font-serif font-bold text-lg text-stone-900">Affordable Pricing</h3>
              <p class="text-stone-600 text-sm italic">
                "Best event planner and decorator. Amazing decorations, affordable prices, and excellent service."
              </p>
              <div class="text-xs text-stone-500 font-medium">— Explore with Malak Noor</div>
            </div>

            <div class="bg-stone-50 p-8 rounded-2xl border border-stone-100 space-y-4">
              <div class="flex items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
              </div>
              <h3 class="font-serif font-bold text-lg text-stone-900">Elegant Work</h3>
              <p class="text-stone-600 text-sm italic">
                "The best event decor service in Rawalpindi their work is so elegant nice and beautiful."
              </p>
              <div class="text-xs text-stone-500 font-medium">— Muhammad Umar Awan</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 sm:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand)">Verified Reviews</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Trusted by Our Clients
              </h2>
              <p class="text-stone-600">
                Read what clients have to say about their experience with Tayyab Event Decor on Google.
              </p>

              <div class="bg-white p-6 rounded-2xl border border-stone-200 shadow-xs space-y-4">
                <div class="flex items-center gap-4">
                  <div class="text-4xl font-serif font-bold text-stone-900">5.0</div>
                  <div>
                    <div class="flex items-center gap-1 text-amber-500">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-500" />
                    </div>
                    <div class="text-sm text-stone-500 mt-0.5">Based on {{ business.review_count }} Google reviews</div>
                  </div>
                </div>

                <div class="space-y-2 pt-2 border-t border-stone-100">
                  <div v-for="(count, stars) in business.reviews_per_rating" :key="stars" class="flex items-center gap-3 text-sm">
                    <span class="w-12 text-stone-600 font-medium">{{ stars }} star</span>
                    <div class="flex-1 h-2.5 bg-stone-100 rounded-full overflow-hidden">
                      <div 
                        class="h-full bg-amber-500 rounded-full" 
                        :style="{ width: business.review_count > 0 ? `${(Number(count) / business.review_count) * 100}%` : '0%' }"
                      ></div>
                    </div>
                    <span class="w-8 text-right text-stone-500 text-xs">{{ count }}</span>
                  </div>
                </div>

                <div class="pt-2">
                  <a 
                    :href="business.link" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="block text-center w-full py-2.5 px-4 rounded-xl bg-stone-100 hover:bg-stone-200 text-stone-800 text-sm font-medium transition-colors"
                  >
                    Read all reviews on Google
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div 
                v-for="(review, index) in business.user_reviews" 
                :key="index"
                class="bg-white p-6 sm:p-8 rounded-2xl border border-stone-200 shadow-xs space-y-4"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar 
                      :src="review.ProfilePicture" 
                      :alt="review.Name"
                      size="md"
                    >
                      <template #fallback>
                        {{ getInitials(review.Name) }}
                      </template>
                    </UAvatar>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm sm:text-base">{{ review.Name }}</h3>
                      <p class="text-xs text-stone-500">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                </div>

                <p 
                  class="text-stone-700 text-sm sm:text-base whitespace-pre-line leading-relaxed"
                  :class="{ 'line-clamp-3': !expandedReviews[index] }"
                >
                  {{ review.Description }}
                </p>

                <button 
                  v-if="review.Description && review.Description.length > 150"
                  @click="toggleReview(index)"
                  class="text-xs font-medium text-(--brand) hover:underline focus-visible:outline-hidden"
                >
                  {{ expandedReviews[index] ? 'Show less' : 'Read more' }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location -->
      <section id="contact" class="py-20 sm:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand)">Get in Touch</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Plan Your Next Event
              </h2>
              <p class="text-stone-600">
                Contact us directly to discuss your upcoming wedding, party, or corporate event requirements in Rawalpindi.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-stone-50 border border-stone-100">
                  <div class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-stone-500 uppercase">Phone</div>
                    <a :href="telHref" class="text-stone-900 font-semibold hover:text-(--brand) transition-colors">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-stone-50 border border-stone-100">
                  <div class="p-2.5 rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-stone-500 uppercase">Location</div>
                    <div class="text-stone-900 font-medium">Rawalpindi, Pakistan</div>
                    <a 
                      :href="directionsUrl" 
                      target="_blank" 
                      rel="noopener noreferrer"
                      class="text-xs font-medium text-(--brand) hover:underline mt-1 inline-block"
                    >
                      Get Directions &rarr;
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="telHref" 
                  class="inline-flex items-center gap-2 px-6 py-3.5 rounded-full bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-all shadow-md"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call Now for Consultation</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-lg border border-stone-200 aspect-16/9 lg:aspect-4/3">
                <iframe 
                  :src="mapEmbedUrl" 
                  class="w-full h-full border-0"
                  allowfullscreen 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Map showing Tayyab Event Decor location"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-stone-800">
          <div class="space-y-4">
            <div class="font-serif text-xl font-bold text-white">Tayyab Event Decor</div>
            <p class="text-sm text-stone-400 leading-relaxed max-w-sm">
              Premier event planning, wedding decoration, and creative management services based in Rawalpindi.
            </p>
          </div>

          <div class="space-y-4">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Direct Contact</div>
            <ul class="space-y-2 text-sm">
              <li>
                <a :href="telHref" class="hover:text-white transition-colors flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>{{ business.phone }}</span>
                </a>
              </li>
              <li>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>Rawalpindi, Pakistan</span>
                </a>
              </li>
              <li>
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors flex items-center gap-2">
                  <UIcon name="i-lucide-globe" class="size-4" />
                  <span>View on Google Maps</span>
                </a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} Tayyab Event Decor. All rights reserved.</div>
          <div class="flex items-center gap-4">
            <span>Event planner &amp; wedding decorator</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
