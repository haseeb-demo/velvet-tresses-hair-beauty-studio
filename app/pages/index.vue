<script setup lang="ts">
/**
 * Velvet Tresses Hair & Beauty Studio - Islamabad, Pakistan
 * Production-ready Landing Page
 */

const business = {
  title: "Velvet Tresses Hair & Beauty Studio",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "zaki centre, I-8 Markaz, Islamabad, Pakistan",
  complete_address: {
    street: "zaki centre",
    borough: "I-8 Markaz",
    city: "Islamabad",
    country: "PK"
  },
  phone: "+92 335 0009820",
  latitude: 33.667209,
  longitude: 73.0736489,
  timezone: "Asia/Karachi",
  review_count: 182,
  review_rating: 4.9,
  reviews_per_rating: { "1": 3, "2": 0, "3": 0, "4": 4, "5": 175 },
  open_hours: {
    "Monday": ["11 AM–8 PM"],
    "Tuesday": ["11 AM–8 PM"],
    "Wednesday": ["11 AM–8 PM"],
    "Thursday": ["11 AM–8 PM"],
    "Friday": ["11 AM–8 PM"],
    "Saturday": ["11 AM–8 PM"],
    "Sunday": ["11 AM–8 PM"]
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdT3bBgDwhPeO23cJpdleQIgf0j_lywScIDIZoARSlFNyGSfBWSNVlOvT-3nt8B7FUZhqWZ2vKs9vlxwn-IFOMCfdwfuQ1EgkqXl9RdUY8i1eAt6mYW4Rsq5-oKl8Epb4PNFvUN_RQ75dB3=w800-h1200-k-no",
  user_reviews: [
    {
      "Name": "Sidra Ali",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUVUi_gjQ7s0g2Xa5oz8DkoMeEwAk2QYS6Ib8wY88qzlq647211=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "I had such a wonderful experience at this salon! I got a manicure and nail art done by Meerub, and she did an absolutely amazing job. She was incredibly professional, patient, and paid attention to every little detail. My nails turned out even better than I had imagined—clean, elegant, and beautifully designed. The salon was clean, the staff was friendly, and the overall experience was very relaxing. Highly recommend asking for Meerub if you're looking for flawless nail art.",
      "Images": ["https://lh3.googleusercontent.com/grass-cs/AABkmLdXKmrlIr8elxpojcFiZE2Durtt1R2ALbJyI6ft4kTR_CS3ksTxLubH9BzVRVSj06z6yGmW6-CODVURJFUGNAU9M9e6eSjIZWaeR0P9Wj2h8TkDVDm7C8G41rLYIYnrDVAS2ORMXmLCA6ij=k-no"],
      "published_at": "2026-07-18T10:31:45Z"
    },
    {
      "Name": "Alishbah Naz",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVUVkg00SXuFlMBZrEMgGKIBzD9POx2PPjXNG6CXNVILqw4Ahyg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Had the the amazing hair cut experience once again with Ms. Laila! She's an artist and really amazing and what she does. I'll always choose her for my hair. Thank You!",
      "Images": ["https://lh3.googleusercontent.com/grass-cs/AABkmLcvytV3f97Nxb_U2_-ALdZyHXNcsjndosQlbL9QMAJBFk0U8OrrS85-mO6QSOzUdiZ6fqFOItby26lhzEH88pS4ZXlNql4yBYkq75mOE52VFvtCjYfHDfxmsw32_c_riHTSYWiWAzPnQgU=k-no"],
      "published_at": "2026-08-06T09:43:13Z"
    },
    {
      "Name": "saniiya raza",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUy-U0uOmF5wcSOz-SpRh4aT_2vfRORvPAvT4FK1YJ8yE7vABi0=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Had an amazing haircut experience with Miss Laiba! She did a fantastic job with both my haircut and my cousin’s. Her skills, attention to detail, and professionalism are truly commendable.",
      "Images": null,
      "published_at": "2026-11-14T10:14:58Z"
    }
  ],
  link: "https://www.google.com/maps/place/Velvet+Tresses+Hair+%26+Beauty+Studio/data=!4m7!3m6!1s0xac9e4c8f162a6ae5:0x1d88675cdce722fa!8m2!3d33.667209!4d73.0736489"
};

definePageMeta({ colorMode: 'light' });

const brandStyles = {
  '--brand': '#9d174d', // rose-800
  '--brand-dark': '#831843', // rose-900
  '--brand-soft': '#fdf2f8', // rose-50
  '--brand-ink': '#9d174d',
};

// --- Computed Data ---

const formattedPhone = computed(() => business.phone.replace(/[^\d+]/g, ''));
const mapsDirUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`);

const currentDayData = ref<{ day: string; hours: string } | null>(null);
const isMenuOpen = ref(false);

const navLinks = [
  { label: 'Home', to: '#home' },
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Contact', to: '#contact' }
];

const galleryImages = computed(() => {
  const imgs: string[] = [];
  business.user_reviews.forEach(r => {
    if (r.Images) imgs.push(...r.Images);
  });
  return [...new Set(imgs)].slice(0, 8);
});

onMounted(() => {
  try {
    const today = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date());
    const hours = business.open_hours[today as keyof typeof business.open_hours];
    if (hours) {
      currentDayData.value = { day: today, hours: hours[0] };
    }
  } catch (e) {
    // Fallback to null if timezone is invalid
  }
});

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
});

useSeoMeta({
  title: `${business.title} | Premium ${business.category} in Islamabad`,
  description: `Experience professional hair and beauty services at ${business.title}. Rated ${business.review_rating}/5 by ${business.review_count} guests in I-8 Markaz, Islamabad.`,
  ogTitle: `${business.title} | ${business.category} Islamabad`,
  ogDescription: `Flawless hair, elegant nail art, and a relaxing experience at Zaki Centre.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
});

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressCountry: business.complete_address.country,
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude,
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count,
    }
  })
]);

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
);

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
);

