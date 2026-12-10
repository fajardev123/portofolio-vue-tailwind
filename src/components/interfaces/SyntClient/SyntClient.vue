<template>
  <a
    :href="$attrs.href"
    target="_blank"
    class="max-w-[120px] mx-4 py-4 grayscale opacity-60 transition-all duration-500 hover:grayscale-0 hover:opacity-100 lg:mx-6 xl:mx-8"
  >
    <slot />
  </a>
</template>
<script setup></script>
