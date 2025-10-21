<template>
  <div class="flex flex-col items-center justify-center h-screen bg-gray-100 text-gray-800">
    <h1 class="text-3xl font-bold mb-6">Counter計數器</h1>
    <div class="flex items-center gap-6 bg-white px-6 py-4 rounded-2xl shadow-lg">
      <button
        @click="decrease"
        class="bg-red-500 text-white px-4 py-2 rounded-lg hover:bg-red-600 active:scale-95 transition"
      >
        -1
      </button>
      <span class="text-4xl font-mono w-16 text-center">{{ count }}</span>
      <button
        @click="increase"
        class="bg-green-500 text-white px-4 py-2 rounded-lg hover:bg-green-600 active:scale-95 transition"
      >
        +1
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const count = ref(0)
function increase() {
  count.value++
}
function decrease() {
  count.value--
}
</script>

<style scoped>
span {
  transition: all 0.2s ease;
}
</style>
