<template>
  <li class="group">
    <a
      :href="$attrs.href"
      class="text-base text-dark py-2 mx-8 flex group-hover:text-primary dark:text-white"
      >{{ label }}</a
    >
  </li>
</template>
<script setup>
const props = defineProps({
  label: {
    type: String,
    default: "",
  },
});
</script>
