@AGENTS.md

## Struktur monorepo & lingkungan

- Monorepo **pnpm workspaces + Turborepo**:
  - `apps/<app>`: aplikasi Next.js produk (saat ini `apps/admin`; app lain mis. `apps/public` mengikuti pola yang sama). Berisi halaman/layout/route (`app/`), konfigurasi, perakitan komponen, dan sub-komponen privat per route (`_components/`). Di seluruh dokumen ini, `<app>` berarti app produk saja, bukan `apps/galeri`.
  - `packages/ui`: `@workspace/ui`, tempat semua komponen *reusable* dan token tema untuk semua app (`src/components`, `src/lib`, `src/hooks`, `src/styles/`).
  - `apps/galeri`: app Next.js khusus galeri komponen (lihat "Galeri komponen"). Bukan app produk, tidak di-deploy ke production.
  - `packages/eslint-config`, `packages/typescript-config`: konfigurasi bersama.
- Impor: komponen dari `@workspace/ui/components/<nama>`, helper lokal dari `@workspace/ui/lib/utils` (catatan: komponen baru shadcn/`@reui` dapat mengimpor `import { cn } from "cn"` langsung dari paket `cn` yang dipasang CLI—jangan diubah manual), `ThemeProvider` dari `@workspace/ui/components/theme-provider`.
- Perintah dari root: `pnpm dev`, `pnpm build`, `pnpm lint`, `pnpm typecheck` (dan `pnpm test` bila tersedia).
- **Next.js (lihat AGENTS.md):** dokumentasi yang dimaksud AGENTS.md ada di `apps/<app>/node_modules/next/dist/docs/` (dan `apps/galeri/...`), karena pnpm memasang `next` per app, bukan di root. Blok di AGENTS.md ditulis ulang oleh `next dev`: jangan diedit manual, dan perubahannya boleh ikut di commit modul.
- **Di mesin Windows lokal:** jalankan perintah di dalam WSL dengan Node dari nvm. Jangan jalankan npm/pnpm dari Windows terhadap path `\\wsl.localhost\...` (path UNC membuat install gagal).
  - State shell tidak bertahan antar-perintah, jadi awali **setiap** perintah dengan `. ~/.nvm/nvm.sh &&` (mis. `. ~/.nvm/nvm.sh && pnpm lint`), kecuali lingkungan WSL sudah menyediakan Node/pnpm langsung di `PATH` non-interaktif (mis. lewat `BASH_ENV` atau symlink `/usr/local/bin`).
- **Di lingkungan lain (sesi cloud, CI, Linux/macOS):** aturan WSL tidak berlaku. Pakai Node yang tersedia; muat nvm hanya bila `~/.nvm/nvm.sh` ada.
- Sub agent hanya dipakai bila pengguna memintanya.

## Fase proyek dan dokumen

Seluruh panduan detail statis sudah tersedia sejak awal di `docs/rules/`. `CLAUDE.md` tidak perlu diubah otomatis saat perpindahan fase.

**Fase 1: Design System, Tampilan, Komponen UI & UX.**
Tahap pertama selalu berfokus pada pondasi visual, komponen UI, dan pengalaman pengguna (UX) sebelum membahas fitur proyek lebih jauh.

- **Selama diskusi (sebelum disetujui):** acuan hanya `CLAUDE.md`, `AGENTS.md`, dan `docs/rules/project-setup.md`. Bahas identitas visual, tipografi & bentuk, tema, perangkat & pola UX, serta daftar komponen UI awal. Belum masuk ke brainstorming fitur mendalam, PRD/spec, tiket, atau penulisan kode. Jangan membuat file baru di `docs/` atau kode apa pun di tahap ini.
- **Begitu rangkuman Fase 1 disetujui:** Claude **langsung membuat secara otomatis** (tanpa menunggu pilihan sesi) tiga dokumen fondasi di `docs/`:

