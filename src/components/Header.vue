<script setup>
  import { Menu,User } from 'lucide-vue-next';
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
  </script>
  
  <template>
    <header class="bg-white border-b border-gray-200 fixed top-0 left-0 w-full z-40">
      <div class="full mx-auto xl:px-10 px-4 h-16 flex items-center justify-between">

        <div class="text-[#0B5AA5] lg:hidden">
          <Menu size="24" />
        </div>
  
        <!-- Left: Logo -->
        <img
          src="../assets/houzeo_logo.png"
          alt="Houzeo Logo"
          class="h-8 w-auto"
        />
  
        <!-- Center: Navigation -->
        <nav class="hidden lg:flex items-center xl:gap-6 lg:gap-2">
          <div
            v-for="item in navItems"
            :key="item.label"
            class="relative group"
          >
            <!-- Top-level nav link -->
            <a
              href="#"
              class="flex items-center gap-1 xl:text-sm text-xs font-medium text-gray-700 hover:text-[#0B5AA5] transition-colors"
            >
              {{ item.label }}
  
              <!-- Dropdown arrow -->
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
  
            <!-- Dropdown menu -->
            <div
              v-if="item.dropdown"
              class="absolute left-0 top-full mt-2 w-48 bg-white border border-gray-200 rounded-md shadow-lg opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-150 z-50"
            >
              <ul class="py-2">
                <li
                  v-for="sub in ['Option 1', 'Option 2', 'Option 3']"
                  :key="sub"
                >
                  <a
                    href="#"
                    class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-50 hover:text-[#0B5AA5]"
                  >
                    {{ sub }}
                  </a>
                </li>
              </ul>
            </div>
          </div>
        </nav>
  
        <!-- Right: Phone + CTA -->
        <div class="hidden lg:flex items-center gap-4">
          <!-- Phone -->
          <div class="text-right text-xs text-gray-600 leading-tight">
            <div class="font-medium text-gray-800">(844) 448-0110</div>
            <div class="text-gray-400">
              9am to 6pm CST, Mon–Sat
            </div>
          </div>
  
          <!-- CTA Button -->
          <a
            href="#"
            class="bg-[#0B5AA5] text-white xl:text-sm text-xs font-medium xl:px-4 xl:py-2 px-2 py-1 rounded-lg hover:bg-[#094f90] transition-colors"
          >
            Start Free Listing
          </a>
        </div>
        
        <div class="w-10 h-10 rounded-full border-1 flex justify-center items-center lg:hidden">
          <User />
        </div>

      </div>
    </header>
  </template>
  