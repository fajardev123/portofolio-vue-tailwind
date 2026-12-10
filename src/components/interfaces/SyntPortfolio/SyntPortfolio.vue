<template>
  <div class="p-4 mb-12 md:w-1/2">
    <div class="overflow-hidden rounded-md shadow-md">
      <img :src="src" :alt="$attrs.alt" width="w-full" />
    </div>
    <h3 class="mt-5 mb-3 text-xl font-semibold text-dark dark:text-white">
      <a
        :href="$attrs.href"
        target="_blank"
        class="transition-all duration-300 hover:text-primary"
        >{{ label }}</a
      >
    </h3>
    <p class="text-base font-medium text-secondary">
      <slot />
    </p>
  </div>
</template>
<script setup>
const props = defineProps({
  label: { type: String, default: "" },
  src: { type: String, default: "" },
});
</script>