| File | Isi |
| --- | --- |
| `docs/PROGRESS.md` | status design system per app (app pertama dicatat `DISETUJUI`), papan progres dimulai dari `M0 Foundation`, sisa pekerjaan |
| `docs/design-system/<app>.md` | keputusan design system, tampilan, prinsip UX, dan daftar komponen UI awal (lihat `docs/rules/project-setup.md`) |
| `docs/plans/M0-foundation.md` | plan eksekusi teknis fondasi UI (token tema, instalasi komponen `packages/ui`, dan perakitan `apps/galeri`) |

- Setelah ketiga file dibuat, Claude melaporkan ringkasannya sekaligus menawarkan pilihan sesi untuk mengeksekusi `docs/plans/M0-foundation.md` (lihat "Eksekusi plan"). Perubahan kode aplikasi, token, komponen, dan `apps/galeri` tetap menunggu pilihan sesi pengguna.
- **Fase 1 dinyatakan tuntas** hanya setelah `docs/plans/M0-foundation.md` selesai dikerjakan dan `apps/galeri` ditinjau serta disetujui pengguna dengan tema app tersebut.

**Fase 2 dan seterusnya: Progres Proyek (Brainstorming, Planning, Spec, Tiket & Implementasi).**
Dimulai setelah Fase 1 tuntas dan disetujui.

- Mencakup seluruh siklus pengembangan proyek hingga siap digunakan: brainstorming kebutuhan produk, planning, penyusunan spesifikasi (`docs/PRD.md` dan/atau dokumen spec/tiket lain sesuai kebutuhan), pemecahan modul di `docs/PROGRESS.md`, pembuatan plan per modul (`docs/plans/<id-modul>-<nama>.md`), implementasi, verifikasi, hingga penutupan modul.
- Proses kerja di Fase 2+ **menyesuaikan skill yang digunakan** (mis. skill brainstorming, planning, spec, desain, atau pengembangan lain yang aktif/diminta pengguna) dan **wajib mengacu pada seluruh dokumen yang telah dibuat** (termasuk `docs/design-system/<app>.md`, `apps/galeri`, `docs/PRD.md`/spec, dan `docs/PROGRESS.md`).
- Bila di tengah Fase 2+ dibutuhkan komponen UI baru di luar hasil Fase 1, tetap ajukan persetujuan komponen terlebih dahulu dan perbarui `apps/galeri`.
- Setelah terbentuk, perubahan pada `docs/rules/` dan `docs/design-system/` hanya dilakukan dengan persetujuan pengguna.

## Status design system

Status design system dicatat **per app** di `docs/PROGRESS.md`, bagian "Status design system" (mis. `admin: BELUM DISETUJUI`). Selama file itu belum ada (awal Fase 1), semua app produk dianggap `BELUM DISETUJUI`.

- Selama status suatu app `BELUM DISETUJUI` (atau fondasi galeri Fase 1-nya belum disetujui), jangan memulai brainstorming fitur mendalam, spec, halaman, atau modul proyek untuk app itu. Jalankan dulu proses Fase 1 di `docs/rules/project-setup.md`.
- Setelah pengguna menyetujui rangkuman design system & UI/UX suatu app, catat status app itu sebagai `DISETUJUI` (otomatis saat `docs/PROGRESS.md` dibuat di akhir diskusi Fase 1, atau dengan memperbarui barisnya saat app baru disetujui).
- Saat app baru ditambahkan di kemudian hari, tambahkan barisnya dengan status `BELUM DISETUJUI` dan selesaikan dulu proses Fase 1 untuk app tersebut.

## UI & Design: shadcn + @reui

Komponen UI dan keputusan desain bersumber dari skill `shadcn` dan MCP `shadcn` yang sudah terpasang, ditambah registry `@reui` (lihat "Registry @reui") dan, khusus pekerjaan visual, dua skill di bagian berikutnya. Skill/tool desain lain tidak dipakai kecuali pengguna memintanya atau menyebutnya. Jangan membuat komponen UI kustom dari nol.

