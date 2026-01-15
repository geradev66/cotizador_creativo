<script setup>
import { ref } from 'vue'

const isOpen = ref(false)
const selectedCountry = ref('Choose a country')
const countries = [
  { value: 'US', label: 'United States' },
  { value: 'CA', label: 'Canada' },
  { value: 'FR', label: 'France' },
  { value: 'DE', label: 'Germany' },
]

function toggleDropdown() {
  isOpen.value = !isOpen.value
}

function selectOption(option) {
  selectedCountry.value = option.label
  isOpen.value = false
}
</script>

<template>
  <div class="max-w-6xl mx-auto p-4">
    <div class="grid grid-cols-1 md:grid-cols-2 gap-1">
      <!--card 1-->
      <div class="bg-zinc-950 block max-w-lg p-6 border border-neutral-700 rounded-base shadow-xs ">

        
<form class="max-w-sm mx-auto">
  <label for="small" class="block mb-2.5 text-sm font-medium text-gray-500">Small select</label>
  <div class="relative">
    <button 
      type="button" 
      @click="toggleDropdown"
      class="flex items-center justify-between w-full px-3 py-2.5 bg-neutral-950 border border-gray-800 text-white text-sm rounded-base focus:outline-none focus:ring-0 focus:border-orange-900 text-left"
    >
      {{ selectedCountry }}
      <svg class="w-2.5 h-2.5 ms-3 text-gray-400" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 10 6">
        <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="m1 1 4 4 4-4"/>
      </svg>
    </button>
    
    <div v-if="isOpen" class="absolute z-10 w-full mt-1 bg-neutral-950 border border-gray-800 rounded-base shadow-lg">
      <ul class="py-1 text-sm text-gray-300">
        <li v-for="country in countries" :key="country.value">
          <button 
            type="button"
            @click="selectOption(country)"
            class="block w-full px-4 py-2 text-left hover:bg-orange-900 hover:text-white"
          >
            {{ country.label }}
          </button>
        </li>
      </ul>
    </div>
  </div>


  <label for="default" class="block mb-2.5 text-sm font-medium text-heading">Default select</label>
  <select id="default" class="block w-full px-3 py-2.5 bg-neutral-secondary-medium border border-default-medium text- text-sm rounded-base focus:ring-brand focus:border-brand shadow-xs placeholder:text-body mb-4">
    <option selected>Choose a country</option>
    <option value="US">United States</option>
    <option value="CA">Canada</option>
    <option value="FR">France</option>
    <option value="DE">Germany</option>
  </select>
  <label for="large" class="block mb-2.5 text-sm font-medium text-heading">Large select</label>
  <select id="large" class="block w-full bg-neutral-secondary-medium border border-default-medium text-heading text-sm rounded-base focus:ring-brand focus:border-brand px-3.5 py-3 shadow-xs placeholder:text-body mb-4">
    <option selected>Choose a country</option>
    <option value="US">United States</option>
    <option value="CA">Canada</option>
    <option value="FR">France</option>
    <option value="DE">Germany</option>
  </select>
  <label for="extra-large" class="block mb-2.5 text-sm font-medium text-heading">Extra Large select</label>
  <select id="extra-large" class="block w-full bg-neutral-secondary-medium border border-default-medium text-heading text-sm rounded-base focus:ring-brand focus:border-brand px-4 py-3.5 shadow-xs placeholder:text-body mb-4">
    <option selected>Choose a country</option>
    <option value="US">United States</option>
    <option value="CA">Canada</option>
    <option value="FR">France</option>
    <option value="DE">Germany</option>
  </select>
</form>

       
      </div>











      <!--card 2-->
      <div
        class="bg-neutral-primary-soft block max-w-lg p-6 border border-default rounded-base shadow-xs"
      >
        <svg
          class="w-7 h-7 mb-3 text-body"
          aria-hidden="true"
          xmlns="http://www.w3.org/2000/svg"
          width="24"
          height="24"
          fill="none"
          viewBox="0 0 24 24"
        >
          <path
            stroke="currentColor"
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M10 21v-9m3-4H7.5a2.5 2.5 0 1 1 0-5c1.5 0 2.875 1.25 3.875 2.5M14 21v-9m-9 0h14v8a1 1 0 0 1-1 1H6a1 1 0 0 1-1-1v-8ZM4 8h16a1 1 0 0 1 1 1v3H3V9a1 1 0 0 1 1-1Zm12.155-5c-3 0-5.5 5-5.5 5h5.5a2.5 2.5 0 0 0 0-5Z"
          />
        </svg>
        <a href="#">
          <h5 class="mb-2 text-2xl font-semibold tracking-tight text-heading">
            Need a help in Claim?
          </h5>
        </a>
        <p class="mb-3 text-body">
          Go to this step by step guideline process on how to certify for your
          weekly benefits:
        </p>
        <a
          href="#"
          class="inline-flex font-medium items-center text-fg-brand hover:underline"
        >
          See our guideline
          <svg
            class="w-4 h-4 ms-2 rtl:rotate-[270deg]"
            aria-hidden="true"
            xmlns="http://www.w3.org/2000/svg"
            width="24"
            height="24"
            fill="none"
            viewBox="0 0 24 24"
          >
            <path
              stroke="currentColor"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M18 14v4.833A1.166 1.166 0 0 1 16.833 20H5.167A1.167 1.167 0 0 1 4 18.833V7.167A1.166 1.166 0 0 1 5.167 6h4.618m4.447-2H20v5.768m-7.889 2.121 7.778-7.778"
            />
          </svg>
        </a>
      </div>
    </div>
  </div>
</template>

<style scoped></style>
