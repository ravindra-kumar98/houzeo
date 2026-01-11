<script setup>
import { Search, ChevronDown, SlidersHorizontal, Pen } from 'lucide-vue-next';
</script>

<template>
    <section class="bg-white border-b border-gray-200 shadow-sm fixed top-[65px] left-0 w-full z-40">
        <div class="full mx-auto xl:px-10 px-4 py-3">
            <div class="grid lg:grid-cols-8 sm:grid-cols-4 grid-cols-3 gap-3">

                <!-- Location Search -->
                <div class="col-span-2">
                    <div class="flex items-center gap-2 border border-gray-300 rounded-full px-4 py-2
                     hover:border-[#0B5AA5] transition-colors cursor-text relative">
                        <!-- Search Icon -->
                        <div
                            class="absolute right-2 bg-[#0B5AA5] text-white border-0 w-6 h-6 flex justify-center items-center rounded-full ">
                            <Search size='16' />
                        </div>
                        <input type="search" value="Austin, TX" placeholder="Search"
                            class="outline-none text-sm text-gray-700 placeholder-gray-400 w-36 sm:w-44" />
                    </div>
                </div>

                <div class="relative hidden sm:block">
                    <!-- Dropdown arrow -->
                    <div
                        class="absolute right-2 top-[7px] leading-none border-0 w-6 h-6 flex justify-center items-center rounded-full ">
                        <ChevronDown size="16" />
                    </div>
                    <select class="w-full text-ellipsis border border-gray-300 rounded-lg px-4 py-2 text-sm text-gray-700 
                    hover:border-[#0B5AA5] transition-colors cursor-pointer appearance-none">
                        <option>For Sale</option>
                        <option>For Rent</option>
                        <option>Sold</option>
                    </select>
                </div>
                <div class="relative hidden sm:block">
                    <!-- Dropdown arrow -->
                    <div
                        class="absolute right-2 top-[7px] leading-none border-0 w-6 h-6 flex justify-center items-center rounded-full ">
                        <ChevronDown size="16" />
                    </div>
                    <select class="w-full text-ellipsis border border-gray-300 rounded-lg px-4 py-2 text-sm text-gray-700 
                    hover:border-[#0B5AA5] transition-colors cursor-pointer appearance-none">
                        <option>Price</option>
                        <option>For Rent</option>
                        <option>Sold</option>
                    </select>
                </div>
                <div class="relative hidden sm:block">
                    <!-- Dropdown arrow -->
                    <div
                        class="absolute right-2 top-[7px] leading-none border-0 w-6 h-6 flex justify-center items-center rounded-full ">
                        <ChevronDown size="16" />
                    </div>
                    <select class="w-full text-ellipsis border border-gray-300 rounded-lg px-4 py-2 text-sm text-gray-700 
                    hover:border-[#0B5AA5] transition-colors cursor-pointer appearance-none">
                        <option>Beds & Baths</option>
                        <option>For Rent</option>
                        <option>Sold</option>
                    </select>
                </div>
                <div class="relative hidden sm:block">
                    <!-- Dropdown arrow -->
                    <div
                        class="absolute right-2 top-[7px] leading-none border-0 w-6 h-6 flex justify-center items-center rounded-full ">
                        <ChevronDown size="16" />
                    </div>
                    <select class="w-full text-ellipsis border border-gray-300 rounded-lg px-4 py-2 text-sm text-gray-700 
                    hover:border-[#0B5AA5] transition-colors cursor-pointer appearance-none">
                        <option>Property Type</option>
                        <option>For Rent</option>
                        <option>Sold</option>
                    </select>
                </div>
                <div class="relative">
                    <button
                        class="flex items-center w-full gap-2 px-4 py-2 border border-gray-300 rounded-lg text-sm text-gray-700 transition-colors hover:border-[#0B5AA5]">
                        <!-- Sliders icon -->
                        <SlidersHorizontal size="16" />
                        Filters
                    </button>
                </div>
                <div class="relative min-w-30 sm:min-w-[auto]">
                    <!-- Saved -->
                    <button
                        class="flex items-center w-full justify-center cursor-pointer gap-2 px-4 py-2 border border-gray-300 rounded-full text-sm text-gray-700 transition-colors hover:border-[#0B5AA5]">
                        <!-- Heart icon -->
                        <Pen size="12" />
                        Saved
                    </button>
                </div>
            </div>
        </div>
    </section>
</template>