- Referensi utama: https://ui.shadcn.com/llms.txt
- Sebelum membuat UI, panggil skill `shadcn`, lalu cari/lihat komponen lewat MCP `shadcn` (`search_items_in_registries`, `view_items_in_registries`, `get_item_examples_from_registries`).
- Pakai style/konfigurasi dari `components.json` (`base-maia`, font Geist, ikon lucide); jangan hardcode warna atau font.
- **Token tema** adalah satu-satunya sumber warna, radius, dan font, dalam dua lapis:
  - `packages/ui/src/styles/globals.css`: token dasar yang dipakai bersama semua app.
  - `packages/ui/src/styles/themes/<app>.css`: override token khusus satu app. Isinya hanya variabel di bawah selector `[data-app="<app>"]` (terang) dan `.dark[data-app="<app>"], .dark [data-app="<app>"]` (gelap), tanpa kelas atau selector komponen. Jangan pakai `:root`, supaya galeri bisa memuat tema beberapa app sekaligus tanpa saling menimpa.
  - Bila app mendukung tema gelap, setiap variabel yang di-override di selector terang **wajib** didefinisikan juga di selector gelap. Tanpa itu, nilai terang ikut terpakai di mode gelap, karena selector terang app mengalahkan `.dark` milik `globals.css`.
  - Root layout setiap app produk mengimpor `globals.css` lalu `themes/<app>.css`, dan memberi `<html data-app="<app>">`. Aturan tema galeri ada di `docs/rules/gallery.md`.
  - Perubahan di `globals.css` memengaruhi semua app, jadi sebutkan app mana saja yang terdampak saat mengajukannya.
- Untuk app berstatus `BELUM DISETUJUI`, dasarnya adalah preset shadcn (`base-maia`, Geist). Kustomisasi style dikerjakan lewat diskusi Fase 1 (`docs/rules/project-setup.md`); sebelum disetujui, perubahan tetap konsisten dengan `base-maia` dan Geist.

## Pekerjaan visual: skill desain

Pekerjaan visual dianggap **berarti** bila memenuhi salah satu syarat berikut:

- membuat halaman atau layout baru, atau mengubah struktur layout halaman yang sudah ada;
- membuat komponen domain baru, atau merakit/mengubah galeri komponen;
- mengubah lebih dari 3 token (di `globals.css` atau `themes/<app>.css`), atau token tipografi/font;
- menyentuh lebih dari 2 file UI (`.tsx`/`.css`) dalam satu perubahan **untuk mengubah tampilan, layout, atau styling** (bukan sekadar refactor logika, props, state, atau event handler tanpa perubahan visual);
- menambah motion/animasi, atau diminta melakukan review UI.

Untuk pekerjaan visual yang berarti:

- Panggil skill `frontend-design:frontend-design` sebelum menulis atau mengubah kode: arah estetika, tipografi, komposisi, dan menghindari tampilan generik.
- Panggil skill `web-design-guidelines` (nama lengkap di daftar skill: `anthropic-skills:web-design-guidelines`) pada hasil kerja: pemeriksaan aksesibilitas, UX, dan praktik terbaik web.

Di luar syarat di atas (mis. mengganti satu nilai token, satu kelas, teks, atau refactor logika/handler di file `.tsx` tanpa mengubah tampilan), kedua skill tidak perlu dipanggil.

Skill ini melengkapi, bukan menggantikan, aturan shadcn: keputusan visual tetap lewat token tema, varian `cva`, komponen shadcn/`@reui`, dan style yang berlaku. Jika saran skill bertentangan dengan aturan proyek ini, aturan proyek menang dan konfliknya disampaikan ke pengguna.

## Komponen: penempatan dan instalasi

Bagian ini sumber aturan inti penempatan dan instalasi komponen, termasuk **blocks**, **charts**, dan item `@reui`. Referensi CLI: https://ui.shadcn.com/docs/cli.md

**Tidak ada komponen di `packages/ui` yang dibuat atau dipasang tanpa persetujuan pengguna, apa pun jenisnya** (shadcn, `@reui`, pembungkus, domain). Ajukan dulu nama, sumber, dan alasannya, tunggu persetujuan, baru kerjakan. Persetujuan atas daftar komponen di Fase 1 (`docs/rules/project-setup.md`) berlaku untuk semua item di daftar itu, jadi jangan bertanya ulang per item. Item di luar daftar tetap perlu persetujuan sendiri.

**Penempatan**

