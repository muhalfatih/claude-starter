# Aturan Galeri Komponen (`apps/galeri`)

Galeri adalah katalog semua komponen di `packages/ui` agar pengguna dapat meninjau tampilan dengan tema setiap app, dan Claude dapat memeriksa komponen yang sudah ada sebelum mengajukan komponen baru.

## Lokasi

App terpisah `apps/galeri` (Next.js), bukan route di dalam app produk. Dibuat saat langkah perakitan galeri pada plan fondasi Fase 1 (`docs/plans/M0-foundation.md`).

## Isi

- Satu halaman per komponen, dikelompokkan berdasarkan sumbernya agar tidak bentrok bila ada nama komponen yang sama (mis. `alert` bawaan shadcn vs `reui/alert`, atau komponen domain lintas app):
  - dasar shadcn: `apps/galeri/app/components/ui/<nama>/page.tsx`
  - `reui/`: `apps/galeri/app/components/reui/<nama>/page.tsx`
  - `domain/shared/`: `apps/galeri/app/components/domain/shared/<nama>/page.tsx`
  - `domain/<app>/`: `apps/galeri/app/components/domain/<app>/<nama>/page.tsx`
- Halaman indeks yang mengelompokkan komponen sesuai keempat kategori di atas.
- Setiap halaman menampilkan semua varian dan state yang relevan: `default`, `hover`/`focus`, `disabled`, `loading`, `error`, `kosong`.
- Komponen overlay (`dialog`, `popover`, `select`, `tooltip`, `dropdown-menu`, `sheet`, `toast`) ditampilkan dalam keadaan terbuka atau dengan pemicu yang bisa diklik, supaya tampilannya ikut ditinjau.

## Tema

- Galeri mengimpor `globals.css` dan semua `themes/<app>.css`.
- Di bagian atas tersedia pemilih app (`admin`, `public`, …) dan pemilih terang/gelap. Keduanya memasang `data-app="<app>"` dan kelas `.dark` di elemen `<html>`, **bukan** di pembungkus pratinjau.
  - **Alasan:** overlay di-portal ke `document.body`, di luar pembungkus mana pun. Bila tema hanya dipasang di pembungkus, overlay akan tampil dengan token dasar dan berbeda dari tampilan di app produk.
  - Terang/gelap memakai `ThemeProvider` (kelas `.dark` di `<html>`). Karena `data-app` juga berada di `<html>`, selector `.dark[data-app="<app>"]` dari `themes/<app>.css` langsung cocok.
  - Pasang `data-app` dari komponen klien (mis. `document.documentElement.dataset.app = app`), dan beri nilai awal di root layout galeri (`<html data-app="admin">`) agar halaman tidak berkedip saat dimuat.
- Akibatnya seluruh galeri, termasuk bingkai (navigasi, pemilih), ikut memakai tema app yang dipilih. Ini disengaja: galeri tidak memiliki `themes/galeri.css`.
- Halaman komponen `domain/<app>/` selalu tampil dengan tema app-nya sendiri: saat halaman itu dibuka, pemilih app dikunci ke app tersebut (bisa diterapkan rapi lewat *nested layout* di `apps/galeri/app/components/domain/<app>/layout.tsx`).

## Aturan komponen galeri

Sama dengan app produk: `apps/galeri` tidak berisi komponen *reusable* sendiri (jangan buat `apps/galeri/components`). Pemilih tema dan layout galeri dirakit dari komponen `packages/ui` (pemecahan bagian tampilan privat per route boleh memakai `_components/` sesuai aturan `CLAUDE.md`). Komponen `packages/ui` yang dibutuhkan galeri itu sendiri (mis. `select` atau `toggle-group` untuk pemilih tema, `sidebar` untuk navigasi) ikut diajukan di daftar komponen Fase 1 (`docs/rules/project-setup.md`) sebelum galeri dibuat.

## Menjalankan & build

- Jalankan lokal: `pnpm dev --filter <nama-package-galeri>` (lihat `apps/galeri/package.json`).
- Galeri ikut dicek dalam `pnpm build`, `pnpm lint`, dan `pnpm typecheck` dari root.
- Jangan masukkan `apps/galeri` ke konfigurasi deploy production.