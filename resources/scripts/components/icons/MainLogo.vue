<template>
  <img
    src="/incogia-logo.png"
    alt="Incogia Invoice"
    class="object-contain w-auto"
  />
</template>

<script setup>
defineProps({
  darkColor: {
    type: String,
    default: 'var(--color-primary-500)',
  },
  lightColor: {
    type: String,
    default: 'var(--color-primary-400)',
  },
})
</script>