- Semua komponen *reusable* hidup di `packages/ui/src/components`. Jangan membuat folder `apps/<app>/components`.
  - Komponen shadcn biasa: `packages/ui/src/components/<nama>.tsx`.
  - Komponen `@reui`: `packages/ui/src/components/reui/<nama>.tsx` atau bersarang dalam subfolder `packages/ui/src/components/reui/<nama>/...` (mis. `@workspace/ui/components/reui/data-grid/data-grid`). Jangan menimpa komponen shadcn dengan versi `@reui`; foldernya sengaja dipisah.
  - Komponen pembungkus/domain (komposisi khusus aplikasi yang dipakai lintas halaman atau perlu masuk katalog galeri):
    - khusus satu app: `packages/ui/src/components/domain/<app>/<nama>.tsx`, diimpor dari `@workspace/ui/components/domain/<app>/<nama>`. App lain tidak boleh mengimpornya.
    - dipakai lebih dari satu app: `packages/ui/src/components/domain/shared/<nama>.tsx`. Pindahkan dari `domain/<app>/` ke `shared/` saat app kedua membutuhkannya (dengan persetujuan).
    - Pakai komponen shadcn/`@reui` sebagai bahan; jangan taruh di file hasil CLI. Folder `domain/` adalah satu-satunya tempat file komponen *reusable* boleh dibuat manual, dan hanya setelah disetujui.
- **Pengecualian pemecahan halaman privat (`_components/`):** untuk menjaga `page.tsx` tetap ringkas dan membatasi cakupan `'use client'`, sebuah route boleh memecah bagian tampilannya ke `apps/<app>/app/<route>/_components/<nama>.tsx` **tanpa** persetujuan komponen terpisah dan tanpa masuk galeri, dengan syarat ketat:
  - hanya merakit komponen dari `@workspace/ui` (tidak membuat primitif UI baru atau elemen interaktif mentah);
  - bersifat privat untuk satu route itu saja dan **tidak boleh** diimpor oleh route lain. Begitu dibutuhkan route kedua, ajukan promosi ke `packages/ui/src/components/domain/<app>/`.
- Blok yang membawa halaman (mis. `login-05`, `dashboard-01`): komponennya masuk ke `packages/ui/src/components`, tetapi file halaman (`page.tsx`) tidak dibuat saat memakai `-c packages/ui`. Tulis halamannya di `apps/<app>/app/...` dengan mengimpor dari `@workspace/ui`, dan beri tahu pengguna file mana yang dibuat.
- File data blok (mis. `data.json`) bisa mendarat di `packages/ui/src/app/`; periksa dengan `--dry-run` dan laporkan.

**Instalasi harian (WAJIB lewat shadcn CLI dengan `-c packages/ui`)**

- Semua perintah memakai `pnpm exec shadcn`, bukan `pnpm dlx`.
- Tambah: `pnpm exec shadcn add <komponen> -c packages/ui`. Untuk `@reui`: `pnpm exec shadcn add @reui/<nama> -c packages/ui`. Blocks mis. `add dashboard-01` atau `add sidebar-07`; charts mis. `add chart` / `add chart-bar-default`.
- **`@reui` bukan npm scope:** jangan pernah menjalankan `pnpm add @reui/...` atau `npm i @reui/...` (scope npm tersebut milik publisher lain yang tidak terkait). Seluruh item `@reui` dipasang hanya lewat `shadcn` CLI.
- Jangan pakai `-c apps/<app>`. Jika CLI gagal mendeteksi project, tetap pakai `-c packages/ui`. Perintah dari MCP `shadcn` atau `reui` wajib disesuaikan: ganti pemanggil CLI-nya dengan `pnpm exec shadcn` dan tambahkan `-c packages/ui`.
- Jalankan `--dry-run` dulu untuk blok/komponen besar dan semua item `@reui`, agar daftar file dan dependensi baru (mis. `cn`, `@dnd-kit/*`, `@tanstack/react-table`, `recharts`) terlihat sebelum ditulis.
- Tambah dan update komponen hanya lewat CLI. Jangan membuat atau menyalin file komponen secara manual di `packages/ui/src/components` (kecuali `domain/`). Jangan pula mengubah manual `import { cn } from "cn"` yang dihasilkan CLI menjadi `@workspace/ui/lib/utils`.
- Item `@reui` sering menambah CSS variables semantik ke `globals.css` (seperti `--destructive-foreground`, `--info`, `--success`, `--warning`, `--invert` beserta pasangan `-foreground`). Setelah dry-run dan instalasi, periksa `git diff` pada `globals.css` dan laporkan variabel yang bertambah atau berubah.

