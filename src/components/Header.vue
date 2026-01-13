<script setup>
  import { ref } from "vue";
  import { Menu, X, ChevronDown, User } from "lucide-vue-next";
  
  const isMobileMenuOpen = ref(false);
  const openDropdown = ref(null);
  
  const navItems = [
    { label: "Product", dropdown: true },
    { label: "How Houzeo Works", dropdown: false },
    { label: "Reviews", dropdown: false },
    { label: "Buy", dropdown: true },
    { label: "Sell", dropdown: true },
    { label: "Pricing", dropdown: false },
    { label: "Resources", dropdown: true },
    { label: "Sign In", dropdown: false },
  ];
  
  const toggleDropdown = (label) => {
    openDropdown.value = openDropdown.value === label ? null : label;
  };
  </script>
  
  <template>
    <header class="bg-white border-b border-gray-200 fixed top-0 left-0 w-full z-40">
      <div class="mx-auto xl:px-10 px-4 h-16 flex items-center justify-between">
  
        <!-- Mobile: Menu Icon -->
        <button
          class="text-[#0B5AA5] lg:hidden"
          @click="isMobileMenuOpen = true"
        >
          <Menu size="24" />
        </button>
  
        <!-- Logo -->
        <img
          src="../assets/houzeo_logo.png"
          alt="Houzeo Logo"
          class="h-8 w-auto"
        />
  
        <div class="lg:flex-1 lg:flex lg:justify-end lg:items-center hidden">
          <!-- Desktop Navigation -->
        <nav class="lg:flex items-center xl:gap-6 lg:gap-2 xl:me-5 me-3">
          <div
            v-for="item in navItems"
            :key="item.label"
            class="relative group"
          >
            <a
              href="#"
              class="flex items-center gap-1 xl:text-sm text-xs font-medium
                     text-gray-700 hover:text-[#0B5AA5] transition-colors"
            >
              {{ item.label }}
  
              <svg
                v-if="item.dropdown"
                class="w-4 h-4 transition-transform group-hover:rotate-180"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  d="M19 9l-7 7-7-7"
                />
              </svg>
            </a>
  
            <!-- Desktop Dropdown -->
            <div
              v-if="item.dropdown"
              class="absolute left-0 top-full mt-2 w-48 bg-white
                     border border-gray-200 rounded-md shadow-lg
                     opacity-0 invisible group-hover:opacity-100
                     group-hover:visible transition-all duration-150 z-[99]"
            >
              <ul class="py-2">
                <li v-for="sub in ['Option 1', 'Option 2', 'Option 3']" :key="sub">
                  <a
                    href="#"
                    class="block px-4 py-2 text-sm text-gray-700
                           hover:bg-gray-50 hover:text-[#0B5AA5]"
                  >
                    {{ sub }}
                  </a>
                </li>
              </ul>
            </div>
          </div>
        </nav>
  
        <!-- Desktop Right Section -->
        <div class="hidden lg:flex items-center gap-4">
          <div class="text-right text-xs text-gray-600 leading-tight xl:me-3">
            <div class="font-medium text-gray-800">(844) 448-0110</div>
            <div class="text-gray-400">
              9am to 6pm CST, Mon–Sat
            </div>
          </div>
  
          <a
            href="#"
            class="bg-[#0B5AA5] text-white xl:text-sm text-xs font-medium
                   xl:px-4 xl:py-2 px-3 py-2 rounded-lg
                   hover:bg-[#094f90] transition-colors"
          >
            Start Free Listing
          </a>
        </div>
        </div>
  
        <!-- Mobile User Icon -->
        <div
          class="w-10 h-10 rounded-full border flex items-center justify-center lg:hidden"
        >
          <User size="18" />
        </div>
      </div>
    </header>
  
    <!-- Mobile Overlay -->
    <div
      v-if="isMobileMenuOpen"
      class="fixed inset-0 bg-black/40 z-40 lg:hidden"
      @click="isMobileMenuOpen = false"
    ></div>
  
    <!-- Mobile Menu -->
    <div
      v-if="isMobileMenuOpen"
      class="fixed top-0 left-0 w-4/5 max-w-sm h-full bg-white z-50
             shadow-lg p-4 overflow-y-auto lg:hidden"
    >
      <!-- Mobile Header -->
      <div class="flex items-center justify-between mb-4">
        <img
          src="../assets/houzeo_logo.png"
          alt="Houzeo Logo"
          class="h-8"
        />
        <button @click="isMobileMenuOpen = false">
          <X size="24" />
        </button>
      </div>
  
      <!-- Mobile Nav -->
      <ul class="space-y-3">
        <li
          v-for="item in navItems"
          :key="item.label"
          class="border-b border-gray-100 pb-2"
        >
          <!-- No dropdown -->
          <a
            v-if="!item.dropdown"
            href="#"
            class="block text-gray-800 font-medium py-2"
            @click="isMobileMenuOpen = false"
          >
            {{ item.label }}
          </a>
  
          <!-- Dropdown -->
          <div v-else>
            <button
              class="w-full flex items-center justify-between text-gray-800
                     font-medium py-2"
              @click="toggleDropdown(item.label)"
            >
              {{ item.label }}
              <ChevronDown
                size="18"
                class="transition-transform"
                :class="openDropdown === item.label ? 'rotate-180' : ''"
              />
            </button>
  
            <div
              v-if="openDropdown === item.label"
              class="pl-4 pb-2 space-y-1 text-sm text-gray-600"
            >
              <a href="#" class="block py-1">Option 1</a>
              <a href="#" class="block py-1">Option 2</a>
              <a href="#" class="block py-1">Option 3</a>
            </div>
          </div>
        </li>
      </ul>
  
      <!-- Mobile CTA -->
      <div class="mt-6">
        <a
          href="#"
          class="block w-full text-center bg-[#0B5AA5]
                 text-white py-3 rounded-lg font-medium"
        >
          Start Free Listing
        </a>
      </div>
    </div>
  </template>
  