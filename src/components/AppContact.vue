<template>
  <section id="contact" class="pt-36 pb-32 dark:bg-slate-800">
    <div class="container">
      <div class="w-full px-4">
        <div class="max-w-xl mx-auto text-center mb-16">
          <h4 class="font-semibold text-lg text-primary mb-2 uppercase">
            Contact
          </h4>
          <h2
            class="font-bold text-dark text-3xl mb-4 sm:text-4xl lg:text-5xl dark:text-white"
          >
            Hubungi Saya
          </h2>
          <p class="font-medium text-md text-secondary md:text-lg">
            Saya senang dan berharap dapat membantu anda dalam membuat aplikasi
            sesuai dengan yang anda butuhkan, untuk itu jangan ragu untuk
            menghubungi saya jika anda ingin membuat sebuah aplikasi.
          </p>
        </div>
      </div>
      <div
        class="alert-success w-full md:w-1/2 lg:text-base text-sm m-auto mb-4 px-4 py-8 rounded-lg h-5 bg-green-200 text-green-600 items-center justify-between hidden"
      >
        <div>
          <span class="font-bold">Terima Kasih!</span> Pesan anda sudah kami
          terima.
        </div>
        <button
          @click="removeAlertSuccess"
          class="font-extrabold cursor-pointer"
        >
          X
        </button>
      </div>
      <form @submit.prevent="handleSubmit" name="synt-contact-from">
        <div class="w-full lg:w-2/3 lg:mx-auto">
          <div class="w-full px-4 mb-8">
            <label for="name" class="font-bold text-base text-primary uppercase"
              >Nama</label
            >
            <input
              type="text"
              id="name"
              name="nama"
              class="w-full bg-slate-200 text-dark p-3 rounded-md focus:outline-none focus:ring-primary focus:ring-1 focus:border-primary mt-2"
              required
            />
          </div>
          <div class="w-full px-4 mb-8">
            <label
              for="email"
              class="font-bold text-base text-primary uppercase"
              >Email</label
            >
            <input
              type="email"
              id="email"
              name="email"
              class="w-full bg-slate-200 text-dark p-3 rounded-md focus:outline-none focus:ring-primary focus:ring-1 focus:border-primary mt-2"
              required
            />
          </div>
          <div class="w-full px-4 mb-8">
            <label
              for="message"
              class="font-bold text-base text-primary uppercase"
              >Pesan</label
            >
            <textarea
              id="message"
              class="w-full bg-slate-200 text-dark p-3 rounded-md focus:outline-none focus:ring-primary focus:ring-1 focus:border-primary mt-2 h-32"
              name="pesan"
              required
            ></textarea>
          </div>
          <div class="w-full px-4">
            <button
              type="submit"
              class="btn-kirim text-base disabled:bg-blue-300 disabled:hover:opacity-100 font-semibold text-white bg-primary py-3 px-8 rounded-full w-full transition-all duration-500 hover:opacity-80 hover:shadow-lg"
            >
              Kirim
            </button>
          </div>
        </div>
      </form>
    </div>
  </section>
</template>
<script setup>
const scriptURL =
  "https://script.google.com/macros/s/AKfycbwBuKuZGwhqPEcJFe_RYUfwE96dleZMW16nKiq49ulJQigzdDmIKjjcDnPJBK9Xmh2Rsg/exec";

const handleSubmit = () => {
  const form = document.forms["synt-contact-from"];
  const btnKirim = document.querySelector(".btn-kirim");
  const alertSuccess = document.querySelector(".alert-success");

  btnKirim.setAttribute("disabled", true);
  fetch(scriptURL, { method: "POST", body: new FormData(form) })
    .then(() => {
      btnKirim.removeAttribute("disabled");
      form.reset();
      alertSuccess.classList.remove("hidden");
      alertSuccess.classList.add("flex");
    })
    .catch((error) => console.error("Error!", error.message));
};

const removeAlertSuccess = () => {
  const alertSuccess = document.querySelector(".alert-success");

  alertSuccess.classList.remove("flex");
  alertSuccess.classList.add("hidden");
};
</script>
