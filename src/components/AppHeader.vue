<template>
  <header
    class="bg-transparent absolute top-0 left-0 w-full flex items-center z-10"
  >
    <div class="container">
      <div class="flex items-center justify-between relative">
        <div class="px-4">
          <a href="#home" class="font-bold text-lg text-primary block py-6"
            >Fajar Nugroho</a
          >
        </div>
        <div class="flex items-center px-4">
          <button
            type="button"
            id="hamburger"
            name="hamburger"
            class="block absolute right-4 lg:hidden"
            @click="toggleHamburger"
          >
            <span
              class="hamburger-line transition-all duration-300 ease-in-out"
            ></span>
            <span
              class="hamburger-line transition-all duration-300 ease-in-out"
            ></span>
            <span
              class="hamburger-line transition-all duration-300 ease-in-out"
            ></span>
          </button>

          <SyntNav>
            <SyntNavItem label="Beranda" href="#home" />
            <SyntNavItem label="Tentang Saya" href="#about" />
            <SyntNavItem label="Portofolio" href="#portofolio" />
            <SyntNavItem label="Clients" href="#clients" />
            <!-- <SyntNavItem label="Blog" href="#blog" /> -->
            <SyntNavItem label="Kontak" href="#contact" />
          </SyntNav>
        </div>
      </div>
    </div>
  </header>
  <!-- Start Backdrop to Top -->
  <a
    id="to-top"
    href="#home"
    class="h-14 w-14 bg-primary rounded-full fixed z-[9999] bottom-4 right-4 p-4 hidden justify-center items-center hover:animate-bounce"
  >
    <span class="block h-5 w-5 border-t-2 border-l-2 rotate-45 mt-2"></span>
  </a>
  <!-- End Backdrop to Top -->
</template>
<script setup>
import { SyntNavItem, SyntNav } from "./interfaces";

const toggleHamburger = () => {
  const hamburger = document.querySelector("#hamburger");
  const navMenu = document.querySelector("#nav-menu");

  hamburger.classList.toggle("hamburger-active");
  navMenu.classList.toggle("hidden");
};
</script>
