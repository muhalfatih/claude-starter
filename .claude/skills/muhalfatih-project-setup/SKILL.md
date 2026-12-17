---
name: muhalfatih-project-setup
description: Setup proyek dari starter ini. Menanyakan kebutuhan (solo/tim, remote, app, stack, @reui, data sensitif, alat mockup), memasang modul aturan yang relevan ke docs/rules/, menyimpan jawaban di docs/setup.md, lalu membuat scaffold monorepo. Gunakan saat docs/setup.md belum ada, atau saat pengguna ingin mengubah setup (mis. solo menjadi tim, menambah app kedua, mulai memakai remote).
---

# Setup Proyek

Tujuannya: aturan proyek hanya berisi yang dibutuhkan. `CLAUDE.md` memuat inti; modul aturan dipasang ke `docs/rules/` sesuai jawaban pengguna. Skill ini bisa dijalankan di folder kosong mana pun.

`<skill>/` di instruksi ini berarti **folder skill ini** (path yang ditampilkan saat skill dimuat), bukan folder di proyek. Template ada di `<skill>/templates/`, modul di `<skill>/modules/`. Keduanya teks baku: **salin apa adanya, jangan ditulis ulang atau diringkas**.

## 0. Bootstrap

Dijalankan setiap kali, sebelum bagian 1.

1. Folder berisi file selain `.git/` dan file template di bawah → sebutkan isinya dan minta konfirmasi sebelum lanjut.
2. Bukan repo git → tawarkan `git init -b main` (Tingkat 2).
3. Salin template ke root proyek bila belum ada:
   - `<skill>/templates/CLAUDE.md` → `CLAUDE.md`
   - `<skill>/templates/AGENTS.md` → `AGENTS.md`
   - `<skill>/templates/gitignore` → `.gitignore`
4. File sudah ada dan isinya berbeda dari template (untuk `CLAUDE.md`, abaikan isi di antara penanda `aturan-terpasang`) → tampilkan `diff`, lalu tanyakan per file: timpa, gabung, atau lewati. Bila `CLAUDE.md` tidak punya penanda `<!-- aturan-terpasang:mulai -->`/`<!-- aturan-terpasang:selesai -->`, minta persetujuan untuk menambahkannya.
5. Setelah `CLAUDE.md` tersalin, aturannya berlaku untuk sisa setup (Tingkat versioning, cara menjalankan perintah di WSL/nvm).

## 1. Cek keadaan

- `docs/setup.md` sudah ada → **mode ubah** (lihat bagian 7).
- Tanyakan apakah ada dokumen yang bisa dipakai (PRD, spec, catatan). Bila ada, baca dulu. Pertanyaan yang jawabannya sudah ada di dokumen cukup dikonfirmasi, tidak ditanyakan ulang.

## 2. Pertanyaan

Satu pertanyaan per giliran (boleh memakai tool pertanyaan dengan opsi). Sebutkan rekomendasi bila ada.

1. **Tim:** dikerjakan sendiri (solo) atau bersama tim?
2. **Remote:** lokal saja, atau memakai remote (mis. GitHub)? Bila remote, kapan push & PR:
   - a. per fitur/tiket;
   - b. per modul (rekomendasi untuk kebanyakan proyek);
   - c. di akhir (kerja di branch `dev`, push berkala sebagai cadangan, PR saat tahap/proyek selesai).

   Untuk **tim**, remote wajib dan jadwalnya a atau b. Bila tim menjawab lokal atau c, jelaskan alasannya (anggota lain tidak bisa melihat dan me-review pekerjaan) dan minta pilihan ulang.
3. **App:** satu app atau lebih? Nama tiap app (huruf kecil, mis. `admin`) dan, bila lebih dari satu, kode 3 huruf (mis. `ADM`).
4. **Stack:** bawaan starter adalah Next.js + shadcn (preset dari `components.json`) dalam monorepo pnpm + Turborepo. Tanyakan apakah stack itu dipakai, plus teknologi lain yang sudah pasti: **database + ORM** (mis. PostgreSQL + Drizzle), **library auth** (mis. Better Auth), deploy. Boleh dijawab "belum"; pilihan itu lalu diputuskan di Fase 2. Bila framework atau UI library berbeda dari bawaan, beri tahu bahwa aturan inti dirancang untuk Next.js + shadcn dan penyesuaiannya perlu diajukan dulu sebelum dilanjutkan.
5. **`@reui`:** pakai registry `@reui` untuk variasi komponen tambahan?
6. **Data sensitif:** ada login, hak akses, pembayaran, atau data pribadi?
7. **Alat mockup:** di mana opsi desain dan mockup semua halaman dibuat saat Fase 1 (dipakai untuk semua app):
   - `artifact`: Artifact Claude, halaman HTML dengan link (rekomendasi bila belum punya alat desain);
   - `figma`: lewat MCP Figma, butuh akun Figma;
   - `wonder`: lewat MCP Wonder, butuh akun Wonder;
   - `pencil`: file `.pen` di repo, butuh aplikasi Pencil.

   Sebutkan hanya alat yang MCP-nya tersedia di sesi ini.

