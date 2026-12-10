<template>
  <footer class="bg-dark pt-24 pb-12">
    <div class="container">
      <div class="flex flex-wrap">
        <div class="w-full px-4 mb-12 text-slate-300 font-medium md:w-1/3">
          <h2 class="font-bold text-4xl text-white mb-5">Synt</h2>
          <h3 class="font-bold text-2xl mb-2">Hubungi Saya</h3>
          <p>fajardev48@gmail.com</p>
          <p>Jalan Godean Km.7</p>
          <p>D.I.Yogyakarta</p>
        </div>
        <!-- <div class="w-full px-4 mb-12 md:w-1/3">
          <h3 class="font-semibold text-xl text-white mb-5">
            Kategori Tulisan
          </h3>
          <ul class="text-slate-300">
            <li>
              <a href="#" class="inline-block text-base hover:text-primary mb-3"
                >Programmer</a
              >
            </li>
            <li>
              <a href="#" class="inline-block text-base hover:text-primary mb-3"
                >Teknologi</a
              >
            </li>
            <li>
              <a href="#" class="inline-block text-base hover:text-primary mb-3"
                >Kopi</a
              >
            </li>
          </ul>
        </div> -->
        <div class="w-full px-4 mb-12 md:w-1/3">
          <h3 class="font-semibold text-xl text-white mb-5">Tautan</h3>
          <ul class="text-slate-300">
            <li>
              <a
                href="#home"
                class="inline-block text-base hover:text-primary mb-3"
                >Beranda</a
              >
            </li>
            <li>
              <a
                href="#about"
                class="inline-block text-base hover:text-primary mb-3"
                >Tentang Saya</a
              >
            </li>
            <li>
              <a
                href="#clients"
                class="inline-block text-base hover:text-primary mb-3"
                >Clients</a
              >
            </li>
            <!-- <li>
              <a
                href="#blog"
                class="inline-block text-base hover:text-primary mb-3"
                >Blog</a
              >
            </li> -->
            <li>
              <a
                href="#contact"
                class="inline-block text-base hover:text-primary mb-3"
                >Kontak</a
              >
            </li>
          </ul>
        </div>
      </div>
      <div class="w-full pt-10 border-t border-slate-700">
        <div class="flex items-center justify-center mb-5">
          <!-- Youtube -->
          <!-- <SyntSocial
            href="https://www.youtube.com/channel/UCEPqVya-468XC9togrNwsFA"
            class="hover:bg-red-500 hover:border-red-500"
          >
            <IconYoutube />
          </SyntSocial> -->

          <!-- Instagram -->
          <!-- <SyntSocial
            href="https://www.instagram.com/fajarspasinugroho"
            class="hover:bg-fuchsia-600 hover:border-fuchsia-600"
          >
            <IconInstagram />
          </SyntSocial> -->

          <!-- Twitter -->
          <!-- <SyntSocial
              href="http://www.twitter.com/ilysmbikydlmbfy"
              class="hover:bg-slate-900 hover:border-slate-900"
            >
              <IconTwitter />
            </SyntSocial> -->

          <!-- Tiktok -->
          <!-- <SyntSocial
            href="https://www.tiktok.com/@kobojang"
            class="hover:bg-slate-900 hover:border-slate-900"
          >
            <IconTiktok />
          </SyntSocial> -->

          <!-- LinkedIn -->
          <SyntSocial
            href="https://id.linkedin.com/in/fajar-nugroho-505b4626b"
            class="hover:bg-blue-500 hover:border-blue-500"
          >
            <IconLinkinid />
          </SyntSocial>

          <!-- GitHub -->
          <SyntSocial
            href="https://github.com/fajardev123"
            class="hover:bg-slate-900 hover:border-slate-900 dark:hover:bg-white dark:hover:border-white dark:hover:text-dark"
          >
            <IconGithub />
          </SyntSocial>

          <!-- GitLab -->
          <!-- <SyntSocial
            href="https://gitlab.com/fajardev48"
            class="hover:bg-orange-500 hover:border-orange-500"
          >
            <IconGitlab />
          </SyntSocial> -->
        </div>
        <p class="font-medium text-xs text-slate-500 text-center">
          Dibuat dengan ♥️ oleh
          <a href="#" target="_blank" class="font-bold text-primary"
            >Fajar Nugroho</a
          >, menggunakan
          <a
            href="http://tailwindcss.com"
            target="_blank"
            class="font-bold text-sky-500"
            >Tailwind CSS</a
          >
          &
          <a
            href="https://vuejs.org/"
            target="_blank"
            class="font-bold text-green-500"
            >Vue</a
          >.
        </p>
      </div>
    </div>
  </footer>
</template>
<script setup>
import {
  IconYoutube,
  IconInstagram,
  IconTwitter,
  IconTiktok,
  IconLinkinid,
  IconGithub,
  IconGitlab,
} from "./styles";
import { SyntSocial } from "./interfaces";
</script>
