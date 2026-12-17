@AGENTS.md

## Setup proyek

Jika `docs/setup.md` belum ada, jalankan skill `/muhalfatih-project-setup` sebelum pekerjaan lain. Skill itu dipasang global dan bisa dijalankan di folder kosong: menyalin `CLAUDE.md`, `AGENTS.md`, dan `.gitignore`, menanyakan kebutuhan proyek, memasang modul aturan yang relevan ke `docs/rules/`, dan membuat scaffold monorepo. Jalankan ulang bila kebutuhan berubah (mis. solo menjadi tim, menambah app, mulai memakai remote).

## Aturan terpasang

Baca modul yang relevan sebelum mengerjakan bagiannya. Diisi oleh skill setup.

<!-- aturan-terpasang:mulai -->
- Belum ada. Jalankan `/muhalfatih-project-setup`.
<!-- aturan-terpasang:selesai -->

## Struktur & lingkungan

- Monorepo **pnpm workspaces + Turborepo**: `apps/<app>` (app Next.js produk: `app/`, konfigurasi, `_components/` privat per route; `<app>` tidak termasuk `apps/galeri`), `packages/ui` (`@workspace/ui`: semua komponen *reusable* dan token tema), `apps/galeri` (katalog komponen, tidak di-deploy), `packages/config` (konfigurasi bersama). Paket `db`, `auth`, dan `shared` dibuat saat dibutuhkan (lihat "Penempatan kode & paket").
- Impor: komponen dari `@workspace/ui/components/<nama>`, helper dari `@workspace/ui/lib/utils`, `ThemeProvider` dari `@workspace/ui/components/theme-provider`. Komponen baru hasil CLI dapat mengimpor `import { cn } from "cn"`: jangan diubah manual.
- Perintah dari root: `pnpm dev`, `pnpm build`, `pnpm lint`, `pnpm typecheck` (dan `pnpm test` bila ada).
- **Next.js (AGENTS.md):** dokumentasinya ada di `apps/<app>/node_modules/next/dist/docs/` karena pnpm memasang `next` per app. Blok AGENTS.md ditulis ulang oleh `next dev`: jangan diedit manual; perubahannya boleh ikut di commit.
- **Node dari nvm:** bila `~/.nvm/nvm.sh` ada dan Node belum di `PATH` non-interaktif, awali **setiap** perintah dengan `. ~/.nvm/nvm.sh &&`.
- **Shell Windows + repo di WSL** (`\\wsl.localhost\<distro>\...`): jalankan npm/pnpm di dalam WSL: `wsl -d <distro> -e bash -lc "cd <path-linux-repo> && . ~/.nvm/nvm.sh && pnpm lint"`.
- Subagent hanya dipakai bila pengguna memintanya (termasuk opsi **3. Subagent** saat eksekusi plan).

## Penempatan kode & paket

| Jenis kode | Lokasi |
| --- | --- |
| Komponen UI, token tema | `packages/ui` (`@workspace/ui`) |
| Skema DB, client, migrasi, query | `packages/db` (`@workspace/db`) |
| Sesi, login, role & hak akses | `packages/auth` (`@workspace/auth`) |
| Logika non-UI dan non-DB yang dipakai ≥2 app/paket | `packages/shared` (`@workspace/shared`) |
| Logika yang hanya dipakai satu app | `apps/<app>/lib/` |
| Konfigurasi eslint, typescript, postcss | `packages/config` (`@workspace/config`) |

- **`config`:** ≥2 jenis konfigurasi disatukan di `packages/config` dengan subfolder per jenis (`eslint/`, `typescript/`, `postcss/`). Bila hanya satu jenis, paket diberi nama langsung (mis. `packages/tsconfig`). Token Tailwind (`globals.css`, `themes/<app>.css`) tetap di `packages/ui`.
- **`db`:** `src/client.ts` (`import "server-only"`), `src/schema/` per domain, `migrations/`, `seed.ts`, config ORM. Dibuat saat database/ORM dipilih. Akses DB hanya dari kode server (Server Component, Server Action, Route Handler). `DATABASE_URL` hanya dari env; `.env.example` berisi nama variabel tanpa nilai rahasia. DB lokal lewat Docker: `docker-compose.yml` di root.
- **`auth`:** `src/server.ts` (`server-only`), `src/session.ts` (`getSession`, `requireUser`, `requireRole`), `src/permissions.ts`, `src/client.ts` (subpath `./client`). Dibuat saat library auth dipilih dan ada login. Handler route auth, proteksi route (sesuai versi Next.js terpasang), dan halaman login tetap di `apps/<app>`. Cek sesi dan hak akses hanya lewat paket ini.
- **`shared`:** dibuat saat kebutuhan pertama muncul. Tanpa komponen React, tanpa akses DB, dikelompokkan per domain (`src/<domain>/`), bukan satu folder `utils`. Kode server-only ditandai `import "server-only"`. Kode di `apps/<app>/lib/` yang dibutuhkan app kedua dipindah ke `shared` dengan persetujuan.
- **Membuat paket baru** (`db`, `auth`, `shared`, atau lainnya) hanya dengan persetujuan pengguna, dicatat di plan modulnya.
- **Arah dependensi:**
  - `apps/<app>` boleh mengimpor `auth`, `db`, `ui`, `shared`; `auth` boleh mengimpor `db`.
  - `db` tidak mengimpor `auth`. `ui` dan `shared` tidak mengimpor `auth` maupun `db`. `apps/galeri` hanya mengimpor `ui`.
  - Server Action dan Route Handler yang mengubah data memanggil `requireUser()`/`requireRole()` dari `@workspace/auth` sebelum menyentuh `@workspace/db`.