## 3. Pemetaan jawaban → modul

| Kondisi | Modul |
| --- | --- |
| Selalu | `fase-1.md`, `galeri.md`, `eksekusi.md`, `komponen-lanjutan.md` |
| Solo | `alur-modul-solo.md`, dipasang sebagai `alur-modul.md` |
| Tim | `alur-modul-tim.md`, dipasang sebagai `alur-modul.md` (selalu bersama `remote.md`) |
| Remote | `remote.md` |
| Lebih dari 1 app | `multi-app.md` |
| Pakai `@reui` | `reui.md` |
| Data sensitif | `keamanan-lanjut.md` |

Hanya satu varian `alur-modul` yang dipasang.

## 4. Konfirmasi

Tampilkan ringkasan jawaban, daftar modul yang akan dipasang, dan file yang akan dibuat/diubah. Tunggu persetujuan pengguna.

## 5. Pasang

1. Buat `docs/rules/` dan salin modul terpilih: `cp <skill>/modules/<modul>.md docs/rules/`. Varian alur modul disalin dengan nama tujuan `docs/rules/alur-modul.md`.
2. Tulis `docs/setup.md`:

   ```markdown
   # Setup proyek

   Dibuat: <YYYY-MM-DD> · Diubah: <YYYY-MM-DD>

   - Tim: solo | tim
   - Remote: lokal | remote (<host>), jadwal a | b | c
   - App: <nama> [(<KODE>)], ...
   - Stack: <ringkasan>
   - Dokumen acuan: <path atau "-">
   - @reui: ya | tidak
   - Data sensitif: ya | tidak
   - Alat mockup: artifact | figma | wonder | pencil

   ## Modul terpasang
   - <modul>.md
   ```

3. Isi bagian "Aturan terpasang" di `CLAUDE.md`, di antara penanda `<!-- aturan-terpasang:mulai -->` dan `<!-- aturan-terpasang:selesai -->`, satu baris per modul dengan urutan tabel di bagian 3:

   ```markdown
   - `docs/rules/fase-1.md`: alur Fase 1 (diskusi design system, peta halaman, opsi desain & mockup, dokumen fondasi, transisi ke Fase 2).
   - `docs/rules/galeri.md`: galeri komponen, layout `sidebar-01` + pemilih app, tema galeri, format ID dan katalog.
   - `docs/rules/eksekusi.md`: tingkatan model, menyusun bagian Eksekusi, memilih sesi, subagent.
   - `docs/rules/komponen-lanjutan.md`: versi CLI shadcn, perintah penimpa, migrasi `cn`, hapus komponen.
   - `docs/rules/alur-modul.md`: papan progres, sisa pekerjaan, git, code review, Gerbang selesai (varian solo/tim).
   - `docs/rules/remote.md`: jadwal push & PR.
   - `docs/rules/multi-app.md`: app kedua dst., domain bersama, ID berawalan app, galeri multi-app, `packages/ui-<app>`.
   - `docs/rules/reui.md`: registry `@reui`, MCP, lisensi.
   - `docs/rules/keamanan-lanjut.md`: review wajib dan aturan data sensitif.
   ```

   Tulis hanya baris modul yang dipasang.

## 6. Scaffold monorepo

Dijalankan bila `apps/` atau `packages/ui` belum ada. Ikuti cara menjalankan perintah di `CLAUDE.md` (nvm, WSL).