**Kustomisasi** komponen/style yang sudah terpasang boleh, dengan urutan prioritas:

1. **Token tema** (lihat "UI & Design"). Yang dilarang di komponen dan halaman:
   - warna langsung: `#hex`, `rgb()`/`hsl()`/`oklch()`, atau kelas palet bawaan Tailwind (`bg-blue-500`, `text-gray-700`); pakai kelas token (`bg-primary`, `text-muted-foreground`);
   - nilai arbitrer: `w-[13px]`, `text-[15px]`, `rounded-[6px]`, `style={{ ... }}` untuk ukuran/warna;
   - font di luar token (`font-['Inter']`, `fontFamily` inline).

   Skala bawaan Tailwind untuk spacing dan ukuran (`p-4`, `gap-2`, `text-sm`, `h-9`) **boleh**.

   Pengecualian untuk inline style: boleh dipakai untuk nilai yang dihitung saat runtime (mis. `width: `${persen}%`` pada progress), untuk mengisi CSS variable komponen (mis. `--sidebar-width`), dan untuk merujuk token lewat `var(--nama-token)` (mis. warna chart `var(--chart-1)`). Nilai tetap yang ditulis langsung tetap dilarang.

2. **Varian** di file `packages/ui/src/components/*.tsx` memakai pola `cva` yang sudah ada, bukan class ad-hoc.
3. **Komponen pembungkus/domain** (lihat "Penempatan").

Untuk prosedur versi CLI, `--overwrite`/`--reinstall`/`apply`/`eject`, cek perubahan dengan `add --diff`, migrasi `cn`, hapus komponen, migrasi ke `packages/ui-<app>`, serta lisensi & catatan lanjutan `@reui`, baca `docs/rules/components-advanced.md`.

## Galeri komponen (`apps/galeri`)

Galeri adalah katalog semua komponen di `packages/ui`, untuk dua keperluan: pengguna meninjau dan menyetujui tampilan, dan Claude mengecek komponen yang sudah ada sebelum mengajukan yang baru.

**Selalu berlaku**

- **Wajib diperbarui** setiap kali komponen di `packages/ui` ditambah, diubah variannya, atau dihapus, dalam perubahan yang sama.
- Bukan app produk: tidak punya design system sendiri, tidak masuk "Status design system", dan tidak di-deploy ke production.
- Sebelum galeri ada, cek komponen langsung di `packages/ui/src/components`.

Baca `docs/rules/gallery.md` sebelum membuat atau mengubah `apps/galeri`.

## Implementasi tampilan: pakai komponen dasar dari galeri

Setiap implementasi tampilan (baik di `page.tsx` maupun di `_components/` privat route) memakai komponen dasar yang tampil di galeri (`apps/galeri`), yang semuanya berasal dari `packages/ui` (`@workspace/ui/components/...`, termasuk `reui/` dan `domain/`).

- Cek galeri dan `packages/ui/src/components` dulu; pakai komponen yang sudah ada untuk elemen yang sama (mis. select, table, dialog, form field).
- Jika komponen yang dibutuhkan belum ada di galeri/`packages/ui`, jangan memasang atau membuatnya sendiri. Ajukan dulu ke pengguna dengan **nama dan sumbernya** (mis. `select` dari shadcn, `data-grid`/`table` dari `@reui`; untuk komponen domain: nama dan fungsinya), tunggu persetujuan, baru pasang lewat CLI dan tambahkan ke galeri.
- Jangan membuat elemen interaktif atau semantik yang padanannya ada (atau bisa diajukan) di galeri dari tag HTML mentah atau komponen kustom dari nol, mis. `<button>`, `<input>`, `<select>`, `<textarea>`, `<table>`, `<dialog>`, badge, card, tabs.
- Tag struktural untuk layout (`div`, `section`, `main`, `header`, `nav`, `aside`, `footer`, `ul`/`li` untuk daftar sederhana) dan teks (`h1`–`h6`, `p`, `span`) boleh dipakai langsung, dengan kelas token/Tailwind.