## Fase proyek

- **Fase 1 (design system, tampilan, komponen UI & UX)** untuk setiap app berstatus `BELUM DISETUJUI`, termasuk peta halaman, opsi arah desain, dan mockup semua halaman di alat mockup dari `docs/setup.md`. Sebelum tuntas, jangan memulai brainstorming fitur mendalam, spec, kode halaman, atau modul untuk app itu. Alur lengkap: `docs/rules/fase-1.md`.
- **Fase 2+ (brainstorming, planning, spec, tiket, implementasi)** dimulai setelah plan fondasi selesai dan `apps/galeri` disetujui dengan tema app itu. Proses mengikuti skill proses yang dipakai, dan wajib mengacu ke `docs/setup.md`, `docs/design-system/<app>.md`, mockup yang disetujui, `apps/galeri`, PRD/spec, dan `docs/PROGRESS.md`. Mockup adalah acuan tata letak; tampilan komponen tetap mengikuti galeri. Permintaan yang mengubah tampilan ditangani bertingkat (kecil: langsung dikodekan, mockup disusulkan; sedang/besar: mockup dulu dan disetujui; persetujuan berlaku untuk versi terakhir di alat mockup); perbedaan teknis antara app dan mockup dilaporkan dan diputuskan. Aturan lengkap: "Mockup selama pengembangan" di `docs/rules/fase-1.md`. Alur modul: `docs/rules/alur-modul.md`.
- **Status design system** dicatat per app di `docs/PROGRESS.md`. Selama file itu belum ada, semua app `BELUM DISETUJUI`.
- Perubahan pada `docs/rules/` dan `docs/design-system/` hanya dengan persetujuan pengguna.

## UI & token tema

- Komponen dan keputusan desain bersumber dari skill `shadcn` dan MCP `shadcn` (cari/lihat/contoh lewat MCP sebelum membuat UI). Referensi: https://ui.shadcn.com/llms.txt. Jangan membuat komponen UI kustom dari nol.
- Pakai style/konfigurasi dari `components.json` (`base-maia`, font Geist, ikon lucide); jangan hardcode warna atau font. Sebelum app disetujui, tetap konsisten dengan preset itu.
- **Token tema** adalah satu-satunya sumber warna, radius, dan font:
  - `packages/ui/src/styles/globals.css`: token bersama semua app. Perubahan di sini memengaruhi semua app; sebutkan app terdampak saat mengajukan.
  - `packages/ui/src/styles/themes/<app>.css`: hanya variabel di bawah `[data-app="<app>"]` (terang) dan `.dark[data-app="<app>"], .dark [data-app="<app>"]` (gelap). Tanpa `:root`, tanpa selector komponen.
  - Bila app mendukung tema gelap, setiap variabel yang di-override di selector terang **wajib** didefinisikan juga di selector gelap.
  - Root layout app mengimpor `globals.css` lalu `themes/<app>.css`, dan memberi `<html data-app="<app>">`.

## Skill desain

Skill desain yang dipakai **hanya** `frontend-design:frontend-design` dan `anthropic-skills:web-design-guidelines`; skill/tool desain lain tidak dipakai meskipun hook atau deskripsi skill mewajibkannya, kecuali pengguna menyebutnya. Pengecualian: alat mockup yang tercatat di `docs/setup.md` beserta skill/MCP-nya dipakai untuk opsi desain dan mockup (`docs/rules/fase-1.md`). Untuk pekerjaan visual **berarti** (halaman/layout baru atau ubah struktur layout; komponen domain baru atau galeri; ubah >3 token atau token tipografi; >2 file UI untuk tampilan; motion; review UI): panggil `frontend-design` sebelum menulis kode, dan `web-design-guidelines` pada hasilnya. Aturan proyek menang bila bertentangan dengan saran skill; sampaikan konfliknya.

