<script setup>
import { ref } from "vue";
import { Map } from 'lucide-vue-next';
import Header from "../components/Header.vue";
import FilterBar from "../components/FilterBar.vue";
import MapView from "../components/MapView.vue";
import PropertyCard from "../components/PropertyCard.vue";

const activePropertyId = ref(null);

const isOpen = ref(false);
const selectedSort = ref("New Listing");

const options = [
    "New Listing",
    "Price (Low to High)",
    "Price (High to Low)",
];

const properties = [
    {
        id: 1,
        images: [
            "https://dtpwvruv8ddnl.cloudfront.net/idx/media/81/HEAMHMS50902812/1_693b095549b442305d6ee8b0_46a62c54d5_dim_640X450.webp",
            "https://dtpwvruv8ddnl.cloudfront.net/idx/media/81/HEAMHMS50902812/68_693b095549b442305d6ee8f4_a7be5e3bda_dim_640X450.webp",
            "https://dtpwvruv8ddnl.cloudfront.net/idx/media/81/HEAMHMS50902812/1_693b095549b442305d6ee8b1_9c0308db89_dim_640X450.webp",
        ],
        lat: 30.2672,
        lng: -97.7431,
        price: "$823,485",
        beds: 4,
        baths: 3,
        sqft: 998,
        daysOnHouzeo: "6",
        type: "House For Sale",
        views: "2.3K",
        address: "11441 S Congress Ave, Austin, TX 78745",
        mlsInfo: "Keller Williams Realty Partners Inc.",
    },
    {
        id: 2,
        images: [
            "https://dtpwvruv8ddnl.cloudfront.net/idx/media/101/ONKMKEY422403733/1_691294e5b1fde8416ad1d050_7141f390c1_dim_640X450.webp",
            "https://dtpwvruv8ddnl.cloudfront.net/idx/media/101/ONKMKEY422403733/31_691294e5b1fde8416ad1d06f_8f4995f969_dim_640X450.webp",
            "https://dtpwvruv8ddnl.cloudfront.net/idx/media/101/ONKMKEY422403733/1_691294e5b1fde8416ad1d051_b3f2cad8df_dim_640X450.webp",
        ],
        lat: 36.1699,
        lng: -115.1398,
        price: "$2,799,000",
        beds: 3,
        baths: 2,
        sqft: 820,
        daysOnHouzeo: "10",
        type: "Condo For Sale",
        views: "1.8K",
        address: "3720 S Las Vegas Blvd, Las Vegas, NV 89158",
        mlsInfo: "Corcoran",
    },
    {
        id: 3,
        images: [
            "https://dtpwvruv8ddnl.cloudfront.net/idx/media/81/HEAMHMS50902812/1_693b095549b442305d6ee8b0_46a62c54d5_dim_640X450.webp",
        ],
        lat: 34.0522,
        lng: -118.2437,
        price: "$1,245,000",
        beds: 3,
        baths: 2,
        sqft: 910,
        daysOnHouzeo: "4",
        type: "House For Sale",
        views: "3.1K",
        address: "801 S Grand Ave, Los Angeles, CA 90017",
        mlsInfo: "Compass",
    },
    {
        id: 4,
        images: [
            "https://dtpwvruv8ddnl.cloudfront.net/idx/media/101/ONKMKEY422403733/1_691294e5b1fde8416ad1d050_7141f390c1_dim_640X450.webp",
        ],
        lat: 40.7128,
        lng: -74.006,
        price: "$3,150,000",
        beds: 4,
        baths: 3,
        sqft: 1100,
        daysOnHouzeo: "8",
        type: "Townhouse For Sale",
        views: "4.5K",
        address: "120 Broadway, New York, NY 10271",
        mlsInfo: "Douglas Elliman",
    },
    {
        id: 5,
        images: [
            "https://dtpwvruv8ddnl.cloudfront.net/idx/media/81/HEAMHMS50902812/68_693b095549b442305d6ee8f4_a7be5e3bda_dim_640X450.webp",
        ],
        lat: 41.8781,
        lng: -87.6298,
        price: "$985,000",
        beds: 3,
        baths: 2,
        sqft: 880,
        daysOnHouzeo: "12",
        type: "Condo For Sale",
        views: "1.2K",
        address: "233 S Wacker Dr, Chicago, IL 60606",
        mlsInfo: "Redfin Corp",
    },
    {
        id: 6,
        images: [
            "https://dtpwvruv8ddnl.cloudfront.net/idx/media/101/ONKMKEY422403733/31_691294e5b1fde8416ad1d06f_8f4995f969_dim_640X450.webp",
        ],
        lat: 25.7617,
        lng: -80.1918,
        price: "$1,890,000",
        beds: 4,
        baths: 3,
        sqft: 1020,
        daysOnHouzeo: "5",
        type: "Villa For Sale",
        views: "2.9K",
        address: "701 Brickell Ave, Miami, FL 33131",
        mlsInfo: "Coldwell Banker Realty",
    },
];

