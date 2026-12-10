<template>
  <a
    :href="$attrs.href"
    target="_blank"
    class="w-9 h-9 mr-3 rounded-full flex justify-center items-center text-slate-300 border border-slate-300 hover:border-primary hover:bg-primary hover:text-white transition-all duration-500 ease-in-out"
    :class="$attrs.class"
  >
    <slot />
  </a>
</template>
<script setup></script>
