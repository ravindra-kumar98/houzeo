<script setup>
    import { Heart,Eye } from "lucide-vue-next";
    import ImageSlider from "./ImageSlider.vue";
    
    defineProps({
      id: Number,
      images: Array,
      price: String,
      beds: Number,
      baths: Number,
      sqft: Number,
      daysOnHouzeo: String,
      type: String,
      views: String,
      address: String,
      mlsInfo: String,
      isActive: Boolean,
    });
    
    const emit = defineEmits(["select"]);
    </script>
    
    
    
    <template>
        <article
          class="bg-white rounded-lg !border-1 shadow-md !border-gray-300 transition cursor-pointer"
          :class="
            isActive
              ? 'shadow-lg'
              : 'hover:shadow-md'
          "
          @click="emit('select')"
        >
          <div class="relative rounded-t-lg">
            <ImageSlider :images="images" />
      
            <span class="absolute top-3 left-3 bg-white text-xs px-2 py-1 rounded-full">
              {{ daysOnHouzeo }} days on Houzeo
            </span>
      
            <button
              class="absolute top-3 right-3 text-white p-2 rounded-full hover:animate-pulse cursor-pointer"
              @click.stop
            >
              <Heart size="24" class='fill-[#222222B2]' />
            </button>
          </div>
      
          <div class="p-4 space-y-2">
            <div class="text-xs text-gray-600 flex justify-between items-center">
              <span class="border-1 border-gray-400 px-2 py-1 rounded-full leading-none"><span class="bg-green-500 w-2 h-2 me-1 rounded-full inline-block"></span>{{ type }}</span>
              <span class="inline-block leading-none"><span class="inline-block relative top-1"><Eye size="16" /></span> {{ views }}</span>
            </div>
      
            <div class="flex justify-between flex-wrap">
              <span class="text-lg font-semibold text-[#0B5AA5]">{{ price }}</span>
              <span class="text-sm"><span class="text-[#0B5AA5] font-semibold">{{ beds }}</span> Beds</span>
              <span class="text-sm"><span class="text-[#0B5AA5] font-semibold">{{ baths }}</span> Baths</span>
              <span class="text-sm"><span class="text-[#0B5AA5] font-semibold">{{ sqft }}</span> sqft</span>
            </div>
      
            
      
            <div class="text-sm font-medium">{{ address }}</div>
            <div class="text-xs text-gray-500">{{ mlsInfo }}</div>
          </div>
        </article>
      </template>
      
      
    