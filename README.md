# portofolio-vue-tailwind

Portfolio SPA (Vue 3 + Vite + vue-router `createWebHistory` + Tailwind).

## Recommended IDE Setup

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Project Setup

```sh
yarn
```

### Compile and Hot-Reload for Development

```sh
yarn dev
```

### Compile and Minify for Production

```sh
yarn build
```

## Deploy ke Cloudflare

Karena router memakai `createWebHistory`, deploy butuh SPA fallback agar refresh di route
non-root (mis. `/about`) tidak 404. Dua target disiapkan; pilih salah satu.

### Opsi 1 — Cloudflare Workers (static assets) *(default)*

Config aktif: `wrangler.jsonc` (`name = portofolio-vue-tailwind`, `assets.directory = ./dist`,
`not_found_handling = single-page-application`). Pastikan nama Worker sama dengan project yang
terhubung di Workers Builds agar CI tidak menimpa nama.

```sh
yarn deploy      # = yarn build && wrangler deploy
yarn preview:cf  # cek lokal via wrangler dev (SPA fallback ikut diuji)
```

Build di CI/Cloudflare: **build command** `yarn build`, **deploy command** `npx wrangler deploy`.

### Opsi 2 — Cloudflare Pages

1. Rename `wrangler.pages.toml` → `wrangler.toml`, lalu hapus/rename `wrangler.jsonc`
   (Wrangler selalu memenangkan `wrangler.jsonc` bila keduanya ada).
2. Hubungkan repo di dashboard Pages: build command `yarn build`, output directory `dist`.
3. Atau manual: `yarn deploy:pages`.

SPA fallback di Pages dibuat oleh `scripts/pages-postbuild.mjs` (menulis `dist/_redirects`
`/* /index.html 200`) setelah build. File itu sengaja **tidak** ditaruh di `public/` karena
Workers static assets menolak rewrite status 200 dan deploy akan gagal
(`Invalid _redirects configuration: Infinite loop detected ...`). Di Workers, fallback diatur
oleh `not_found_handling` di `wrangler.jsonc`.

### Catatan

- Node dipatok lewat `.node-version` (22). Cloudflare juga bisa memakai env `NODE_VERSION`.
- `.yarn/cache` **tidak** di-commit (hanya `.yarn/releases` + `.yarnrc.yml`) karena builder
  Cloudflare jalan di linux-x64 sementara cache lokal bisa berisi binary darwin-arm64.
- `public/_headers` mengatur cache immutable untuk `/assets/*` dan header keamanan dasar.
- File `.env*` jangan di-commit; set variabel di dashboard Cloudflare (Settings → Variables
  and Secrets). Untuk secret lokal pakai `.dev.vars` (sudah di-ignore).
- `wrangler deploy --dry-run` tidak memvalidasi isi `_redirects`/`_headers`; validasi terjadi
  saat upload asset, jadi uji dengan `yarn preview:cf` sebelum push.
# portofolio-vue-tailwind