1. Panggil skill `shadcn` dan cari cara membuat monorepo (template monorepo `shadcn init`) untuk versi CLI saat ini. Jangan mengambil perintah atau flag dari ingatan.
2. Tampilkan rencana: perintah, preset (`style`, font, ikon dari aturan inti), struktur yang dihasilkan, dan penyesuaian sesudahnya. Tunggu konfirmasi.
3. Jalankan, lalu sesuaikan dengan aturan inti:
   - nama app hasil template diganti menjadi `apps/<app>` sesuai jawaban 3 (satu folder per app);
   - `shadcn` sebagai devDependency root dengan versi persis (`pnpm add -D -w -E shadcn@latest`), laporkan versinya;
   - buat `packages/ui/src/styles/themes/<app>.css` (hanya selector `[data-app="<app>"]` dan pasangan gelapnya, masih kosong), lalu root layout tiap app mengimpor `globals.css` lalu `themes/<app>.css` dan memberi `<html data-app="<app>">`;
   - bila `@reui` dipakai, daftarkan registry `@reui` di `packages/ui/components.json` dan `components.json` tiap app (format di `docs/rules/reui.md`);
   - **paket konfigurasi** (lihat "Penempatan kode & paket" di `CLAUDE.md`): bila ada ≥2 jenis konfigurasi (mis. `eslint-config`, `typescript-config`, dan konfigurasi PostCSS di `packages/ui`), gabungkan menjadi `packages/config` (`@workspace/config`) dengan subfolder `eslint/`, `typescript/`, `postcss/` dan `exports` per subpath. Satu jenis saja → nama langsung (mis. `packages/tsconfig`). Perbarui semua rujukan: dependensi di `package.json`, `extends` di `tsconfig.json`, impor di `eslint.config.*` dan `postcss.config.*`. Token Tailwind tetap di `packages/ui`. Bila struktur hasil template berbeda dari perkiraan ini, laporkan dulu dan tunggu konfirmasi sebelum mengubah;
   - **database** sudah dipilih di jawaban 4 → buat kerangka `packages/db` (`@workspace/db`) sesuai "Penempatan kode & paket": client, `schema/`, config ORM, skrip migrasi/seed. Cek dokumentasi ORM terbaru (bukan ingatan), dan tambahkan nama variabel `DATABASE_URL=` tanpa nilai ke `.env.example`. `packages/auth` dan `packages/shared` **tidak** dibuat saat setup.
4. Jalankan `pnpm install`, `pnpm lint`, `pnpm typecheck`, `pnpm build` dari root dan laporkan hasilnya apa adanya.
5. `apps/galeri` **tidak** dibuat di sini; galeri dirakit di plan fondasi (`docs/rules/galeri.md`).

## 7. Mode ubah

1. Tampilkan isi `docs/setup.md` dan tanyakan apa yang berubah. Ajukan hanya pertanyaan yang terdampak.
2. Hitung modul yang ditambah dan dilepas.
3. Sebelum menimpa atau melepas modul yang sudah ada, bandingkan dengan sumbernya (`diff docs/rules/<modul>.md <skill>/modules/<sumber>.md`; untuk `alur-modul.md`, sumbernya varian yang tercatat di `docs/setup.md`). Bila berbeda, tunjukkan perbedaannya; perubahan `docs/rules/` hanya dengan persetujuan pengguna.
   Bandingkan juga `CLAUDE.md`, `AGENTS.md`, `.gitignore` dengan `<skill>/templates/` (untuk `CLAUDE.md`, di luar bagian "Aturan terpasang"). Bila template lebih baru, tunjukkan perbedaannya dan ubah hanya dengan persetujuan.
4. Perbarui `docs/rules/`, `docs/setup.md` (tanggal diubah, jawaban, modul), dan bagian "Aturan terpasang" di `CLAUDE.md`.
5. Menambah app: catat app baru dengan status `BELUM DISETUJUI` di `docs/PROGRESS.md` (bila sudah ada), buat foldernya mengikuti pola app pertama setelah dikonfirmasi, lalu jalankan Fase 1 untuk app itu.

## 8. Selesai

- Commit hasil setup ke `main` (Tingkat 2), stage file secara spesifik. Untuk jadwal remote c, commit ke `dev` (buat dari `main` bila belum ada). Push mengikuti Tingkat 3.
- Laporkan modul yang dipasang, jumlah baris `CLAUDE.md` + `docs/rules/`, dan hasil scaffold.
- Lanjutkan ke diskusi Fase 1 (`docs/rules/fase-1.md`).

## Pemeliharaan (repo starter)

Berlaku hanya di repo sumber skill ini (`claude-starter`), bukan di proyek hasil setup.

- `<skill>/templates/` adalah sumber utama. Saat mengubah `CLAUDE.md`, `AGENTS.md`, atau `.gitignore`, ubah template dulu lalu salin ke root repo starter.
- Sebelum commit, `diff` template dan salinan di root harus kosong (kecuali blok AGENTS.md yang ditulis ulang `next dev`, bila ada).
- Skill dipasang global lewat symlink ke folder ini (lihat `README.md`), jadi perubahan berlaku di semua proyek setelah di-commit dan `git pull`.