## Registry @reui

Registry `@reui` (https://reui.io) dipakai untuk variasi komponen tambahan. Terdaftar di `packages/ui/components.json` dan `apps/<app>/components.json` setiap app (`https://reui.io/r/{style}/{name}.json`; `{style}` memakai format `<base>-<variant>`, di proyek ini `base-maia`).

- **Referensi:** https://reui.io/llms.txt (katalog, dokumentasi, aturan instalasi) dan https://reui.io/docs/mcp.
- **Jenis item:** contoh komponen gratis memakai pola nama `c-*` (otomatis menarik primitif `@reui/*` pendukungnya). Blok dan ikon premium memakai namespace `@reui` yang sama tetapi butuh lisensi; **Templates** bukan item registry (diunduh manual dari situs ReUI, tidak dipasang via CLI).
- **MCP `reui`** (server `https://mcp.reui.io`, tool `mcp__reui__*`) dipakai bersama MCP `shadcn` untuk semua pekerjaan terkait `@reui`. Jangan menebak nama item, props, atau perintah instalasi dari ingatan.
- **Alur wajib saat memakai `@reui`:** cari item lewat tool pencarian MCP → baca API/props dan contoh penggunaannya → validasi penggunaan sebelum menulis kode → ambil perintah instalasi (sesuaikan dengan `pnpm exec shadcn ... -c packages/ui`) → jalankan audit setelah memasang/menyesuaikan.
- Jika tool `mcp__reui__*` tidak tersedia atau meminta login, beri tahu pengguna (`/mcp`, pilih `reui`, ikuti sign in) alih-alih menebak. Selama MCP belum terhubung, pakai https://reui.io/llms.txt sebagai referensi sementara.
- Item bertanda `locked`/premium di hasil MCP, serta blok/ikon/template premium (butuh lisensi Pro/Ultimate): **jangan dipasang tanpa persetujuan pengguna**.

## Konvensi aplikasi, keamanan & testing

- **Batas Server vs Client (Next.js App Router):** gunakan Server Component sebagai default. Pasang `'use client'` hanya pada komponen daun (*leaf*) yang benar-benar membutuhkan state, event browser, atau hook klien (manfaatkan `_components/` agar `page.tsx` tetap bisa menjadi Server Component).
- **Validasi & mutasi data:** setiap input dari pengguna atau sumber eksternal (form, Server Action, Route Handler, query params) wajib divalidasi di sisi server menggunakan skema validasi proyek (mis. Zod) sebelum diproses atau disimpan. Tangani error secara eksplisit dan kembalikan pesan yang ramah bagi pengguna.
- **Keamanan & rahasia:** jangan membaca, mencetak isi, atau meng-commit file `.env*` selain template aman (`.env.example` / `.env.sample`). Jangan pernah melakukan hardcode secret, token, atau kredensial di dalam kode.
- **Automated testing:** bila repositori atau modul memiliki test suite (`pnpm test` atau filter per app), tulis/perbarui test untuk logika bisnis penting dan wajib lulus pada tahap verifikasi agen.

## Awal proyek (Fase 1): design system, tampilan, komponen UI & UX

Untuk app berstatus `BELUM DISETUJUI`, baca dulu `docs/rules/project-setup.md` dan ikuti proses Fase 1 hingga tuntas sebelum masuk ke Fase 2.

## Alur kerja per modul (Fase 2+): progres dan sisa pekerjaan

Di Fase 2 dan seterusnya, pengerjaan proyek (brainstorming, planning, spec, pemecahan tiket/modul, dan implementasi) menyesuaikan skill yang digunakan serta mengacu pada seluruh dokumen yang telah dibuat (termasuk hasil Fase 1). Satu modul/fitur/tiket dikerjakan sampai ditutup sebelum lanjut ke berikutnya.

Alur (tetap, tidak perlu dijelaskan ulang): `Rencana → Disetujui → Dikerjakan → Dicek → Commit → Ditutup`

**Definisi "Dicek".** Status Dicek tercapai hanya bila verifikasi agen dan verifikasi browser selesai, dan hasilnya dilaporkan apa adanya (termasuk yang gagal). Jangan menandai Dicek berdasarkan asumsi.

*Verifikasi agen (wajib dijalankan sebelum laporan):*

1. `pnpm lint`, `pnpm typecheck`, dan `pnpm build` dari root lulus (ditambah `pnpm test` bila tersedia di repo).
2. Untuk pekerjaan visual yang berarti: skill `web-design-guidelines` sudah dijalankan, dan temuannya masuk ke sisa pekerjaan.
3. Komponen di `packages/ui` yang ditambah, diubah, atau dihapus sudah tercermin di `apps/galeri`.

*Verifikasi browser (halaman diubah + galeri):*

4. Buka halaman yang diubah dan `apps/galeri` (`pnpm dev`): cek lebar HP (±375px) dan laptop (±1280px), tema terang dan gelap bila keduanya didukung, serta overlay (dialog, popover, select, tooltip) di galeri.
5. Coba langsung fungsi utama modul sesuai kriteria selesai di plan (mis. simpan, ubah, hapus data benar-benar terjadi).

*Pembagian eksekusi verifikasi browser:*

- **Jika tool/MCP browser tersedia di sesi ini:** Claude menjalankan langkah 4–5 secara langsung dan melaporkan hasilnya.
- **Jika tidak ada tool/MCP browser di sesi ini:** setelah langkah 1–3 lulus, Claude melaporkan hasil verifikasi agen dan menyertakan daftar singkat skenario yang perlu dicoba pengguna di browser. Jangan langsung `Commit` atau menandai `Dicek` sebelum pengguna mengonfirmasi hasil cek browser (kecuali pengguna secara eksplisit memilih melewati cek browser).

Baca `docs/rules/module-workflow.md` sebelum membuat atau memperbarui `docs/PROGRESS.md` atau menutup modul.

## Eksekusi plan: infokan dulu, pengguna memilih sesi

Sebelum mengeksekusi plan yang menambah/mengubah/menghapus kode atau file, **JANGAN langsung mulai**.

1. Simpan plan di `docs/plans/<id-modul>-<nama>.md` (mis. `docs/plans/M2-dashboard.md`), berisi: tujuan, path file yang ditambah/diubah/dihapus, langkah berurutan, komponen yang perlu persetujuan, dan kriteria selesai. File ini adalah serah terima: sesi baru harus bisa mengerjakannya hanya dari file ini, `CLAUDE.md`, `docs/rules/`, `docs/design-system/`, `docs/PROGRESS.md`, serta dokumen spec/PRD yang relevan.
2. Infokan singkat (maksimal 3 baris) bahwa plan siap, berisi:
   - Cakupan: file/area yang ditambah, diubah, atau dihapus, dan path file plan.
   - Pilihan sesi, dengan satu baris rekomendasi: **1. Sesi yang sama** (konteks sudah terisi, perubahan kecil/menengah) atau **2. Sesi baru** (plan besar, atau konteks sesi ini sudah panjang). Untuk sesi baru, pengguna cukup menulis: "kerjakan `docs/plans/<file>.md`".

Tunggu pilihan pengguna sebelum mengubah apa pun. Persetujuan untuk satu plan tidak berlaku untuk plan berikutnya. Setelah modul ditutup, tandai plan sebagai selesai di bagian atas filenya.

**Urutan gerbang.** Tiga gerbang ini berdiri sendiri dan tidak saling menggugurkan:

- Persetujuan komponen di `packages/ui` (lihat "Komponen: penempatan dan instalasi") **selalu** berlaku, berapa pun jumlah filenya.
- Aturan versioning (lihat "Versioning") **selalu** berlaku sesuai tingkatnya.
- Pengecualian di bawah hanya membebaskan dari langkah file plan dan pilihan sesi, bukan dari dua gerbang di atas.

**Pengecualian (langsung kerjakan tanpa file plan atau pilihan sesi):**

- **Pembuatan dokumen otomatis pasca-persetujuan diskusi Fase 1 (atau design system app baru):** sesuai aturan di "Fase proyek dan dokumen" dan `docs/rules/project-setup.md`. Eksekusi kode/token/komponen/galeri tetap menunggu pilihan sesi.
- **Perubahan sangat kecil dan mekanis:** maksimal 2 file, tanpa memasang/membuat/menghapus komponen di `packages/ui`.
- **Bugfix / hotfix terisolasi:** perbaikan bug yang akar masalahnya jelas, tidak memasang/membuat/menghapus komponen di `packages/ui` atau dependensi baru, dan tidak mengubah struktur fitur/arsitektur. Boleh menyentuh lebih dari 2 file (mis. halaman, schema validasi, action, dan komponen terkait). Setelah selesai, laporkan ringkasan diff dan hasil verifikasi (`lint`, `typecheck`, `build`, dan `test` bila ada).

**Batasan plan:** jangan merekomendasikan model atau effort. Tulis plan cukup rinci (path file, langkah, kriteria selesai) agar bisa dikerjakan model menengah tanpa menebak. Beri satu baris peringatan hanya bila ada bagian yang jelas berisiko dikerjakan tanpa penilaian mendalam (mis. keputusan arsitektur).

## Versioning (git, GitHub, dsb): jelaskan sesuai tingkat risiko

Setiap aksi versioning masuk ke salah satu dari tiga tingkat. Bila ragu, pakai tingkat yang lebih tinggi.

**Tingkat 1 — Baca-saja: langsung jalankan, tanpa penjelasan.**
`git status`, `git log`, `git diff`, `git show`, `git branch -vv`, `git remote -v`, `git fetch`, `gh pr view`/`gh pr list`.

**Tingkat 2 — Lokal dan bisa dibatalkan: 1–2 baris, lalu jalankan.**
`commit`, `branch` (buat baru), `switch`/`checkout` ke branch yang ada, `stash`/`stash pop`, `tag` lokal, `merge` fast-forward lokal.

- Sebelum menjalankan, tulis satu sampai dua baris berisi kondisi (branch aktif dan file yang berubah, dari `git status`) dan dampaknya, mis.:
  `Branch main, 3 file berubah (login-form.tsx, page.tsx, PROGRESS.md). Commit "M1: form login" — main maju 1 commit, belum di-push.`
- Saat melakukan `commit`, selalu stage file secara spesifik (`git add <file1> <file2>`)—jangan gunakan `git add -A` atau `git add .` agar file tidak terkait atau rahasia tidak ikut ter-commit.
- Tidak perlu menunggu konfirmasi, kecuali ada perubahan yang belum di-commit dan akan ikut terbawa atau tertimpa (mis. `switch` dengan working tree kotor): naikkan ke Tingkat 3.
- Commit di langkah `Commit` alur modul termasuk tingkat ini.

**Tingkat 3 — Memengaruhi remote atau sulit dibatalkan: penjelasan lengkap dan tunggu konfirmasi.**
`push`, `push --force`/`--force-with-lease`, `pull`, `merge` non-fast-forward, `rebase`, `reset` (terutama `--hard`), `checkout -- <file>`/`restore` yang membuang perubahan, `clean`, `branch -D`, hapus tag, `stash drop`/`clear`, membuat/menggabungkan/menutup PR.

- **Kondisi sekarang:** cek dulu dengan perintah Tingkat 1 dan sebutkan hasilnya: branch aktif, upstream, ahead/behind, file berubah/untracked, remote.
- **Apa yang dilakukan:** jelaskan aksinya dan alasannya.
- **Dampak setelah eksekusi:** keadaan repo sesudahnya (mis. branch X maju N commit, remote ikut berubah, fast-forward mungkin/tidak, riwayat ditulis ulang atau tidak) dan apakah bisa dibatalkan, beserta caranya.
- **Rekomendasi:** pilihan yang disarankan beserta alternatifnya. Tunggu konfirmasi pengguna.

**Semua tingkat 2 dan 3:** setelah eksekusi, verifikasi hasilnya (`git status`/`git log --oneline -n 3`) dan laporkan keadaan sebenarnya, bukan asumsi.