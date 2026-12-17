# Galeri Komponen (`apps/galeri`) & ID Komponen

Galeri adalah katalog semua komponen di `packages/ui`: pengguna meninjau dan menyetujui tampilan, dan Claude mengecek komponen yang sudah ada sebelum mengajukan yang baru. Bukan app produk: tidak punya design system sendiri, tidak masuk "Status design system", dan tidak di-deploy ke production.

## Lokasi & isi

- App Next.js terpisah `apps/galeri`, dibuat saat perakitan galeri di plan fondasi (`docs/plans/M0-foundation.md`).
- Satu halaman per komponen, dikelompokkan menurut sumber agar nama yang sama tidak bentrok:
  - shadcn: `apps/galeri/app/components/ui/<nama>/page.tsx`
  - `reui/`: `apps/galeri/app/components/reui/<nama>/page.tsx`
  - `domain/<app>/`: `apps/galeri/app/components/domain/<app>/<nama>/page.tsx`
- Halaman indeks mengelompokkan komponen menurut kategori di atas, dengan sub-kelompok per `FUNGSI`.
- ID tampil di indeks dan di judul tiap halaman, mis. `UI-AKSI-01 · Button`. ID hanya teks tampilan galeri, bukan prop atau nama di kode.
- Tiap halaman menampilkan semua varian dan state relevan: `default`, `hover`/`focus`, `disabled`, `loading`, `error`, `kosong`.
- Overlay (`dialog`, `popover`, `select`, `tooltip`, `dropdown-menu`, `sheet`, `toast`) tampil terbuka atau dengan pemicu yang bisa diklik.

## Layout

- Bingkai galeri memakai shadcn block **`sidebar-01`**, dipasang lewat CLI (`pnpm exec shadcn add sidebar-01 -c packages/ui`, `--dry-run` dulu). Komponen yang ikut terpasang (mis. `sidebar`, `breadcrumb`, `separator`, `dropdown-menu`) diajukan di daftar komponen Fase 1; halaman/layout dari block ditulis di `apps/galeri/app/`.
- Dropdown di header sidebar (pada contoh block berisi pilihan versi) dipakai sebagai **pemilih app**: daftar semua app dari `docs/setup.md` (`public`, `admin`, …). Proyek satu app tetap menampilkan dropdown dengan satu pilihan, agar app berikutnya cukup ditambahkan ke daftarnya.
- Isi sidebar: kelompok komponen menurut sumber dan `FUNGSI`, dengan ID di setiap item. Kolom cari bawaan block menyaring daftar komponen.
- Pemilih terang/gelap di header area konten.

## Tema

- Galeri mengimpor `globals.css` dan `themes/<app>.css`.
- Pemilih terang/gelap memakai `ThemeProvider` (kelas `.dark` di `<html>`), dan root layout galeri memberi `<html data-app="<app>">`. Tema dipasang di `<html>`, **bukan** di pembungkus pratinjau, karena overlay di-portal ke `document.body`; tanpa itu overlay tampil dengan token dasar.
- Seluruh galeri, termasuk bingkainya, ikut memakai tema app. Galeri tidak punya `themes/galeri.css`.

## Komponen galeri sendiri

`apps/galeri` tidak berisi komponen *reusable* (jangan buat `apps/galeri/components`). Pemilih tema dan layout dirakit dari `packages/ui`; pemecahan privat per route boleh memakai `_components/`. Komponen `packages/ui` yang dibutuhkan galeri (komponen `sidebar-01`, `toggle-group`, dll.) ikut diajukan di daftar komponen Fase 1.

## ID komponen

ID tetap per komponen, hanya dicatat di dokumen dan ditampilkan di galeri, tidak ditulis di kode.

- Format: `<SUMBER>-<FUNGSI>-<nomor 2 digit>`, mis. `UI-FORM-03`, `RE-DATA-01`, `DOM-INFO-02`.
- `SUMBER`: `UI` (shadcn, `components/<nama>`), `RE` (`@reui`, `components/reui/`), `DOM` (domain, `components/domain/<app>/`).
- `FUNGSI` (pilih satu): `AKSI` (button, toggle), `FORM` (input, select, checkbox, field), `NAV` (sidebar, tabs, breadcrumb, pagination, menu), `OVERLAY` (dialog, sheet, popover, tooltip, dropdown-menu), `DATA` (table, data-grid, chart, badge, avatar), `INFO` (alert, toast, progress, skeleton, empty state), `LAYOUT` (card, separator, accordion, scroll-area). Bila ragu, sebutkan pilihannya saat mengajukan.
- Nomor urut per kombinasi awalan, tidak pernah dipakai ulang. Komponen yang dihapus tetap tercatat dengan status `dihapus`; yang dipindah mendapat ID baru dan ID lamanya dicatat `dipindah ke <ID baru>`. Perubahan varian tidak mengubah ID.
- Katalog (satu-satunya sumber ID): `docs/components.md`, satu baris per komponen: `ID | Nama | Impor | Sumber | Fungsi | Dipakai di app | Status`. Dibuat saat perakitan galeri; sebelum itu ID diusulkan di daftar komponen Fase 1.

## Menjalankan & build

- Lokal: `pnpm dev --filter <nama-package-galeri>` (lihat `apps/galeri/package.json`).
- Galeri ikut dicek dalam `pnpm lint`, `pnpm typecheck`, dan `pnpm build` dari root.
- Jangan masukkan `apps/galeri` ke konfigurasi deploy production.
