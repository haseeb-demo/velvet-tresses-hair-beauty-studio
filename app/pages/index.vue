<script setup lang="ts">
import { computed } from 'vue'

const business = {
  title: "Velvet Tresses Hair & Beauty Studio",
  category: "Beauty salon",
  address: "zaki centre, I-8 Markaz I 8 Markaz I-8, Islamabad, Pakistan",
  phone: "+92 335 0009820",
  review_count: 182,
  review_rating: 4.9,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdT3bBgDwhPeO23cJpdleQIgf0j_lywScIDIZoARSlFNyGSfBWSNVlOvT-3nt8B7FUZhqWZ2vKs9vlxwn-IFOMCfdwfuQ1EgkqXl9RdUY8i1eAt6mYW4Rsq5-oKl8Epb4PNFvUN_RQ75dB3=w408-h725-k-no",
  open_hours: {
    "Monday": ["11 AM–8 PM"],
    "Tuesday": ["11 AM–8 PM"],
    "Wednesday": ["11 AM–8 PM"],
    "Thursday": ["11 AM–8 PM"],
    "Friday": ["11 AM–8 PM"],
    "Saturday": ["11 AM–8 PM"],
    "Sunday": ["11 AM–8 PM"]
  },
  user_reviews: [
    {
      "Name": "Sidra Ali",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUVUi_gjQ7s0g2Xa5oz8DkoMeEwAk2QYS6Ib8wY88qzlq647211=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "I had such a wonderful experience at this salon! I got a manicure and nail art done by Meerub, and she did an absolutely amazing job. She was incredibly professional, patient, and paid attention to every little detail. My nails turned out even better than I had imagined—clean, elegant, and beautifully designed.",
      "When": "4 months ago"
    },
    {
      "Name": "Alishbah Naz",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVUVkg00SXuFlMBZrEMgGKIBzD9POx2PPjXNG6CXNVILqw4Ahyg=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Had the the amazing hair cut experience once again with Ms. Laila! She's an artist and really amazing and what she does. I'll always choose her for my hair. Thank You!",
      "When": "3 months ago"
    },
    {
      "Name": "saniiya raza",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUy-U0uOmF5wcSOz-SpRh4aT_2vfRORvPAvT4FK1YJ8yE7vABi0=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Had an amazing haircut experience with Miss Laiba! 💇‍♀️✨ She did a fantastic job with both my haircut and my cousin’s. Her skills, attention to detail, and professionalism are truly commendable. Definitely coming back! 🌸",
      "When": "2 weeks ago"
    }
  ],
  location: {
    lat: 33.667209,
    lng: 73.0736489,
    cid: "2128064472473346810"
  }
}

// SEO
useSeoMeta({
  title: `${business.title} | Premium Beauty Salon in Islamabad`,
  description: `Experience luxury hair and beauty treatments at ${business.title}. Islamabad's top-rated salon for haircuts, nail art, and professional beauty care.`,
  ogTitle: business.title,
  ogDescription: `Book your transformation at Islamabad's premier beauty studio. Professional hair styling, manicures, and personalized beauty services.`,
  ogImage: business.thumbnail
})

// MANDATORY OG IMAGE CALL
defineOgImage('BusinessInfo.takumi', {}, {
  key: 'og',
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800
})

const services = [
  { title: 'Hair Design', description: 'Expert haircuts, styling, and treatments led by artists like Ms. Laila and Miss Laiba.', icon: 'i-lucide-scissors' },
  { title: 'Nail Artistry', description: 'Precision manicures and creative nail art designed by specialists like Meerub.', icon: 'i-lucide-sparkles' },
  { title: 'Beauty Studio', description: 'A welcoming environment for comprehensive beauty treatments and professional care.', icon: 'i-lucide-heart' },
  { title: 'Personalized Care', description: 'A staff committed to patient, detailed, and professional service tailored to your style.', icon: 'i-lucide-user-check' }
]

const mapsLink = computed(() => `https://www.google.com/maps/search/?api=1&query=${business.location.lat},${business.location.lng}&query_place_id=${business.location.cid}`)