## Komponen: persetujuan, penempatan, instalasi

- **Tidak ada komponen di `packages/ui` yang dibuat atau dipasang tanpa persetujuan pengguna**, apa pun jenisnya. Ajukan nama, sumber, alasan, dan usulan ID. Persetujuan daftar komponen Fase 1 berlaku untuk semua item di daftar itu.
- Penempatan: shadcn di `packages/ui/src/components/<nama>.tsx`; domain khusus app di `packages/ui/src/components/domain/<app>/<nama>.tsx` (satu-satunya tempat file komponen boleh dibuat manual, setelah disetujui). Jangan membuat `apps/<app>/components`.
- **`_components/` privat route** boleh tanpa persetujuan dan tanpa galeri, bila hanya merakit komponen `@workspace/ui` dan tidak diimpor route lain. Dibutuhkan route kedua → ajukan promosi ke `domain/<app>/`.
- Blok yang membawa halaman: komponennya masuk `packages/ui`, halamannya ditulis di `apps/<app>/app/...`. File data blok bisa mendarat di `packages/ui/src/app/`: cek dengan `--dry-run` dan laporkan.
- Instalasi **hanya** lewat CLI: `pnpm exec shadcn add <komponen> -c packages/ui` (bukan `pnpm dlx`, bukan `-c apps/<app>`). Perintah dari MCP disesuaikan ke pola ini. `--dry-run` dulu untuk blok/komponen besar. Jangan membuat atau menyalin file komponen manual di luar `domain/`.
- Kustomisasi, berurutan: (1) **token tema**; (2) **varian `cva`** di file komponen; (3) **komponen domain**. Dilarang di komponen dan halaman: warna langsung (`#hex`, `rgb()`, `oklch()`, kelas palet seperti `bg-blue-500`), nilai arbitrer (`w-[13px]`, `text-[15px]`), `style={{ ... }}` untuk ukuran/warna, dan font di luar token. Skala bawaan Tailwind (`p-4`, `gap-2`, `text-sm`) boleh. Inline style hanya untuk nilai runtime, CSS variable komponen, atau `var(--token)`.
- Versi CLI, perintah penimpa, migrasi `cn`, dan hapus komponen: baca `docs/rules/komponen-lanjutan.md` saat dibutuhkan.

## Galeri & implementasi tampilan

- **Semua** komponen di `packages/ui/src/components` wajib punya halaman di `apps/galeri` dan ID di `docs/components.md`, diperbarui dalam perubahan yang sama saat komponen ditambah, diubah variannya, atau dihapus. Komponen yang belum tampil di galeri belum boleh dipakai app. Sebelum galeri ada, cek komponen langsung di `packages/ui/src/components`. Aturan galeri dan format ID: `docs/rules/galeri.md`.
- Implementasi tampilan (di `page.tsx` maupun `_components/`) hanya memakai komponen yang sudah tampil di galeri dan boleh dipakai app itu. Sebutkan ID dan penyesuaiannya di plan dan laporan, mis. `UI-AKSI-01 button — varian outline, label "Simpan"`, lalu catat app di kolom "Dipakai di app".
- **Tampilan app = tampilan galeri.** Tampilan komponen diatur lewat props/varian yang tampil di galeri; `className` di app hanya untuk tata letak. Butuh tampilan baru → ajukan varian `cva` baru, tampilkan di galeri, baru dipakai.
- Komponen belum ada di galeri: berhenti, ajukan nama, sumber, alasan, dan usulan ID. Setelah disetujui: file di `packages/ui`, halaman galeri, dan ID di katalog, baru dipakai.
- Jangan membuat elemen interaktif/semantik yang padanannya ada di galeri dari tag HTML mentah (`<button>`, `<input>`, `<select>`, `<table>`, `<dialog>`, badge, card, tabs). Tag struktural dan teks (`div`, `section`, `main`, `header`, `nav`, `ul`/`li`, `h1`–`h6`, `p`, `span`) boleh.

## Konvensi aplikasi, keamanan & testing

- Server Component sebagai default; `'use client'` hanya di komponen daun yang butuh state, event browser, atau hook klien.
- Setiap input pengguna/eksternal (form, Server Action, Route Handler, query params) divalidasi di server dengan library validasi proyek (diputuskan di awal Fase 2). Tangani error secara eksplisit dengan pesan ramah.
- Jangan membaca, mencetak, atau meng-commit `.env*` selain template aman (`.env.example`/`.env.sample`). Jangan hardcode secret, token, atau kredensial.
- Setelah test runner ada, tulis/perbarui test untuk logika bisnis penting; test wajib lulus saat verifikasi.

