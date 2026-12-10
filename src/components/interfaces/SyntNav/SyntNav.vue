<template>
  <nav
    id="nav-menu"
    class="hidden absolute py-5 bg-white shadow-lg rounded-lg max-w-[250px] w-full right-4 top-full lg:block lg:static lg:bg-transparent lg:max-w-full lg:shadow-none lg:rounded-none dark:bg-dark dark:shadow-slate-700 lg:dark:bg-transparent"
  >
    <ul class="block lg:flex">
      <slot />
      <li class="items-center pl-8 mt-3 lg:mt-[0.6rem]">
        <div class="flex">
          <div class="mr-2 text-sm text-slate-500">Light</div>
          <input
            type="checkbox"
            class="hidden"
            id="dark-toggle"
            @click="handleDarkToggle"
          />
          <label for="dark-toggle">
            <div
              class="flex items-center h-5 p-1 rounded-full cursor-pointer w-9 bg-sky-300 dark:bg-slate-500"
            >
              <div
                class="relative flex items-center w-4 h-4 transition-all duration-300 ease-in-out bg-yellow-200 rounded-full toggle-circle"
              >
                <div
                  class="dark:h-[0.8rem] dark:w-[0.8rem] bg-slate-500 rounded-full absolute right-[0.35rem]"
                ></div>
              </div>
            </div>
          </label>
          <div class="ml-2 text-sm text-slate-500">Dark</div>
        </div>
      </li>
    </ul>
  </nav>
</template>
<script setup>
import { onMounted, ref } from "vue";
window.onscroll = () => {
  const header = document.querySelector("header");
  const toTop = document.querySelector("#to-top");
  const fixedNav = header.offsetTop;

  if (window.scrollY > fixedNav) {
    header.classList.add("navbar-fixed");
    toTop.classList.remove("hidden");
    toTop.classList.add("flex");
  } else {
    header.classList.remove("navbar-fixed");
    toTop.classList.remove("flex");
    toTop.classList.add("hidden");
  }
};

window.addEventListener("click", (e) => {
  const hamburger = document.querySelector("#hamburger");
  const navMenu = document.querySelector("#nav-menu");
  if (e.target != navMenu && e.target != hamburger) {
    hamburger.classList.remove("hamburger-active");
    navMenu.classList.add("hidden");
  }
});

const darkToggle = ref(null);
const html = ref(document.querySelector("html"));

const handleDarkToggle = () => {
  if (darkToggle.value.checked) {
    html.value.classList.add("dark");
    localStorage.theme = "dark";
  } else {
    html.value.classList.remove("dark");
    localStorage.theme = "light";
  }
};

onMounted(() => {
  darkToggle.value = document.querySelector("#dark-toggle");

  if (
    localStorage.theme === "dark" ||
    (!("theme" in localStorage) &&
      window.matchMedia("(prefers-color-scheme: dark)").matches)
  ) {
    html.value.classList.add("dark");
    darkToggle.value.checked = true;
  } else {
    html.value.classList.remove("dark");
    darkToggle.value.checked = false;
  }
});
</script>