</script>


<template>
    <div class="h-screen bg-gray-50">
        <Header />
        <FilterBar />

        <main class="xl:pe-10 xl:ps-0 pe-4 ps-4 lg:mt-[128px] mt-[176px]">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-4">

                <!-- Map -->
                <section class="hidden lg:block lg:col-span-5 sticky top-[130px] left-0 w-full h-[calc(100vh-128px)]">
                    <MapView :properties="properties" :activePropertyId="activePropertyId"
                        @marker-click="activePropertyId = $event" />
                </section>

                <!-- Cards -->
                <section class="lg:col-span-7 space-y-4 py-2">
                    <div class="flex items-start justify-between pt-2 pb-1">

                        <!-- Left -->
                        <div>
                            <h1 class="sm:text-xl xs:text-sm font-semibold text-gray-900">
                                Austin, TX real estate & homes for sale
                            </h1>
                            <p class="text-sm text-gray-500 mt-1">
                                2,010 Homes
                            </p>
                        </div>

                        <!-- Right: Sort Dropdown (UI only) -->
                        <div class="relative text-sm ms-3">
                            <div class="flex items-center gap-2 text-gray-600 min-w-[160px]">
                                <span>Sort by:</span>

                                <button @click="isOpen = !isOpen"
                                    class="flex items-center gap-1 font-medium text-[#0B5AA5]">
                                    {{ selectedSort }}
                                    <svg class="w-4 h-4 transition-transform" :class="isOpen ? 'rotate-180' : ''"
                                        fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
                                    </svg>
                                </button>
                            </div>

                            <!-- Dropdown Menu -->
                            <div v-if="isOpen" class="absolute right-0 mt-2 w-48 bg-white border border-gray-200
           rounded-md shadow-lg z-50">
                                <ul>
                                    <li v-for="option in options" :key="option">
                                        <button @click="
                                            selectedSort = option;
                                        isOpen = false;
                                        " class="w-full text-left px-4 py-2 text-sm
                 hover:bg-gray-50 hover:text-[#0B5AA5]">
                                            {{ option }}
                                        </button>
                                    </li>
                                </ul>
                            </div>
                        </div>
                    </div>
                    <div class="grid sm:grid-cols-2 gap-6">
                        <PropertyCard v-for="property in properties" :key="property.id" v-bind="property"
                            :isActive="activePropertyId === property.id" @select="activePropertyId = property.id" />
                    </div>
                </section>

            </div>
        </main>
    </div>
    <button
        class="bg-[#0B5AA5] text-white fixed lg:hidden left-1/2 -translate-x-1/2 bottom-[20px] z-[9999] whitespace-nowrap min-w flex items-center text-lg px-5 py-3 rounded-full">Map
        <span class="ms-2"><Map /></span></button>
</template>