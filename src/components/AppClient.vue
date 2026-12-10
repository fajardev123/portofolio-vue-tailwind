<template>
  <section id="clients" class="pt-36 pb-32 bg-slate-800 dark:bg-slate-300">
    <div class="container">
      <div class="w-full px-4">
        <div class="mx-auto text-center mb-16">
          <h4 class="font-semibold text-lg text-primary mb-2 uppercase">
            Clients
          </h4>
          <h2
            class="font-bold text-white text-3xl mb-4 sm:text-4xl lg:text-5xl dark:text-dark"
          >
            Yang Pernah Bekerja Sama
          </h2>
          <p class="font-medium text-md text-secondary md:text-lg">
            Perusahaan yang pernah bekerja sama dengan saya.
          </p>
        </div>
      </div>
      <div class="w-full px-4">
        <div class="flex flex-wrap items-center justify-center">
          <SyntClient href="https://www.vortex.so/">
            <IconVortex />
          </SyntClient>
          <SyntClient href="http://neutron.co.id">
            <IconNeutron />
          </SyntClient>
          <SyntClient href="http://ions.co.id">
            <img
              src="https://assets-global.website-files.com/622ee6240b7ecb0d55ea23f0/622ee7fed707515cc2ac07fd_header-logo-horizontal.png"
              alt="IONs International Education"
            />
          </SyntClient>
        </div>
      </div>
    </div>
  </section>
</template>
<script setup>
import { IconNeutron, IconVortex } from "./styles";
import { SyntClient } from "./interfaces";
</script>
