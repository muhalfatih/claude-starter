---
name: muhalfatih-project-setup
description: Setup proyek dari starter ini. Menanyakan kebutuhan (solo/tim, remote, app, stack, @reui, data sensitif, alat mockup), memasang modul aturan yang relevan ke docs/rules/, menyimpan jawaban di docs/setup.md, lalu membuat scaffold monorepo. Gunakan saat docs/setup.md belum ada, atau saat pengguna ingin mengubah setup (mis. solo menjadi tim, menambah app kedua, mulai memakai remote).
---

# Setup Proyek

Tujuannya: aturan proyek hanya berisi yang dibutuhkan. `CLAUDE.md` memuat inti; modul aturan dipasang ke `docs/rules/` sesuai jawaban pengguna. Modul adalah teks baku di `.claude/skills/muhalfatih-project-setup/modules/`; **salin apa adanya, jangan ditulis ulang atau diringkas**.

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
4. **Stack:** bawaan starter adalah Next.js + shadcn (preset dari `components.json`) dalam monorepo pnpm + Turborepo. Tanyakan apakah stack itu dipakai, plus teknologi lain yang sudah pasti (mis. database, auth, deploy). Bila framework atau UI library berbeda dari bawaan, beri tahu bahwa aturan inti dirancang untuk Next.js + shadcn dan penyesuaiannya perlu diajukan dulu sebelum dilanjutkan.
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
| Selalu | `fase-1.md`, `galeri.md`, `eksekusi.md` |
| Solo | `alur-modul-solo.md`, dipasang sebagai `alur-modul.md` |
| Tim | `alur-modul-tim.md`, dipasang sebagai `alur-modul.md` (selalu bersama `remote.md`) |
| Remote | `remote.md` |
| Lebih dari 1 app | `multi-app.md` |
| Pakai `@reui` | `reui.md` |
| Data sensitif | `keamanan-lanjut.md` |

Hanya satu varian `alur-modul` yang dipasang. `komponen-lanjutan.md` tidak dipasang: `CLAUDE.md` merujuk langsung ke filenya di folder skill.

## 4. Konfirmasi

Tampilkan ringkasan jawaban, daftar modul yang akan dipasang, dan file yang akan dibuat/diubah. Tunggu persetujuan pengguna.

## 5. Pasang

1. Buat `docs/rules/` dan salin modul terpilih: `cp .claude/skills/muhalfatih-project-setup/modules/<modul>.md docs/rules/`. Varian alur modul disalin dengan nama tujuan `docs/rules/alur-modul.md`.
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
   - bila `@reui` dipakai, daftarkan registry `@reui` di `packages/ui/components.json` dan `components.json` tiap app (format di `docs/rules/reui.md`).
4. Jalankan `pnpm install`, `pnpm lint`, `pnpm typecheck`, `pnpm build` dari root dan laporkan hasilnya apa adanya.
5. `apps/galeri` **tidak** dibuat di sini; galeri dirakit di plan fondasi (`docs/rules/galeri.md`).

## 7. Mode ubah

1. Tampilkan isi `docs/setup.md` dan tanyakan apa yang berubah. Ajukan hanya pertanyaan yang terdampak.
2. Hitung modul yang ditambah dan dilepas.
3. Sebelum menimpa atau melepas modul yang sudah ada, bandingkan dengan sumbernya (`diff docs/rules/<modul>.md .claude/skills/muhalfatih-project-setup/modules/<sumber>.md`; untuk `alur-modul.md`, sumbernya varian yang tercatat di `docs/setup.md`). Bila berbeda, tunjukkan perbedaannya; perubahan `docs/rules/` hanya dengan persetujuan pengguna.
4. Perbarui `docs/rules/`, `docs/setup.md` (tanggal diubah, jawaban, modul), dan bagian "Aturan terpasang" di `CLAUDE.md`.
5. Menambah app: catat app baru dengan status `BELUM DISETUJUI` di `docs/PROGRESS.md` (bila sudah ada), buat foldernya mengikuti pola app pertama setelah dikonfirmasi, lalu jalankan Fase 1 untuk app itu.

## 8. Selesai

- Commit hasil setup ke `main` (Tingkat 2), stage file secara spesifik. Untuk jadwal remote c, commit ke `dev` (buat dari `main` bila belum ada). Push mengikuti Tingkat 3.
- Laporkan modul yang dipasang, jumlah baris `CLAUDE.md` + `docs/rules/`, dan hasil scaffold.
- Lanjutkan ke diskusi Fase 1 (`docs/rules/fase-1.md`).