const currentDay = computed(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  return days[new Date().getDay()]
})
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-gray-100">
      <UContainer>
        <div class="flex h-20 items-center justify-between">
          <div class="flex items-center gap-2">
            <span class="text-2xl font-serif font-bold tracking-tight text-rose-600">Velvet Tresses</span>
          </div>
          
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-rose-600 transition-colors">About</a>
            <a href="#services" class="hover:text-rose-600 transition-colors">Services</a>
            <a href="#reviews" class="hover:text-rose-600 transition-colors">Reviews</a>
            <a href="#location" class="hover:text-rose-600 transition-colors">Find Us</a>
          </nav>

          <div class="flex items-center gap-4">
            <UButton
              :to="`tel:${business.phone.replace(/\s+/g, '')}`"
              color="rose"
              size="lg"
              class="hidden sm:flex font-semibold shadow-sm"
            >
              Book Now
            </UButton>
            
            <UPopover class="md:hidden">
              <UButton icon="i-lucide-menu" color="gray" variant="ghost" />
              <template #content>
                <div class="p-4 w-48 flex flex-col gap-4">
                  <a href="#about" class="text-sm font-medium">About</a>
                  <a href="#services" class="text-sm font-medium">Services</a>
                  <a href="#reviews" class="text-sm font-medium">Reviews</a>
                  <a href="#location" class="text-sm font-medium">Find Us</a>
                  <UButton :to="`tel:${business.phone.replace(/\s+/g, '')}`" color="rose" block>Call Studio</UButton>
                </div>
              </template>
            </UPopover>
          </div>
        </div>
      </UContainer>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative py-16 lg:py-24 overflow-hidden">
        <UContainer>
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="order-2 lg:order-1">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-sm font-medium mb-6">
                <UIcon name="i-lucide-star" class="w-4 h-4 fill-current" />
                <span>{{ business.review_rating }} Rated Studio in Islamabad</span>
              </div>
              <h1 class="text-5xl lg:text-7xl font-serif font-bold leading-[1.1] mb-6 text-gray-900">
                Elegance in Every <span class="text-rose-600">Thread</span>
              </h1>
              <p class="text-xl text-gray-600 leading-relaxed mb-8 max-w-xl">
                Velvet Tresses Hair & Beauty Studio offers a premium experience where artistry meets relaxation. From precision cuts to elegant nail art, our expert team brings your vision to life.
              </p>
              <div class="flex flex-wrap gap-4">
                <UButton
                  size="xl"
                  color="rose"
                  class="px-8 py-4 text-lg font-bold shadow-lg shadow-rose-200/50"
                  :to="`tel:${business.phone.replace(/\s+/g, '')}`"
                >
                  Call to Schedule
                </UButton>
                <UButton
                  size="xl"
                  color="gray"
                  variant="outline"
                  class="px-8 py-4 text-lg font-bold"
                  href="#services"
                >
                  View Services
                </UButton>
              </div>
            </div>
            <div class="order-1 lg:order-2 relative">
              <div class="aspect-[4/5] rounded-2xl overflow-hidden shadow-2xl relative z-10 bg-gray-100">
                <img 
                  :src="business.thumbnail" 
                  alt="Velvet Tresses Studio" 
                  class="w-full h-full object-cover"
                />
              </div>
              <!-- Decorative elements -->
              <div class="absolute -top-6 -right-6 w-32 h-32 bg-rose-100 rounded-full blur-3xl opacity-60"></div>
              <div class="absolute -bottom-10 -left-10 w-64 h-64 bg-rose-50 rounded-full blur-3xl opacity-80"></div>
            </div>
          </div>
        </UContainer>
      </section>

      <!-- Stats Bar -->
      <section class="bg-gray-50 py-10 border-y border-gray-100">
        <UContainer>
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 text-center">
            <div>
              <div class="text-3xl font-bold text-gray-900">{{ business.review_rating }}</div>
              <div class="text-sm text-gray-500 font-medium">Google Rating</div>
            </div>
            <div>
              <div class="text-3xl font-bold text-gray-900">{{ business.review_count }}+</div>
              <div class="text-sm text-gray-500 font-medium">Happy Clients</div>
            </div>
            <div>
              <div class="text-3xl font-bold text-gray-900">Islamabad</div>
              <div class="text-sm text-gray-500 font-medium">Location</div>
            </div>
            <div>
              <div class="text-3xl font-bold text-gray-900">7 Days</div>
              <div class="text-sm text-gray-500 font-medium">Service Weekly</div>
            </div>
          </div>
        </UContainer>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24">
        <UContainer>
          <div class="max-w-3xl mx-auto text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-serif font-bold mb-6">Experience the Velvet Touch</h2>
            <p class="text-lg text-gray-600 leading-relaxed">
              Located in the heart of I-8 Markaz, Islamabad, Velvet Tresses is more than just a salon—it's a sanctuary for those who value detail, professionalism, and elegance. Our team of specialists is dedicated to providing an experience that leaves you feeling refreshed and confident.
            </p>
          </div>
          
          <div class="grid md:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="p-6 rounded-xl border border-gray-100 hover:border-rose-200 transition-colors">
                <h3 class="text-xl font-bold mb-2">Pristine Environment</h3>
                <p class="text-gray-600">A clean, comfortable, and welcoming studio designed for your complete relaxation during every treatment.</p>
              </div>
              <div class="p-6 rounded-xl border border-gray-100 hover:border-rose-200 transition-colors">
                <h3 class="text-xl font-bold mb-2">Professional Staff</h3>
                <p class="text-gray-600">Highly skilled stylists and nail artists who listen carefully to your preferences and provide personalized care.</p>
              </div>
              <div class="p-6 rounded-xl border border-gray-100 hover:border-rose-200 transition-colors">
                <h3 class="text-xl font-bold mb-2">Quality Products</h3>
                <p class="text-gray-600">We use only premium products to ensure lasting results and the health of your hair and nails.</p>
              </div>
            </div>
            <div class="rounded-2xl overflow-hidden aspect-video shadow-xl bg-gray-100">
              <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLdXKmrlIr8elxpojcFiZE2Durtt1R2ALbJyI6ft4kTR_CS3ksTxLubH9BzVRVSj06z6yGmW6-CODVURJFUGNAU9M9e6eSjIZWaeR0P9Wj2h8TkDVDm7C8G41rLYIYnrDVAS2ORMXmLCA6ij=k-no" alt="Manicure detail" class="w-full h-full object-cover" />
            </div>
          </div>
        </UContainer>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-gray-50">
        <UContainer>
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl md:text-4xl font-serif font-bold mb-4">Our Services</h2>
              <p class="text-gray-600">Tailored beauty solutions provided by our team of dedicated professionals.</p>
            </div>
            <UButton
              variant="outline"
              color="rose"
              size="lg"
              class="font-bold"
              :to="`tel:${business.phone.replace(/\s+/g, '')}`"
            >
              Inquire About Pricing
            </UButton>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <UCard v-for="service in services" :key="service.title" class="hover:shadow-lg transition-shadow border-none">
              <div class="p-2">
                <div class="w-12 h-12 rounded-lg bg-rose-50 flex items-center justify-center text-rose-600 mb-6">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <h3 class="text-xl font-bold mb-3">{{ service.title }}</h3>
                <p class="text-sm text-gray-600 leading-relaxed">{{ service.description }}</p>
              </div>
            </UCard>
          </div>
        </UContainer>
      </section>

      <!-- Testimonials -->
      <section id="reviews" class="py-24 overflow-hidden">
        <UContainer>
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-serif font-bold mb-4">What Our Clients Say</h2>
            <div class="flex items-center justify-center gap-1 text-rose-500 mb-2">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
            </div>
            <p class="text-gray-600 font-medium">{{ business.review_rating }} Rating based on {{ business.review_count }} Reviews</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <UCard v-for="review in business.user_reviews" :key="review.Name" class="h-full border-gray-100">
              <div class="flex flex-col h-full space-y-4">
                <div class="flex items-center gap-4">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-gray-100" />
                  <div>
                    <h4 class="font-bold text-gray-900">{{ review.Name }}</h4>
                    <p class="text-xs text-gray-400">{{ review.When }}</p>
                  </div>
                </div>
                <div class="flex gap-0.5 text-rose-400">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <p class="text-gray-600 text-sm leading-relaxed italic overflow-hidden line-clamp-6">
                  "{{ review.Description }}"
                </p>
              </div>
            </UCard>
          </div>
        </UContainer>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="py-24 bg-gray-50">
        <UContainer>
          <div class="grid lg:grid-cols-2 gap-12">
            <div>
              <h2 class="text-3xl font-serif font-bold mb-8">Visit Us</h2>
              <div class="space-y-8">
                <div class="flex gap-4">
                  <div class="w-12 h-12 rounded-full bg-white shadow-sm flex items-center justify-center shrink-0 border border-gray-100">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-rose-600" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900 mb-1 text-lg">Our Location</h3>
                    <p class="text-gray-600 max-w-sm">{{ business.address }}</p>
                    <UButton
                      :href="mapsLink"
                      target="_blank"
                      variant="link"
                      color="rose"
                      class="p-0 mt-2 font-bold"
                    >
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="w-12 h-12 rounded-full bg-white shadow-sm flex items-center justify-center shrink-0 border border-gray-100">
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-rose-600" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900 mb-1 text-lg">Call Us</h3>
                    <p class="text-gray-600">{{ business.phone }}</p>
                    <p class="text-xs text-gray-400 mt-1">Recommended for bookings</p>
                  </div>
                </div>

                <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-sm">
                  <h3 class="font-bold text-gray-900 mb-4 text-lg">Opening Hours</h3>
                  <div class="space-y-3">
                    <div 
                      v-for="(hours, day) in business.open_hours" 
                      :key="day"
                      class="flex justify-between text-sm py-1 border-b border-gray-50 last:border-0"
                      :class="day === currentDay ? 'text-rose-600 font-bold' : 'text-gray-600'"
                    >
                      <span>{{ day }}</span>
                      <span>{{ hours[0] }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="relative h-[400px] lg:h-full rounded-2xl overflow-hidden shadow-inner bg-gray-200 border border-gray-100">
              <!-- Map Placeholder with actual coordinates -->
              <iframe
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_KEY&q=${business.location.lat},${business.location.lng}`"
                allowfullscreen
                class="grayscale hover:grayscale-0 transition-all duration-500 opacity-80"
              ></iframe>
              <div class="absolute inset-0 bg-gray-900/5 pointer-events-none"></div>
              <div class="absolute bottom-6 left-6 right-6 p-4 bg-white/95 backdrop-blur-sm rounded-xl shadow-lg border border-gray-100 flex items-center justify-between">
                <div>
                  <p class="text-xs font-bold text-rose-600 uppercase tracking-widest mb-1">Islamabad Studio</p>
                  <p class="text-sm font-medium text-gray-900">Zaki Centre, I-8 Markaz</p>
                </div>
                <UButton :href="mapsLink" target="_blank" color="rose" icon="i-lucide-external-link" square size="sm" />
              </div>
            </div>
          </div>
        </UContainer>
      </section>

      <!-- Final CTA -->
      <section class="py-24">
        <UContainer>
          <div class="bg-rose-600 rounded-[2.5rem] py-16 px-8 text-center relative overflow-hidden shadow-xl">
            <div class="relative z-10 max-w-2xl mx-auto">
              <h2 class="text-3xl md:text-5xl font-serif font-bold text-white mb-6">Ready for Your New Look?</h2>
              <p class="text-rose-100 text-lg mb-10 opacity-90">
                Join our community of happy clients and experience the best hair and beauty treatments in Islamabad.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center">
                <UButton
                  size="xl"
                  color="white"
                  class="px-10 py-4 font-bold text-rose-600 bg-white hover:bg-rose-50"
                  :to="`tel:${business.phone.replace(/\s+/g, '')}`"
                >
                  Call Now: {{ business.phone }}
                </UButton>
              </div>
            </div>
            <!-- Abstract background shape -->
            <div class="absolute -top-24 -left-24 w-64 h-64 bg-rose-500 rounded-full opacity-50 blur-3xl"></div>
            <div class="absolute -bottom-24 -right-24 w-64 h-64 bg-rose-700 rounded-full opacity-50 blur-3xl"></div>
          </div>
        </UContainer>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-20 pb-10">
      <UContainer>
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2">
            <div class="text-2xl font-serif font-bold text-rose-500 mb-6">Velvet Tresses</div>
            <p class="text-gray-400 max-w-sm mb-6 leading-relaxed">
              Premium hair and beauty studio in Islamabad, dedicated to delivering artistic excellence and professional beauty care.
            </p>
            <div class="flex gap-4">
              <UButton icon="i-lucide-instagram" color="gray" variant="ghost" class="text-gray-400 hover:text-white" />
              <UButton icon="i-lucide-facebook" color="gray" variant="ghost" class="text-gray-400 hover:text-white" />
            </div>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 text-white uppercase text-xs tracking-[0.2em]">Contact</h4>
            <ul class="space-y-4 text-sm text-gray-400">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-rose-500 mt-0.5" />
                <span>{{ business.address }}</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="w-5 h-5 text-rose-500" />
                <span>{{ business.phone }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-white uppercase text-xs tracking-[0.2em]">Hours</h4>
            <ul class="space-y-2 text-sm text-gray-400">
              <li v-for="(hours, day) in business.open_hours" :key="day" class="flex justify-between">
                <span>{{ day }}</span>
                <span>{{ hours[0] }}</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="border-t border-gray-800 pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-gray-500 uppercase tracking-widest font-medium">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All Rights Reserved.</p>
          <div class="flex gap-8">
            <a href="#" class="hover:text-white transition-colors">Privacy</a>
            <a href="#" class="hover:text-white transition-colors">Terms</a>
          </div>
        </div>
      </UContainer>
    </footer>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.font-serif {
  font-family: 'Playfair Display', Georgia, serif;
}
</style>
