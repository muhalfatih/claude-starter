# Plan: Skill setup portabel + struktur paket (config, db, auth, shared)

- **Status:** Selesai (merge ke `main`, 2026-12-17)
- **Branch:** `setup-portabel` (dibuat dari `main` saat eksekusi dimulai, Tingkat 2)
- **PR:** -

## Eksekusi

- **Hemat:** sesi baru · Opus 5.5 · medium
- **Maksimal:** sesi baru · Opus 5.5 · high
- **Rekomendasi:** Hemat. Hampir semua pekerjaannya dokumen aturan yang sudah disepakati. Langkah ⚠ (aturan penggabungan config pasca-scaffold, symlink Windows ke WSL) butuh penilaian, tapi cakupannya kecil.

Untuk sesi baru: jalankan `/model`, lalu tulis "kerjakan `docs/plans/setup-portabel.md`".

## Tujuan

1. Skill `/muhalfatih-project-setup` bisa dijalankan di **folder/repo kosong** di mana pun. Skill membawa `CLAUDE.md`, `AGENTS.md`, dan `.gitignore` sendiri, tanpa bergantung pada path `.claude/skills/...` di proyek.
2. Skill dipasang **global lewat symlink** dari repo ini, sehingga perubahan skill (commit + `git pull`) langsung berlaku di semua tempat. Tanpa script.
3. Aturan struktur paket ditetapkan: `packages/config`, `packages/db`, `packages/auth`, `packages/shared`, tabel penempatan kode, dan arah dependensi.

## Keputusan yang sudah disepakati