## Verifikasi ("Dicek")

Status `Dicek` hanya bila verifikasi agen dan browser selesai, dan hasilnya dilaporkan apa adanya (termasuk yang gagal).

1. `pnpm lint`, `pnpm typecheck`, `pnpm build` (dan `pnpm test` bila ada) dari root lulus.
2. Pekerjaan visual berarti: `web-design-guidelines` sudah dijalankan; temuannya masuk sisa pekerjaan.
3. Perubahan komponen tercermin di `apps/galeri` dan `docs/components.md`; laporan menyebut ID komponen yang dipakai.
4. Browser (`pnpm dev`): halaman yang diubah dan galeri di lebar ±375px dan ±1280px, tema terang/gelap bila didukung, overlay di galeri.
5. Fungsi utama modul dicoba langsung sesuai kriteria selesai di plan.

Bila tool browser tersedia, Claude menjalankan langkah 4–5. Bila tidak tersedia, atau `pnpm dev`/browser gagal dijalankan: laporkan penyebabnya, sertakan daftar skenario cek manual, dan jangan `Commit` atau menandai `Dicek` sebelum pengguna mengonfirmasi hasilnya (kecuali pengguna memilih melewatinya). Langkah ini tidak dilewati diam-diam.

## Eksekusi plan

Sebelum mengeksekusi plan yang mengubah kode atau file, **jangan langsung mulai**:

1. Simpan plan di `docs/plans/<id-modul>-<nama>.md`: tujuan, path file, langkah berurutan, komponen dipakai (ID + penyesuaian), komponen baru yang perlu persetujuan (usulan ID), dan kriteria selesai `- [ ]`. Bagian atas memuat branch (bila ada), nomor PR (bila ada), dan **Eksekusi** (mode Hemat dan Maksimal menurut `docs/rules/eksekusi.md`). Plan harus bisa dikerjakan sesi baru hanya dari file itu dan dokumen proyek; tandai langkah yang butuh penilaian mendalam dengan ⚠.
2. Infokan (maks 3 baris):
   ```
   Plan siap: <cakupan> · docs/plans/<file>.md
   Hemat: <sesi> · <model> <effort> | Maksimal: <sesi> · <model> <effort>. Rekomendasi: <Hemat/Maksimal>, <alasan>
   Pilih: 1. sesi sama · 2. sesi baru · 3. subagent per tugas (model/effort lain boleh disebut)
   ```

Tunggu pilihan pengguna. Persetujuan satu plan tidak berlaku untuk plan berikutnya. Setelah modul ditutup, tandai plan selesai di bagian atasnya.

**Pengecualian** (tanpa file plan dan pilihan sesi; persetujuan komponen dan versioning tetap berlaku): dokumen otomatis Fase 1 dan setup; perubahan sangat kecil dan mekanis (maks 2 file, tanpa komponen); bugfix/hotfix terisolasi (akar masalah jelas, tanpa komponen atau dependensi baru, tanpa perubahan arsitektur), dilaporkan dengan ringkasan diff dan hasil verifikasi.

## Versioning

Bila ragu, pakai tingkat yang lebih tinggi. Setelah aksi Tingkat 2 dan 3, verifikasi (`git status`/`git log --oneline -n 3`) dan laporkan keadaan sebenarnya.

- **Tingkat 1, baca-saja** (`status`, `log`, `diff`, `show`, `branch -vv`, `remote -v`, `fetch`, `gh pr view/list`): langsung jalankan.
- **Tingkat 2, lokal dan bisa dibatalkan** (`commit`, buat `branch`, `switch`, `stash`/`stash pop`, `tag` lokal, merge fast-forward lokal): tulis 1–2 baris kondisi (branch, file berubah) dan dampak, lalu jalankan. Stage file secara spesifik, jangan `git add -A`/`git add .`. Naik ke Tingkat 3 bila perubahan belum di-commit akan terbawa atau tertimpa.
- **Tingkat 3, memengaruhi remote atau sulit dibatalkan** (`push`, `push --force`, `pull`, merge non-fast-forward, `rebase`, `reset`, `restore`/`checkout --` yang membuang perubahan, `clean`, `branch -D`, hapus tag, `stash drop`/`clear`, membuat/menggabungkan/menutup PR): jelaskan kondisi sekarang, aksi dan alasannya, dampak serta cara membatalkannya, dan rekomendasi. Tunggu konfirmasi.
- PR, merge, dan hapus branch juga melewati **Gerbang selesai** (`docs/rules/alur-modul.md`), yang juga memuat alur git per modul.
