<script setup>
import { Search, ChevronDown, SlidersHorizontal, Pen } from 'lucide-vue-next';
</script>

<template>
    <section class="bg-white border-b border-gray-200 shadow-sm fixed top-[65px] left-0 w-full z-[9]">
        <div class="full mx-auto xl:px-10 px-4 py-3">
            <div class="grid lg:grid-cols-8 sm:grid-cols-4 grid-cols-3 grid-cols-[1fr_1fr_40px] gap-3">

                <!-- Location Search -->
                <div class="col-span-2">
                    <div class="flex items-center gap-2 border sm:border-gray-300 border-[#0B5AA5] rounded-full px-4 py-2
                     hover:border-[#0B5AA5] transition-colors cursor-text relative">
                        <!-- Search Icon -->
                        <div
                            class="absolute right-2 bg-[#0B5AA5] text-white border-0 w-6 h-6 flex justify-center items-center rounded-full">
                            <Search size='16' />
                        </div>
                        <input type="search" value="Austin, TX" placeholder="Search"
                            class="outline-none text-sm text-gray-700 placeholder-gray-400 w-[calc(100%-24px)]" />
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
                        class="flex items-center sm:justify-start justify-center sm:w-full w-[38px] h-[38px] gap-2 sm:px-4 sm:py-2 border sm:border-gray-300 border-[#0B5AA5] sm:rounded-lg rounded-full text-sm text-gray-700 transition-colors hover:border-[#0B5AA5]">
                        <!-- Sliders icon -->
                        <SlidersHorizontal size="16" />
                        <span class="hidden sm:block">Filters</span>
                        <span class="sm:hidden block text-[10px] leading-none bg-[#0B5AA5] text-white w-4 h-4 absolute flex justify-center items-center rounded-full top-0 right-0">2</span>
                    </button>
                </div>
                <div class="relative min-w-30 sm:min-w-[auto] hidden sm:block">
                    <!-- Saved -->
                    <button
                        class="flex items-center w-full justify-center cursor-pointer gap-2 px-4 py-2 border border-gray-300 rounded-full text-sm text-gray-700 transition-colors hover:border-[#0B5AA5]">
                        <!-- Heart icon -->
                        <Pen size="12" />
                        Saved
                    </button>
                </div>
            </div>
            <div class="grid grid-cols-3 gap-3 sm:hidden mt-4">
                <div class="relative min-w-[110px]">
                    <!-- Dropdown arrow -->
                    <div
                        class="absolute right-2 top-[7px] leading-none border-0 w-6 h-6 flex justify-center items-center rounded-full ">
                        <ChevronDown size="16" />
                    </div>
                    <select class="w-full text-ellipsis border border-gray-300 rounded-lg px-4 py-2 sm:text-sm text-xs text-gray-700 
                    hover:border-[#0B5AA5] transition-colors cursor-pointer appearance-none">
                        <option>For Sale</option>
                        <option>For Rent</option>
                        <option>Sold</option>
                    </select>
                </div>
                <div class="relative min-w-[110px]">
                    <!-- Dropdown arrow -->
                    <div
                        class="absolute right-2 top-[7px] leading-none border-0 w-6 h-6 flex justify-center items-center rounded-full ">
                        <ChevronDown size="16" />
                    </div>
                    <select class="w-full text-ellipsis border border-gray-300 rounded-lg px-4 py-2 sm:text-sm text-xs text-gray-700 
                    hover:border-[#0B5AA5] transition-colors cursor-pointer appearance-none">
                        <option>Price</option>
                        <option>For Rent</option>
                        <option>Sold</option>
                    </select>
                </div>
                <div class="relative">
                    <!-- Saved -->
                    <button
                        class="ms-auto flex items-center max-w justify-center cursor-pointer gap-2 px-4 py-2 bg-[#0B5AA5] text-white border border-[#0B5AA5] rounded-full sm:text-sm text-xs text-gray-700 transition-colors hover:border-[#0B5AA5] whitespace-nowrap">
                    
                        Save Search
                    </button>
                </div>
            </div>
        </div>
    </section>
</template>