1. **Tanpa script.** Skill hanya berisi instruksi; Claude menyalin file dengan `cp`/`diff`/`git init` dan menanyakan konflik.
2. **Struktur skill:** `SKILL.md`, `templates/` (baru), `modules/`. `templates/gitignore` tanpa titik, disalin sebagai `.gitignore`.
3. **Sumber utama:** `templates/` di skill. `CLAUDE.md` dan `AGENTS.md` di root repo starter adalah salinan template dan harus identik (dicek dengan `diff`).
4. **Pemasangan global:** symlink ke folder skill di repo ini, di Windows (`%USERPROFILE%\.claude\skills\`) dan di WSL (`~/.claude/skills/`).
5. **`komponen-lanjutan.md`** selalu dipasang ke `docs/rules/`; `CLAUDE.md` merujuk ke `docs/rules/komponen-lanjutan.md`.
6. **Konfigurasi:** ≥2 jenis konfigurasi (eslint, typescript, postcss) → satu paket `packages/config` (`@workspace/config`, subfolder per jenis). Hanya 1 jenis → paket diberi nama langsung (mis. `packages/tsconfig`). Token Tailwind v4 (`globals.css`, `themes/<app>.css`) **tetap** di `packages/ui`.
7. **`packages/db`** (`@workspace/db`): client (`server-only`), `schema/` per domain, `migrations/`, `seed.ts`, config ORM. Dibuat saat database/ORM dipilih (saat setup bila sudah dijawab di stack, atau modul pertama Fase 2).
8. **`packages/auth`** (`@workspace/auth`): `server.ts` (`server-only`), `session.ts` (`getSession`, `requireUser`, `requireRole`), `permissions.ts`, `client.ts` (subpath `./client`). Handler route, proteksi route (middleware/proxy sesuai versi Next.js), dan halaman login tetap di app. Dibuat saat library auth dipilih dan ada login.
9. **`packages/shared`** (`@workspace/shared`): dibuat saat ada logika non-UI dan non-DB yang dipakai ≥2 app/paket. Tanpa komponen React, tanpa akses DB, dikelompokkan per domain. Logika satu app tetap di `apps/<app>/lib/`; promosi ke `shared` dengan persetujuan.
10. **Arah dependensi:** `apps → auth → db`; `apps → db`, `ui`, `shared`. `db` tidak mengimpor `auth`. `ui` dan `shared` tidak mengimpor `auth`/`db`. `apps/galeri` hanya mengimpor `ui`. Server Action/Route Handler yang mengubah data memanggil `requireUser()`/`requireRole()` sebelum menyentuh `db`.

## File yang diubah/dibuat

| File | Perubahan |
| --- | --- |
| `.claude/skills/muhalfatih-project-setup/templates/CLAUDE.md` | Baru: salinan `CLAUDE.md` + perubahan di langkah 2 |
| `.claude/skills/muhalfatih-project-setup/templates/AGENTS.md` | Baru: salinan `AGENTS.md` root |
| `.claude/skills/muhalfatih-project-setup/templates/gitignore` | Baru: salinan `.gitignore` root |
| `.claude/skills/muhalfatih-project-setup/SKILL.md` | Langkah 0 Bootstrap, path relatif folder skill, pertanyaan stack, pemasangan `komponen-lanjutan.md`, penyesuaian scaffold config/db, bagian Pemeliharaan |
| `.claude/skills/muhalfatih-project-setup/modules/keamanan-lanjut.md` | Rujuk `@workspace/auth` sebagai satu-satunya tempat cek sesi/hak akses |
| `CLAUDE.md`, `AGENTS.md` (root) | Disalin dari template |
| `README.md` (root, baru) | Cara memasang skill global (symlink) dan memakainya di folder kosong |

## Langkah

1. **Branch.** `git switch -c setup-portabel` dari `main` (Tingkat 2).
2. **`templates/CLAUDE.md`** (salin dari root lalu ubah):
   - "Struktur & lingkungan": ganti `packages/eslint-config`, `packages/typescript-config` dengan `packages/config` (aturan ≥2 jenis / nama langsung), dan sebut `packages/db`, `packages/auth`, `packages/shared` sebagai paket yang dibuat saat dibutuhkan.
   - Bagian baru **"Penempatan kode & paket"** setelah "Struktur & lingkungan": tabel penempatan (UI/token → `ui`; DB → `db`; auth → `auth`; logika ≥2 app → `shared`; satu app → `apps/<app>/lib/`; config → `config`), aturan pembuatan tiap paket (keputusan 6–9), dan arah dependensi (keputusan 10). Akses DB hanya dari kode server; `DATABASE_URL` hanya dari env, `.env.example` tanpa nilai rahasia; `docker-compose.yml` di root bila DB lokal memakai Docker.
   - Rujukan `.claude/skills/muhalfatih-project-setup/modules/komponen-lanjutan.md` → `docs/rules/komponen-lanjutan.md` (keluarkan dari kalimat "tidak dipasang").
   - "Setup proyek": skill dipasang global dan bisa dijalankan di folder kosong.
3. **`templates/AGENTS.md`, `templates/gitignore`**: salin apa adanya dari root.
4. **`SKILL.md`:**
   - Kalimat pembuka: modul dan template dibaca dari **folder skill ini** (path yang ditampilkan saat skill dimuat, ditulis `<skill>/` di instruksi), bukan dari `.claude/skills/...` proyek.
   - **Bagian 0. Bootstrap** (sebelum "1. Cek keadaan"):
     - Bukan repo git → tawarkan `git init -b main` (Tingkat 2).
     - `CLAUDE.md`/`AGENTS.md`/`.gitignore` belum ada → salin dari `<skill>/templates/` (`gitignore` → `.gitignore`).
     - Sudah ada dan berbeda → tampilkan `diff`, tanyakan per file: timpa, gabung, atau lewati. Bila `CLAUDE.md` tidak punya penanda `aturan-terpasang`, minta persetujuan untuk menambahkannya.
     - Folder berisi file lain (bukan kosong) → sebutkan isinya dan minta konfirmasi sebelum lanjut.
   - Pertanyaan 4 (Stack): tanyakan juga database + ORM dan library auth bila sudah pasti; boleh dijawab "belum".
   - Tabel modul: `komponen-lanjutan.md` masuk baris "Selalu"; hapus kalimat "tidak dipasang". Tambah baris "Aturan terpasang" untuk `komponen-lanjutan.md`.
   - Semua perintah `cp`/`diff` memakai `<skill>/modules/...`.
   - ⚠ menengah. **Scaffold, penyesuaian baru:**
     - Gabungkan paket konfigurasi hasil template (`eslint-config`, `typescript-config`, dan PostCSS dari `packages/ui` bila ada) menjadi `packages/config` bila jenisnya ≥2; satu jenis → nama langsung. Perbarui semua rujukan (`package.json` dependensi, `extends` di `tsconfig.json`, impor di `eslint.config.*`, `postcss.config.*`), lalu `pnpm install`.
     - Bila struktur template berbeda dari yang diharapkan, laporkan dulu sebelum mengubah.
     - Database + ORM sudah dipilih → buat kerangka `packages/db` sesuai keputusan 7 (cek dokumentasi ORM terbaru, bukan ingatan), tambahkan `DATABASE_URL=` ke `.env.example`. Auth **tidak** dibuat saat setup.
   - Bagian 7 Mode ubah: `diff` terhadap `<skill>/modules/...`; tambahkan pembandingan `CLAUDE.md` dengan `<skill>/templates/CLAUDE.md` di luar bagian "Aturan terpasang", tunjukkan bedanya, ubah hanya dengan persetujuan.
   - **Bagian baru "Pemeliharaan (repo starter)":** saat mengubah `CLAUDE.md`/`AGENTS.md`/`.gitignore` di repo starter, ubah `templates/` lalu salin ke root; `diff` keduanya harus kosong sebelum commit.
5. **`modules/keamanan-lanjut.md`:** tambah butir: cek sesi dan hak akses hanya lewat `@workspace/auth` (`requireUser`/`requireRole`), tidak ditulis ulang di app.
6. **Root:** salin `templates/CLAUDE.md` → `CLAUDE.md`, `templates/AGENTS.md` → `AGENTS.md`. Isi bagian "Aturan terpasang" di root tetap seperti sekarang (penanda + "Belum ada").
7. **`README.md`** singkat: isi repo, cara memasang skill global, cara memakai (`mkdir proyek && cd proyek && claude` → `/muhalfatih-project-setup`), cara memperbarui (`git pull`).
8. ⚠ menengah. **Pasang symlink global** (setelah konfirmasi pengguna; menyentuh folder di luar repo):
   - WSL: `ln -s ~/claude-starter/.claude/skills/muhalfatih-project-setup ~/.claude/skills/muhalfatih-project-setup`.
   - Windows: `New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\muhalfatih-project-setup" -Target "\\wsl.localhost\Ubuntu\home\muhalfatih\claude-starter\.claude\skills\muhalfatih-project-setup"`. Junction tidak mendukung path UNC; symlink butuh Developer Mode atau admin. Bila gagal, laporkan dan tawarkan alternatif (aktifkan Developer Mode, atau salinan biasa dengan catatan harus disalin ulang setelah perubahan).
   - Catat perintah yang berhasil di `README.md`.
9. **Uji coba di folder kosong** (di WSL, mis. `~/tmp-uji-setup`): jalankan hanya Bagian 0 (bootstrap) dan Bagian 5 (pasang modul) dengan jawaban contoh (solo, lokal, 1 app `admin`), tanpa scaffold. Periksa hasilnya, lalu hapus folder uji (konfirmasi dulu).
10. **Commit** file spesifik di branch (Tingkat 2), lalu Gerbang selesai: merge ke `main` dan push sesuai Tingkat 3.

## Komponen

Tidak ada komponen UI dipakai atau dipasang.

## Kriteria selesai

- [x] `templates/` berisi `CLAUDE.md`, `AGENTS.md`, `gitignore`; `diff` dengan `CLAUDE.md`, `AGENTS.md`, `.gitignore` di root kosong.
- [x] `grep -rn "\.claude/skills" CLAUDE.md .claude/skills/muhalfatih-project-setup` tidak menemukan rujukan path skill di dalam proyek (selain contoh perintah symlink di README).
- [x] `CLAUDE.md` memuat bagian "Penempatan kode & paket" dengan tabel, aturan pembuatan `config`/`db`/`auth`/`shared`, dan arah dependensi.
- [x] `SKILL.md` memuat Bagian 0 Bootstrap, pertanyaan stack DB/auth, `komponen-lanjutan.md` di baris "Selalu", penyesuaian scaffold `packages/config` dan `packages/db`, dan bagian Pemeliharaan.
- [x] `keamanan-lanjut.md` merujuk `@workspace/auth`.
- [x] Symlink global aktif di WSL dan Windows (file skill terbaca lewat keduanya). Kemunculan `/muhalfatih-project-setup` di sesi baru dari folder lain dicek pengguna.
- [x] Uji coba folder kosong menghasilkan `.git/`, `.gitignore`, `CLAUDE.md` (aturan terpasang terisi), `AGENTS.md`, `docs/setup.md`, dan `docs/rules/` sesuai jawaban contoh termasuk `komponen-lanjutan.md`.
- [x] Commit di `setup-portabel`, merge ke `main`, push (setelah konfirmasi).
