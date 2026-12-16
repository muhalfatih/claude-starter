# Plan: Setup modular (aturan menyesuaikan jawaban scaffold)

- **Status:** Selesai (squash ke `main` sebagai `b818857`, 2026-12-16)
- **Branch:** `m0-setup-modular` (sudah dihapus)
- **PR:** -

## Eksekusi

- **Hemat:** sesi baru · Opus 5.5 · medium
- **Maksimal:** sesi baru · Opus 5.5 · high
- **Rekomendasi:** Hemat. Pekerjaannya dokumen, bukan kode, tetapi memecah aturan perlu penilaian arsitektur. Langkah ⚠ tetap butuh Opus.

Untuk sesi baru: jalankan `/model`, lalu tulis "kerjakan `docs/plans/setup-modular.md`".

## Tujuan

Starter ini menjadi kecil di awal. `CLAUDE.md` hanya berisi aturan inti. Setup proyek dijalankan lewat skill `/muhalfatih-project-setup` yang mengajukan pertanyaan, menyimpan jawabannya, lalu memasang modul aturan baku yang relevan. Proyek solo kecil menghasilkan aturan yang jauh lebih sedikit daripada proyek tim multi-app.

## Keputusan yang sudah disepakati

1. **Inti (selalu berlaku):** keamanan & rahasia, token tema, persetujuan komponen, galeri + katalog ID, aturan Server/Client, versioning Tingkat 1–3, verifikasi agen + browser (dengan pegangan bila browser gagal), skill desain.
2. **Modul aturan baku** (bukan aturan yang ditulis bebas oleh AI), dipasang sesuai jawaban.
3. **Solo vs tim:** solo memakai alur ringan; persetujuan komponen tetap wajib. Tim memakai alur lengkap saat ini.
4. **Remote vs lokal:** lihat pertanyaan 2 di bawah.
5. **Scaffold monorepo** lewat `shadcn init` (template monorepo). Stack diambil dari jawaban pengguna atau dokumen yang diberikan (PRD, spec). Perintah dan flag dicek lewat skill `shadcn` saat dijalankan, bukan dari ingatan.
6. **Galeri tetap inti.** Bagian multi-app di galeri (pemilih app, kunci tema per app) masuk modul multi-app.
7. **Model:** aturan hanya menyimpan tingkatan (ringan / menengah / berat). Saat memberi rekomendasi, Claude menampilkan nama model terbaru dan effort yang dikenal di sesi itu (mis. Sonnet, Opus beserta versinya). Nama model tidak ditulis di file aturan.
8. **Verifikasi browser tetap wajib**, ditambah pegangan: bila `pnpm dev` atau browser gagal, laporkan dan berikan skenario cek manual ke pengguna. Langkah ini tidak dilewati diam-diam.

## Pertanyaan setup (isi skill `/muhalfatih-project-setup`)

Satu topik per giliran. Pertanyaan yang jawabannya sudah ada di dokumen yang diberikan pengguna (PRD, spec) tidak ditanyakan ulang, cukup dikonfirmasi.

1. **Tim:** dikerjakan sendiri atau bersama tim?
2. **Remote:** lokal saja, atau memakai remote (GitHub)? Bila remote, kapan push & PR:
   - a. per fitur/tiket (branch & PR per fitur);
   - b. per modul (branch & PR per modul, seperti aturan sekarang);
   - c. di akhir (kerja di branch lokal, PR saat proyek/tahap selesai). Tambahkan saran push berkala ke branch tanpa PR sebagai cadangan.

   Push dan PR tetap mengikuti Tingkat 3 (penjelasan + konfirmasi) di semua opsi.
3. **App:** satu app atau lebih? Nama app-nya.
4. **Stack & dokumen:** ada PRD/spec/dokumen lain? Framework (bawaan Next.js + shadcn monorepo), package manager (bawaan pnpm).
5. **Registry tambahan:** pakai `@reui`?
6. **Data sensitif:** ada login, hak akses, pembayaran, atau data pribadi?

Jawaban disimpan di `docs/setup.md`. Setup bisa dijalankan ulang saat kebutuhan berubah (mis. solo → tim, menambah app kedua); hanya modul yang berubah yang ditambah atau diganti.

## Pemetaan jawaban → modul

| Kondisi | Modul dipasang ke `docs/rules/` |
| --- | --- |
| Selalu | `fase-1.md` (alur Fase 1 + bootstrap), `galeri.md` (inti galeri), `eksekusi.md` (tingkatan model) |
| Solo | `alur-modul-solo.md` → `docs/rules/alur-modul.md` (alur modul + git solo, ringkas) |
| Tim | `alur-modul-tim.md` → `docs/rules/alur-modul.md` (alur modul + git tim lengkap; selalu bersama `remote.md`) |
| Remote | `remote.md` (alur push/PR sesuai opsi a/b/c) |
| Lebih dari 1 app | `multi-app.md` (`domain/shared`, `packages/ui-<app>`, ID berawalan app, galeri multi-app) |
| Pakai `@reui` | `reui.md` (registry, MCP, lisensi) |
| Data sensitif | `keamanan-lanjut.md` (review wajib + `/security-review`) |
| Tidak dipasang (dibaca dari folder skill saat dibutuhkan) | `komponen-lanjutan.md` (versi CLI, `--overwrite`, hapus komponen, migrasi `cn`) |

`CLAUDE.md` mendapat bagian "Aturan terpasang" berisi satu baris rujukan per modul yang dipasang.

## File

**Ditambah**
- `.claude/skills/muhalfatih-project-setup/SKILL.md`: pertanyaan, pemetaan, langkah pemasangan, langkah scaffold.
- `.claude/skills/muhalfatih-project-setup/modules/*.md`: modul aturan baku (sumber), sesuai tabel di atas.