const handleImageError = (e: Event) => {
  const target = e.target as HTMLElement;
  const parent = target.closest('.image-container');
  if (parent) parent.remove();
  else target.remove();
};

const formatDate = (iso: string) => {
  const date = new Date(iso);
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date);
};

const closeMenu = () => { isMenuOpen.value = false; };

onMounted(() => {
  const handleEsc = (e: KeyboardEvent) => { if (e.key === 'Escape') closeMenu(); };
  window.addEventListener('keydown', handleEsc);
  onUnmounted(() => window.removeEventListener('keydown', handleEsc));
});
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-zinc-900 font-sans antialiased">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-zinc-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-serif font-bold tracking-tight text-(--brand-ink)">Velvet Tresses</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" 
             class="text-sm font-medium text-zinc-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <a :href="`tel:${formattedPhone}`" 
             class="inline-flex items-center justify-center px-5 py-2.5 rounded-full bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-sm">
            Call to Book
          </a>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 text-zinc-600 hover:text-(--brand-ink)"
                :aria-expanded="isMenuOpen" aria-label="Toggle menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 translate-y-[-10px]" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 translate-y-[-10px]"
      >
        <div v-if="isMenuOpen" class="absolute top-20 left-0 w-full bg-white border-b border-zinc-200 p-6 md:hidden shadow-xl">
          <div class="flex flex-col gap-6">
            <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="closeMenu"
               class="text-lg font-medium text-zinc-800">
              {{ link.label }}
            </a>
            <a :href="`tel:${formattedPhone}`" class="w-full text-center py-4 rounded-xl bg-(--brand) text-white font-bold text-lg">
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero -->
      <section id="home" class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-12 items-center">
          <div class="max-w-2xl">
            <UBadge variant="subtle" class="mb-6 bg-(--brand-soft) text-(--brand-ink) border-none px-3 py-1 text-sm font-semibold">
              Premium Beauty Salon in Islamabad
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-serif font-bold text-zinc-900 leading-tight mb-6">
              Discover Your Most Radiating Self at <span class="text-(--brand-ink)">Velvet Tresses</span>
            </h1>
            <p class="text-lg md:text-xl text-zinc-600 mb-10 leading-relaxed text-pretty">
              A sanctuary of elegance in I-8 Markaz. From artistry in hair styling to flawless nail design, we provide meticulous beauty services tailored to your unique style.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4 mb-10">
              <a :href="`tel:${formattedPhone}`" 
                 class="inline-flex items-center justify-center gap-2 px-8 py-4 rounded-full bg-(--brand) text-white font-bold text-lg hover:bg-(--brand-dark) transition-all shadow-lg hover:shadow-xl active:scale-95">
                <UIcon name="i-lucide-phone" class="size-5" />
                Book Your Appointment
              </a>
              <a :href="mapsDirUrl" target="_blank" rel="noopener noreferrer"
                 class="inline-flex items-center justify-center gap-2 px-8 py-4 rounded-full border-2 border-zinc-200 text-zinc-700 font-bold text-lg hover:bg-zinc-50 transition-all active:scale-95">
                <UIcon name="i-lucide-map-pin" class="size-5" />
                Get Directions
              </a>
            </div>

            <div class="flex items-center gap-4 text-zinc-500">
              <div class="flex gap-1 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-medium text-zinc-900">{{ business.review_rating }} Rating</span>
              <span class="text-zinc-300">|</span>
              <span class="text-sm">{{ business.review_count }} Professional Reviews</span>
            </div>
          </div>

          <div class="relative">
            <div class="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl relative z-10 bg-zinc-100">
              <img :src="business.thumbnail" 
                   :alt="`${business.title} Interior`"
                   class="w-full h-full object-cover"
                   width="800" height="1000"
                   fetchpriority="high" loading="eager"
                   @error="handleImageError" />
            </div>
            <div class="absolute -top-6 -right-6 w-32 h-32 bg-(--brand-soft) rounded-full -z-0"></div>
            <div class="absolute -bottom-10 -left-10 w-64 h-64 bg-zinc-50 rounded-full -z-0"></div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-zinc-50 border-y border-zinc-100 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div>
              <p class="text-3xl font-bold text-zinc-900 mb-1">4.9/5</p>
              <p class="text-sm text-zinc-500 uppercase tracking-widest font-semibold">Google Rating</p>
            </div>
            <div>
              <p class="text-3xl font-bold text-zinc-900 mb-1">180+</p>
              <p class="text-sm text-zinc-500 uppercase tracking-widest font-semibold">Happy Guests</p>
            </div>
            <div>
              <p class="text-3xl font-bold text-zinc-900 mb-1">I-8 Markaz</p>
              <p class="text-sm text-zinc-500 uppercase tracking-widest font-semibold">Location</p>
            </div>
            <div v-if="currentDayData">
              <p class="text-xl font-bold text-zinc-900 mb-1">{{ currentDayData.hours }}</p>
              <p class="text-sm text-zinc-500 uppercase tracking-widest font-semibold">Open Today</p>
            </div>
            <div v-else>
              <p class="text-3xl font-bold text-zinc-900 mb-1">7 Days</p>
              <p class="text-sm text-zinc-500 uppercase tracking-widest font-semibold">Open Weekly</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About & Services -->
      <section id="about" class="py-20 md:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <h2 class="text-3xl md:text-4xl font-serif font-bold mb-8">Refined Beauty Artistry</h2>
              <p class="text-lg text-zinc-600 leading-relaxed mb-6">
                Located in the heart of Zaki Centre, Velvet Tresses is defined by professional precision and a warm, welcoming atmosphere. Our studio focuses on delivering flawless results that enhance your natural beauty.
              </p>
              <p class="text-lg text-zinc-600 leading-relaxed mb-8">
                According to our community, we are known for our meticulous attention to detail, highly professional staff, and the use of premium products to ensure a relaxing and transformative salon experience.
              </p>
              
              <div id="services" class="space-y-4 scroll-mt-32">
                <UAccordion :items="[
                  { label: 'Hair Styling & Cutting', content: 'Our specialist Ms. Laila and Miss Laiba are celebrated for their artistry in precision haircuts and styling tailored to your face shape and hair type.', defaultOpen: true },
                  { label: 'Manicure & Nail Design', content: 'Experience professional nail art and elegant manicures. Our specialist Meerub is highly recommended by guests for clean, beautifully designed nails.' },
                  { label: 'Complete Beauty Services', content: 'Our dedicated team including Sehar, Tania, and Shunaina provides a generous amount of time and premium products for every beauty treatment.' }
                ]" 
                class="border rounded-2xl overflow-hidden shadow-sm"
                :ui="{ trigger: 'hover:bg-zinc-50 font-semibold px-6 py-4', content: 'px-6 pb-6 text-zinc-600 leading-relaxed' }" />
              </div>
            </div>
            <div class="lg:w-1/2 grid grid-cols-2 gap-4">
              <div v-for="(img, idx) in galleryImages.slice(0, 4)" :key="idx" class="image-container aspect-square rounded-2xl overflow-hidden shadow-md">
                <img :src="img" alt="Service result" class="w-full h-full object-cover" loading="lazy" @error="handleImageError" referrerpolicy="no-referrer" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-zinc-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-8 mb-12">
            <div>
              <h2 class="text-3xl md:text-4xl font-serif font-bold mb-4">Guest Experiences</h2>
              <div class="flex items-center gap-3">
                <span class="text-5xl font-bold text-zinc-900">{{ business.review_rating }}</span>
                <div>
                  <div class="flex gap-0.5 text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <p class="text-sm text-zinc-500 font-medium">Based on {{ business.review_count }} reviews</p>
                </div>
              </div>
            </div>
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) font-bold hover:underline inline-flex items-center gap-1">
              Read all Google reviews <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>

          <div class="grid md:grid-cols-3 gap-6">
            <div v-for="review in business.user_reviews" :key="review.published_at" class="bg-white p-8 rounded-3xl shadow-sm border border-zinc-100 flex flex-col">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <p class="font-bold text-zinc-900 leading-none mb-1">{{ review.Name }}</p>
                  <p class="text-xs text-zinc-400">{{ formatDate(review.published_at) }}</p>
                </div>
              </div>
              <div class="flex gap-0.5 text-amber-400 mb-4">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-zinc-600 leading-relaxed line-clamp-6 text-pretty whitespace-pre-line">
                {{ review.Description }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="py-20 md:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid lg:grid-cols-2 gap-16 items-start">
          <div>
            <h2 class="text-3xl font-serif font-bold mb-8">Visit Us in I-8 Markaz</h2>
            <div class="space-y-8">
              <div class="flex gap-4">
                <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                </div>
                <div>
                  <h3 class="font-bold text-lg mb-1">Our Address</h3>
                  <p class="text-zinc-600 text-lg leading-relaxed">
                    {{ business.complete_address.street }}, {{ business.complete_address.borough }}<br />
                    {{ business.complete_address.city }}, Pakistan
                  </p>
                  <a :href="mapsDirUrl" target="_blank" rel="noopener noreferrer" class="mt-4 inline-flex items-center gap-1 font-bold text-(--brand-ink) hover:underline">
                    Get Driving Directions <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </a>
                </div>
              </div>

              <div class="flex gap-4">
                <div class="size-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                </div>
                <div>
                  <h3 class="font-bold text-lg mb-1">Call Us</h3>
                  <p class="text-zinc-600 text-lg leading-relaxed">{{ business.phone }}</p>
                  <p class="text-sm text-zinc-400">Appointment required for hair styling.</p>
                </div>
              </div>
            </div>

            <div class="mt-12 bg-zinc-50 rounded-3xl p-8 border border-zinc-100">
              <h3 class="font-bold text-xl mb-6 flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-5" />
                Opening Hours
              </h3>
              <div class="space-y-3">
                <div v-for="(hours, day) in business.open_hours" :key="day" 
                     class="flex justify-between items-center py-2 border-b border-zinc-200/50 last:border-0"
                     :class="{ 'font-bold text-(--brand-ink)': currentDayData?.day === day }">
                  <span class="text-zinc-700" :class="{ 'text-(--brand-ink)': currentDayData?.day === day }">{{ day }}</span>
                  <span class="font-medium">{{ hours[0] }}</span>
                </div>
              </div>
            </div>
          </div>

          <div class="relative w-full aspect-square md:aspect-video lg:aspect-square rounded-3xl overflow-hidden shadow-inner border-8 border-zinc-50">
            <iframe 
              :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
              class="absolute inset-0 w-full h-full"
              style="border:0"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
              :title="`Map showing ${business.title} in Islamabad`"
            ></iframe>
          </div>
        </div>
      </section>

      <!-- CTA Section -->
      <section id="contact" class="pb-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="bg-(--brand) rounded-3xl p-12 md:p-20 text-center relative overflow-hidden">
            <div class="relative z-10">
              <h2 class="text-3xl md:text-5xl font-serif font-bold text-white mb-6">Transform Your Look Today</h2>
              <p class="text-rose-100 text-lg md:text-xl max-w-2xl mx-auto mb-10">
                Contact our professional team to discuss your beauty goals or to book a relaxing manicure or hair styling session.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center">
                <a :href="`tel:${formattedPhone}`" class="px-10 py-5 rounded-full bg-white text-(--brand-ink) font-bold text-xl hover:bg-rose-50 transition-colors shadow-xl">
                  Call {{ business.phone }}
                </a>
              </div>
            </div>
            <!-- Decorative circle -->
            <div class="absolute -bottom-20 -right-20 size-80 bg-white/10 rounded-full blur-3xl"></div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-white py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2">
            <p class="text-2xl font-serif font-bold mb-6">Velvet Tresses</p>
            <p class="text-zinc-400 max-w-sm mb-6 leading-relaxed">
              Professional hair and beauty studio in I-8 Markaz, Islamabad. Dedicated to precision art in hair and nail design.
            </p>
            <div class="flex items-center gap-4 text-zinc-500">
              <span class="text-zinc-300">4.9 on Google</span>
              <span>·</span>
              <span>182 Reviews</span>
            </div>
          </div>
          <div>
            <p class="font-bold text-sm uppercase tracking-widest text-zinc-500 mb-6">Navigation</p>
            <div class="flex flex-col gap-4">
              <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-zinc-300 hover:text-white transition-colors">
                {{ link.label }}
              </a>
            </div>
          </div>
          <div>
            <p class="font-bold text-sm uppercase tracking-widest text-zinc-500 mb-6">Studio Info</p>
            <div class="flex flex-col gap-4 text-zinc-300">
              <p>{{ business.complete_address.street }}<br />I-8 Markaz, Islamabad</p>
              <p>Phone: {{ business.phone }}</p>
              <p>Daily: 11 AM – 8 PM</p>
            </div>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/10 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-zinc-500 text-sm">
            © {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
          </p>
          <p class="text-xs text-zinc-600">
            Photos shared by guests on Google Maps. Referrer policy: no-referrer.
          </p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
/* Custom serif font for a premium look */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'Plus Jakarta Sans', sans-serif;
}

h1, h2, h3, .font-serif {
  font-family: 'Playfair Display', serif;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
