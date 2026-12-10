<template>
  <section id="portofolio" class="pb-16 pt-36 bg-slate-100 dark:bg-slate-800">
    <div class="container">
      <div class="w-full px-4">
        <div class="max-w-xl mx-auto mb-16 text-center">
          <h4 class="mb-2 text-lg font-semibold uppercase text-primary">
            Portfolio
          </h4>
          <h2
            class="mb-4 text-3xl font-bold text-dark sm:text-4xl lg:text-5xl dark:text-white"
          >
            Project Terbaru
          </h2>
          <p class="font-medium text-md text-secondary md:text-lg">
            Ini adalah project yang sedang atau sudah saya kerjakan. Framework
            yang digunakan seperti: Vue 3, React Js, Laravel dan Codeigniter.
          </p>
        </div>
      </div>
      <div
        class="flex flex-wrap justify-center w-full px-4 xl:w-10/12 xl:mx-auto"
      >
        <SyntPortfolio
          src="https://i.imgur.com/EkEjjxe.png"
          label="Syntapp - Finance Management"
          alt="Finance Management"
          href="http://syntapp.netlify.app"
        >
          Aplikasi untuk merencanakan dan mencatat informasi pengeluaran bulanan
          bagi penggunanya. Front End menggunakan Vue 3 dan Back End menggunakan
          Laravel 9. Sudah terintegrasi menggunakan API.
        </SyntPortfolio>
        <SyntPortfolio
          src="https://i.imgur.com/LjR3HoV.png"
          label="Jobsynt - Job Application"
          alt="Job Application"
          href="http://jobsynt.netlify.app"
        >
          Aplikasi untuk mencatat daftar lamaran pekerjaan yang pernah diajukan.
          Front End menggunakan Vue 3 dan Back End menggunakan Laravel 9. Sudah
          terintegrasi menggunakan API.
        </SyntPortfolio>
      </div>
    </div>
  </section>
</template>
<script setup>
import { SyntPortfolio } from "./interfaces";
</script>