**Diubah**
- `CLAUDE.md`: diringkas menjadi inti (target ≤ 120 baris) + instruksi "Jika `docs/setup.md` belum ada, jalankan `/muhalfatih-project-setup` sebelum pekerjaan lain" + bagian "Aturan terpasang".

**Dihapus (isinya dipindah ke modul)**
- `docs/rules/components-advanced.md`, `docs/rules/eksekusi.md`, `docs/rules/gallery.md`, `docs/rules/module-workflow.md`, `docs/rules/project-setup.md`. Di starter, `docs/rules/` kosong sampai setup dijalankan.

**Dibuat saat setup dijalankan di proyek (bukan oleh plan ini)**
- `docs/setup.md`, `docs/rules/<modul>.md`.

## Langkah

1. Buat branch `m0-setup-modular` dari `main` (Tingkat 2).
2. ⚠ Opus 5.5: inventaris setiap bagian `CLAUDE.md` dan `docs/rules/*.md`, lalu klasifikasikan ke inti atau modul (tabel pemetaan). Catat aturan yang tertulis ganda dan tetapkan satu tempatnya. Tidak ada aturan yang hilang tanpa disebut di laporan.
3. Tulis modul di `.claude/skills/muhalfatih-project-setup/modules/`. Setiap modul berdiri sendiri: rujukannya hanya ke inti atau modul yang pasti terpasang bersamanya.
4. ⚠ Opus 5.5: pecah alur versioning menjadi varian solo (ringan) dan tim (lengkap), termasuk Gerbang selesai dengan opsi bernomor (`b78beb0`) di modul tim/remote, dan versi ringkasnya di solo.
5. Ubah `eksekusi.md` dan tabel review menjadi tingkatan (ringan / menengah / berat) tanpa nama model, ditambah aturan: "saat merekomendasikan, tampilkan nama model terbaru dan effort yang dikenal di sesi ini".
6. Tambahkan langkah bootstrap di `fase-1.md`: cek repo kosong → scaffold monorepo via `shadcn init` (cek skill `shadcn` dulu) sesuai stack dari jawaban/dokumen → lanjut diskusi Fase 1.
7. Tambahkan pegangan verifikasi browser yang gagal di inti.
8. Tulis `SKILL.md`: pertanyaan, pemetaan, cara menyalin modul, cara memperbarui bagian "Aturan terpasang", menyimpan `docs/setup.md`, dan menjalankan ulang setup.
9. Ringkas `CLAUDE.md` menjadi inti.
10. Uji kering dua profil di `$CLAUDE_JOB_DIR/tmp` (atau folder sementara lain, bukan di repo):
    - A: solo · lokal · 1 app · tanpa `@reui` · tanpa data sensitif;
    - B: tim · remote per modul · 2 app · `@reui` · data sensitif.

    Hitung baris `CLAUDE.md` + `docs/rules/` tiap profil, dan cari rujukan ke file/bagian yang tidak terpasang (`grep` nama file modul dan judul bagian).
11. Laporkan hasil uji kering, lalu commit (Tingkat 2). Push/PR mengikuti Tingkat 3.

## Komponen

Tidak ada komponen UI yang ditambah, diubah, atau dihapus. Bukan pekerjaan visual, jadi skill desain tidak dipanggil.

## Kriteria selesai

- [x] `CLAUDE.md` inti ≤ 120 baris dan memuat semua aturan inti di "Keputusan yang sudah disepakati" poin 1.
- [x] Skill `/muhalfatih-project-setup` ada, memuat 6 pertanyaan, pemetaan, dan langkah scaffold.
- [x] Semua modul di tabel pemetaan ada di `.claude/skills/muhalfatih-project-setup/modules/`.
- [x] Tidak ada nama model di file aturan; tingkatan + aturan menampilkan model terbaru tertulis di `eksekusi.md`.
- [x] Laporan inventaris menyebut ke mana setiap aturan lama dipindah; tidak ada yang hilang tanpa disebut.
- [x] Uji kering profil A menghasilkan jauh lebih sedikit baris daripada profil B (angka keduanya dilaporkan). Hasil: A 284 baris (`CLAUDE.md` 109), B 427 baris (`CLAUDE.md` 113); aturan lama 643 baris. A 33% lebih sedikit dari B dan 56% lebih sedikit dari aturan lama.
- [x] Kedua profil tidak punya rujukan ke file/bagian yang tidak terpasang.
- [x] Pegangan verifikasi browser gagal tertulis di inti.

## Catatan

- Repo starter belum punya `docs/PROGRESS.md`, jadi papan progres tidak diperbarui untuk plan ini.
- Item `KEPUTUSAN` yang muncul saat langkah 2 (mis. aturan yang ragu masuk inti atau modul) ditanyakan ke pengguna sebelum langkah 3.

## Keputusan saat eksekusi

- Alur modul dibuat dua varian (`alur-modul-solo.md`, `alur-modul-tim.md`) yang dipasang dengan nama sama `docs/rules/alur-modul.md`; aturan git dilebur ke variannya. Gerbang selesai ada di kedua varian (sumbernya ganda, perlu diperbarui bersamaan).
- Tim selalu memakai remote dengan jadwal a atau b: tanpa remote, anggota lain tidak bisa melihat atau me-review pekerjaan.
- Langkah scaffold ditaruh di `SKILL.md` (dijalankan sekali saat setup), dan `fase-1.md` hanya mencantumkannya sebagai prasyarat.
- Rujukan skill review tambahan (`mattpocock-skills:code-review`, `ponytail-review`) diringkas menjadi "skill review lain hanya bila pengguna memintanya".
