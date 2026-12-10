<template>
  <section id="home" class="pt-36 dark:bg-dark">
    <div class="container">
      <div class="flex flex-wrap">
        <div class="self-center w-full p-4 lg:w-1/2">
          <h1 class="text-base font-semibold text-primary md:text-xl">
            Hallo Semua 👋, Saya
            <span
              class="block mt-1 text-4xl font-bold text-dark lg:text-5xl dark:text-white"
              >Fajar Nugroho</span
            >
          </h1>
          <h2 class="mb-5 text-lg font-medium text-secondary lg:text-2xl">
            Software Engineer &
            <span class="text-dark dark:text-white">Web Developer.</span>
          </h2>
          <p class="mb-10 font-medium leading-relaxed text-secondary">
            <span class="font-semibold text-dark dark:text-white"
              >Kesuksesan</span
            >
            dan
            <span class="font-semibold text-dark dark:text-white"
              >Kebahagiaan</span
            >
            sedang dalam perjalanan! 🏎
          </p>

          <a
            href="mailto:pro.fajarnugroho@gmail.com"
            target="_blank"
            class="px-8 py-3 text-base font-semibold text-white transition-all duration-300 ease-in-out rounded-full bg-primary hover:shadow-lg hover:opacity-90"
            >Hubungi Saya</a
          >
        </div>
        <div class="self-end w-full px-4 lg:w-1/2">
          <div class="relative mt-10 lg:mt-0 lg:right-0">
            <img
              src="../assets/img/fajar.png"
              alt="Fajar Nugroho"
              class="relative z-10 max-w-full mx-auto"
            />
            <span
              class="absolute bottom-0 -translate-x-1/2 left-1/2 md:scale-110"
            >
              <IconBlob />
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
<script setup>
import { IconBlob } from "./styles";
</script>
