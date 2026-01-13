<script setup>
  import { ref, computed } from "vue";
  import { ChevronLeft, ChevronRight } from "lucide-vue-next";
  
  const props = defineProps({
    images: {
      type: Array,
      required: true,
    },
  });
  
  const currentIndex = ref(0);
  const total = computed(() => props.images.length);
  
  let startX = 0;
  
  const prev = () => {
    currentIndex.value =
      currentIndex.value === 0 ? total.value - 1 : currentIndex.value - 1;
  };
  
  const next = () => {
    currentIndex.value =
      currentIndex.value === total.value - 1 ? 0 : currentIndex.value + 1;
  };
  
  const goTo = (index) => {
    currentIndex.value = index;
  };
  
  /* Mobile swipe support */
  const onTouchStart = (e) => {
    startX = e.touches[0].clientX;
  };
  
  const onTouchEnd = (e) => {
    const endX = e.changedTouches[0].clientX;
    const diff = startX - endX;
  
    if (Math.abs(diff) < 40) return;
  
    diff > 0 ? next() : prev();
  };
  </script>
  
  <template>
    <!-- group is REQUIRED for hover arrows -->
    <div
      class="relative group h-48 overflow-hidden bg-gray-100 rounded-t-[16px]"
      @touchstart="onTouchStart"
      @touchend="onTouchEnd"
    >
      <img
        :src="images[currentIndex]"
        alt="Property image"
        class="w-full h-full object-cover rounded-t-[16px]"
        loading="lazy"
      />
  
      <!-- Desktop arrows: hover only -->
      <button
        class="absolute left-2 top-1/2 -translate-y-1/2
               bg-white p-2 rounded-full shadow
               opacity-0 group-hover:opacity-100
               transition hidden md:flex"
        @click.stop="prev"
      >
        <ChevronLeft size="16" />
      </button>
  
      <button
        class="absolute right-2 top-1/2 -translate-y-1/2
               bg-white p-2 rounded-full shadow
               opacity-0 group-hover:opacity-100
               transition hidden md:flex"
        @click.stop="next"
      >
        <ChevronRight size="16" />
      </button>
  
      <!-- Dots -->
      <div class="absolute bottom-3 left-1/2 -translate-x-1/2 flex gap-1">
        <button
          v-for="(_, index) in images"
          :key="index"
          @click.stop="goTo(index)"
          class="w-2 h-2 rounded-full"
          :class="index === currentIndex ? 'bg-white' : 'bg-white/50'"
        />
      </div>
    </div>
  </template>
  