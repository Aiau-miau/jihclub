<template>
  <div id="app" class="min-h-screen bg-gradient-to-br from-gray-50 via-blue-50/30 to-purple-50/20 relative">
    <nav v-if="isAuthenticated" :class="[
      'glass-nav px-6 py-3 flex justify-between items-center z-30 transition-glass',
      route.path === '/' 
        ? 'absolute top-6 left-1/2 transform -translate-x-1/2 w-[calc(100%-2rem)] max-w-7xl backdrop-blur-[20px] bg-white/50 border border-white/40' 
        : 'mt-6 mx-auto max-w-7xl w-[calc(100%-2rem)] backdrop-blur-[20px] bg-white/50 border border-white/40 sticky top-6'
    ]">
      <!-- Logo Section - Left -->
      <router-link to="/" class="flex items-center hover:opacity-80 transition-opacity">
        <JIHCLogo :is-home="route.path === '/'" />
      </router-link>
      
      <!-- Navigation Links - Centered -->
      <div class="hidden md:flex items-center space-x-1 absolute left-1/2 transform -translate-x-1/2">
        <router-link 
          to="/events" 
          :class="[
            'px-4 py-2 text-sm font-medium rounded-xl transition-glass relative flex items-center',
            route.path === '/' 
              ? 'text-gray-900 hover:bg-gray-100/50' 
              : 'text-gray-900 hover:bg-white/50'
          ]"
        >
          <span>All Events</span>
          <svg v-if="route.path === '/events'" class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
          </svg>
        </router-link>
        <router-link 
          to="/calendar" 
          :class="[
            'px-4 py-2 text-sm font-medium rounded-xl transition-glass relative flex items-center',
            route.path === '/' 
              ? 'text-gray-900 hover:bg-gray-100/50' 
              : 'text-gray-900 hover:bg-white/50'
          ]"
        >
          <span>Calendar</span>
          <svg v-if="route.path === '/calendar'" class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
          </svg>
        </router-link>
        <router-link 
          v-if="user?.role !== 'admin'"
          to="/my-requests" 
          :class="[
            'px-4 py-2 text-sm font-medium rounded-xl transition-glass relative flex items-center',
            route.path === '/' 
              ? 'text-gray-900 hover:bg-gray-100/50' 
              : 'text-gray-900 hover:bg-white/50'
          ]"
        >
          <span>My Requests</span>
          <svg v-if="route.path === '/my-requests'" class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
          </svg>
        </router-link>
        <router-link 
          v-if="user?.role === 'admin'"
          to="/admin" 
          :class="[
            'px-4 py-2 text-sm font-medium rounded-xl transition-glass relative flex items-center',
            route.path === '/' 
              ? 'text-gray-900 hover:bg-gray-100/50' 
              : 'text-gray-900 hover:bg-white/50'
          ]"
        >
          <span>Admin Panel</span>
          <svg v-if="route.path === '/admin'" class="w-4 h-4 ml-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
          </svg>
        </router-link>
      </div>
      
      <!-- Right Side: User Section & Burger Menu -->
      <div class="flex items-center space-x-3">
        <!-- Desktop User Section -->
        <router-link 
          to="/profile" 
          class="hidden md:flex items-center space-x-2 hover:opacity-80 transition-opacity cursor-pointer"
        >
          <div :class="[
            'w-8 h-8 backdrop-blur-[20px] rounded-full flex items-center justify-center text-sm font-semibold border overflow-hidden transition-glass',
            route.path === '/' 
              ? 'bg-white/80 text-gray-900 border-gray-300/40' 
              : 'bg-white/60 text-gray-900 border-white/50'
          ]">
            <img 
              v-if="user?.photo_url" 
              :src="user.photo_url" 
              :alt="user?.full_name"
              class="w-full h-full object-cover"
            />
            <span v-else>
              {{ user?.full_name?.charAt(0)?.toUpperCase() || 'U' }}
            </span>
          </div>
          <span :class="[
            'text-sm font-medium hidden lg:inline',
            route.path === '/' ? 'text-gray-900' : 'text-gray-900'
          ]">
            {{ user?.full_name }}
          </span>
        </router-link>
        <button 
          @click="logout" 
          :class="[
            'hidden md:block px-4 py-2 text-sm font-medium backdrop-blur-[20px] rounded-xl transition-glass',
            route.path === '/' 
              ? 'text-gray-900 bg-white/80 border border-gray-300/40 hover:bg-white/90' 
              : 'text-gray-900 bg-white/50 border border-white/40 hover:bg-white/70'
          ]"
        >
          Logout
        </button>
        
        <!-- Mobile Burger Menu Button -->
        <button 
          @click="toggleMobileMenu"
          :class="[
            'md:hidden p-2 rounded-lg transition-glass',
            route.path === '/' 
              ? 'text-gray-900 hover:bg-gray-100/50' 
              : 'text-gray-900 hover:bg-white/50'
          ]"
          aria-label="Toggle menu"
        >
          <svg v-if="!mobileMenuOpen" class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg v-else class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </nav>

    <!-- Mobile Menu Overlay -->
    <div 
      v-if="mobileMenuOpen && isAuthenticated"
      class="fixed inset-0 z-40 md:hidden"
      @click="closeMobileMenu"
    >
      <!-- Backdrop -->
      <div class="absolute inset-0 bg-black/20 backdrop-blur-sm"></div>
      
      <!-- Mobile Menu Panel -->
      <div 
        class="absolute top-0 right-0 h-full w-64 bg-white/95 backdrop-blur-[20px] border-l border-white/40 shadow-xl overflow-y-auto"
        @click.stop
      >
        <div class="p-4">
          <!-- User Profile Section -->
          <div class="mb-6 pb-6 border-b border-gray-200">
            <router-link 
              to="/profile" 
              @click="closeMobileMenu"
              class="flex items-center space-x-3 hover:opacity-80 transition-opacity"
            >
              <div class="w-12 h-12 backdrop-blur-[20px] rounded-full flex items-center justify-center text-lg font-semibold border border-gray-300/40 bg-white/80 text-gray-900 overflow-hidden">
                <img 
                  v-if="user?.photo_url" 
                  :src="user.photo_url" 
                  :alt="user?.full_name"
                  class="w-full h-full object-cover"
                />
                <span v-else>
                  {{ user?.full_name?.charAt(0)?.toUpperCase() || 'U' }}
                </span>
              </div>
              <div>
                <p class="text-sm font-semibold text-gray-900">{{ user?.full_name }}</p>
                <p class="text-xs text-gray-600">View Profile</p>
              </div>
            </router-link>
          </div>

          <!-- Navigation Links -->
          <nav class="space-y-2">
            <router-link 
              to="/events" 
              @click="closeMobileMenu"
              :class="[
                'block px-4 py-3 text-base font-medium rounded-xl transition-glass',
                route.path === '/events'
                  ? 'bg-blue-500/20 text-blue-700 border border-blue-400/40'
                  : 'text-gray-900 hover:bg-gray-100/50'
              ]"
            >
              All Events
            </router-link>
            <router-link 
              to="/calendar" 
              @click="closeMobileMenu"
              :class="[
                'block px-4 py-3 text-base font-medium rounded-xl transition-glass',
                route.path === '/calendar'
                  ? 'bg-blue-500/20 text-blue-700 border border-blue-400/40'
                  : 'text-gray-900 hover:bg-gray-100/50'
              ]"
            >
              Calendar
            </router-link>
            <router-link 
              v-if="user?.role !== 'admin'"
              to="/my-requests" 
              @click="closeMobileMenu"
              :class="[
                'block px-4 py-3 text-base font-medium rounded-xl transition-glass',
                route.path === '/my-requests'
                  ? 'bg-blue-500/20 text-blue-700 border border-blue-400/40'
                  : 'text-gray-900 hover:bg-gray-100/50'
              ]"
            >
              My Requests
            </router-link>
            <router-link 
              v-if="user?.role === 'admin'"
              to="/admin" 
              @click="closeMobileMenu"
              :class="[
                'block px-4 py-3 text-base font-medium rounded-xl transition-glass',
                route.path === '/admin'
                  ? 'bg-blue-500/20 text-blue-700 border border-blue-400/40'
                  : 'text-gray-900 hover:bg-gray-100/50'
              ]"
            >
              Admin Panel
            </router-link>
          </nav>

          <!-- Logout Button -->
          <div class="mt-6 pt-6 border-t border-gray-200">
            <button 
              @click="logout"
              class="w-full px-4 py-3 text-base font-medium text-gray-900 bg-white/80 border border-gray-300/40 rounded-xl hover:bg-gray-100/50 transition-glass"
            >
              Logout
            </button>
          </div>
        </div>
      </div>
    </div>
    <div class="flex flex-col min-h-screen">
      <div class="flex-grow">
        <router-view />
      </div>
      <Footer />
    </div>
  </div>
</template>

<script>
import { computed, ref } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useAuthStore } from './stores/auth'
import JIHCLogo from './components/JIHCLogo.vue'
import Footer from './components/Footer.vue'

export default {
  name: 'App',
  components: {
    JIHCLogo,
    Footer
  },
  setup() {
    const router = useRouter()
    const route = useRoute()
    const authStore = useAuthStore()
    const mobileMenuOpen = ref(false)

    const isAuthenticated = computed(() => authStore.isAuthenticated)
    const user = computed(() => authStore.user)

    const toggleMobileMenu = () => {
      mobileMenuOpen.value = !mobileMenuOpen.value
    }

    const closeMobileMenu = () => {
      mobileMenuOpen.value = false
    }

    const logout = () => {
      const wasAdmin = user.value?.role === 'admin'
      authStore.logout()
      mobileMenuOpen.value = false
      router.push(wasAdmin ? '/admin/login' : '/login')
    }

    // Close mobile menu when route changes
    router.afterEach(() => {
      mobileMenuOpen.value = false
    })

    return {
      isAuthenticated,
      user,
      logout,
      route,
      mobileMenuOpen,
      toggleMobileMenu,
      closeMobileMenu
    }
  }
}
</script>

