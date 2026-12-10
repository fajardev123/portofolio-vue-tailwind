<template>
  <section id="about" class="pt-36 pb-32 dark:bg-dark">
    <div class="container">
      <div class="flex flex-wrap">
        <div class="w-full px-4 mb-10 lg:w-1/2">
          <h4 class="font-bold uppercase text-primary text-lg mb-3">
            About Me
          </h4>
          <h2
            class="font-bold text-dark text-3xl mb-5 max-w-md lg:text-3xl dark:text-white"
          >
            Shhhh, Hardwork in Silence!
          </h2>
          <p class="font-medium text-base text-secondary max-w-xl lg:text-lg">
            Saya Mendalami ilmu dibidang
            <span class="font-semibold text-primary">Web Development</span> dan
            memiliki
            <span class="font-semibold text-primary">Passion</span> besar
            didalamnya.
            <span class="font-semibold text-primary">Bahasa pemrograman</span>
            yang digunakan adalah Javascript dan PHP.
            <span class="font-semibold text-primary">Framework</span> yang
            digunakan adalah Vue 3, React Js, Laravel, dan Codeigniter. Biasa
            bekerja sebagai
            <span class="font-semibold text-primary">Software Engineer</span>
            menggunakan Vue 3.
            <span class="font-semibold text-primary">Impian Terbesar</span> saya
            di bidang teknologi adalah menjadi
            <span class="font-semibold text-primary"
              >Full Stack Web Developer</span
            >
            yang dapat menciptakan suatu aplikasi yang
            <span class="font-semibold text-primary">Useful</span>,
            <span class="font-semibold text-primary">Stable</span> dan
            <span class="font-semibold text-primary"> User Friendly</span>.
          </p>
        </div>
        <div class="w-full px-4 lg:w-1/2">
          <h3
            class="font-semibold tex-dark text-2xl mb-4 lg:text-3xl lg:pt-10 dark:text-white"
          >
            Mari Berteman!
          </h3>
          <p class="font-medium text-base text-secondary mb-6">
            Jika kamu memiliki
            <span class="font-semibold text-primary">Keinginan</span> untuk
            terus <span class="font-semibold text-primary">Maju</span> dan
            <span class="font-semibold text-primary">Berkembang</span>, maka
            kita adalah
            <span class="font-semibold text-primary">Teman</span> 🖐.
          </p>
          <div class="flex items-center">
            <!-- Youtube -->
            <!-- <SyntSocial
              href="https://www.youtube.com/channel/UCEPqVya-468XC9togrNwsFA"
              class="hover:bg-red-500 hover:border-red-500"
            >
              <IconYoutube />
            </SyntSocial> -->

            <!-- Instagram -->
            <!-- <SyntSocial
              href="https://www.instagram.com/fa"
              class="hover:bg-pink-400 hover:border-pink-400"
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
              class="hover:bg-slate-900 hover:border-slate-900 dark:hover:border-white"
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
        </div>
      </div>
    </div>
  </section>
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
<style scoped></style>
