# Alur Modul (Solo): Progres, Sisa Pekerjaan, Git & Gerbang

Dibaca saat membuat/memperbarui `docs/PROGRESS.md`, mengelola modul, dan sebelum merge atau hapus branch.

## Awal Fase 2

- Dimulai setelah plan fondasi ditutup dan galeri disetujui (`docs/rules/fase-1.md`).
- Brainstorming, planning, dan spec memakai skill proses yang sesuai (mis. `superpowers:brainstorming`, `superpowers:writing-plans`), mengacu ke `docs/design-system/<app>.md`, `apps/galeri`, dan `docs/setup.md`.
- Sebelum modul pertama, putuskan bersama pengguna **test runner** dan **library validasi** (mis. Vitest dan Zod), catat di PRD/spec, dan masukkan pemasangannya ke plan modul pertama.

## `docs/PROGRESS.md`

Berisi "Status design system" (`APP  STATUS`, mis. `admin  DISETUJUI`) dan papan progres yang diperbarui setiap status berubah:

```text
MODUL            STATUS         SISA
M0 Foundation    [x] Ditutup    -
M1 Dashboard     [~] Dicek      WAJIB:1  KEPUTUSAN:1  TUNDA:2
```

Penanda: `[ ]` Antre / Rencana / Disetujui · `[~]` Dikerjakan / Dicek / Commit · `[x]` Ditutup.

## Sisa pekerjaan

Temuan dari verifikasi, review, dan cek browser diurutkan **WAJIB** (fungsi utama rusak, data salah/hilang), **KEPUTUSAN** (beberapa pilihan; sertakan opsi A/B dan rekomendasi), lalu **TUNDA** (poles yang tidak mengganggu fungsi). Tiap item: ID, ringkasan, **Dampak** (bahasa awam), dan **Tindakan**. Item TUNDA bawaannya dikumpulkan ke modul penutup "Sisa"; item kecil (±1 file) boleh dikerjakan di akhir modul itu.

## Code review

Wajib sekali per modul setelah `Dicek` dan sebelum merge: `/code-review medium main` (level `low` untuk UI statis, `high` untuk logika bisnis berat; level selalu ditulis). Teks, token, atau rename tidak perlu review. Model mengikuti `docs/rules/eksekusi.md`. Periksa tiap temuan sebelum diperbaiki; melewati review dicatat `review dilewati, <tanggal>` di `docs/PROGRESS.md`.

## Git

- **Perubahan kecil** (sangat kecil, hotfix, atau modul kecil tanpa login/hak akses/data sensitif): boleh di-commit langsung ke `main`. Bila ragu, pakai branch.
- **Modul lain** (termasuk `M0-foundation`): branch lokal `m<n>-<nama>` saat `Dikerjakan`; setelah `Commit`, gabungkan ke `main` (squash, `M<n>: <nama modul>`) lalu hapus branch.
- **Ditutup** = perubahan sudah di `main` dan branch-nya (bila ada) sudah dihapus.

## Gerbang selesai

Sebelum merge, hapus branch, atau PR siap review/menutup PR (bila remote dipakai):

1. Tampilkan **pemicu**: item `WAJIB`; `KEPUTUSAN` belum dijawab; modul belum `Dicek`; perubahan belum di-commit (atau belum di-push, bila remote); kriteria plan masih `- [ ]`. Untuk hapus branch yang belum di-merge, tampilkan juga `git log main..<branch> --oneline`.
2. **Ada pemicu:** jangan jalankan aksi. Beri pilihan dari yang paling aman: **1. Selesaikan dulu** (Rekomendasi) · **2. Draft PR** (bila remote) · **3. Lanjut dengan catatan** · **4. Batal**. Aksi hanya jalan bila pengguna memilih "lanjut dengan catatan" secara eksplisit; "ya"/"ok" dianggap belum memilih. **Tidak ada pemicu:** konfirmasi Tingkat 3 biasa cukup.
3. Setelah "lanjut dengan catatan": catat `dilewati saat <aksi>, <tanggal>` pada item itu di `docs/PROGRESS.md` (dan di deskripsi PR, bila ada). Modul tetap `[~] Commit` dengan catatan `di-merge, belum selesai`; item `WAJIB` dikerjakan di branch `m<n>-<nama>-fix`.

## Gerbang antar modul

Modul berikutnya dimulai hanya setelah tidak ada item `WAJIB` dan pengguna menyatakan lanjut. `KEPUTUSAN` yang belum dijawab saat modul ditutup turun menjadi `TUNDA` (`"menunggu keputusan"`).
