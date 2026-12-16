# Alur Modul (Tim): Progres, Sisa Pekerjaan, Git, Review & Gerbang

Dibaca saat membuat atau memperbarui `docs/PROGRESS.md`, mengelola modul, dan sebelum PR/merge/hapus branch. Jadwal push & PR ada di `docs/rules/remote.md`.

## Git

- Setiap modul, termasuk `M0-foundation`, dikerjakan di branch `m<n>-<nama>` yang dibuat saat `Dikerjakan`. Yang boleh langsung ke `main` hanya dokumen otomatis Fase 1 dan setup, perubahan sangat kecil, serta hotfix terisolasi.
- PR di-merge dengan **squash** (judul `M<n>: <nama modul>`), lalu branch dihapus (lokal dan remote). **Ditutup** = PR sudah di-merge dan branch sudah dihapus.
- Code review wajib untuk setiap modul sebelum merge, termasuk modul kecil.
- Jangan menulis ulang riwayat branch yang sudah di-push (`push --force`, `rebase`) tanpa persetujuan eksplisit dan tanpa menyebut dampaknya bagi anggota tim.

## Awal Fase 2

- Dimulai setelah plan fondasi ditutup dan galeri disetujui (`docs/rules/fase-1.md`).
- Jalankan brainstorming, planning, dan penyusunan spec/PRD/tiket dengan skill proses yang sesuai (mis. `superpowers:brainstorming`, `superpowers:writing-plans`), mengacu ke `docs/design-system/<app>.md`, `apps/galeri`, dan `docs/setup.md`.
- Sebelum modul pertama, putuskan bersama pengguna **test runner** dan **library validasi** (mis. Vitest dan Zod), catat di PRD/spec, dan masukkan pemasangannya ke plan modul pertama.
- Setelah daftar modul disepakati, catat semuanya di papan progres, lalu kerjakan satu per satu.

## `docs/PROGRESS.md`

Bagian pertama, satu baris per app produk:

```text
APP      STATUS
admin    DISETUJUI
```

Papan progres, ditampilkan di awal dan akhir setiap modul dan diperbarui setiap status berubah:

```text
MODUL            STATUS         SISA
M0 Foundation    [x] Ditutup    -
M1 Dashboard     [~] Dicek      WAJIB:1  KEPUTUSAN:1  TUNDA:2
M2 Pengguna      [ ] Antre      -
```

Penanda: `[ ]` Antre / Rencana / Disetujui · `[~]` Dikerjakan / Dicek / Commit · `[x]` Ditutup.

## Sisa pekerjaan

Temuan dari verifikasi agen, `web-design-guidelines`, review, maupun verifikasi browser dikelompokkan dan diurutkan **WAJIB**, **KEPUTUSAN**, lalu **TUNDA**. Tiap item: ID, ringkasan, **Dampak** (yang dialami pengguna app, bahasa awam), dan **Tindakan** (atau **Tujuan** untuk TUNDA).

- **WAJIB:** fungsi utama rusak, data salah/hilang, atau pengguna tidak bisa menyelesaikan tugasnya.
- **KEPUTUSAN:** ada beberapa pilihan desain/perilaku; sertakan opsi A/B dan rekomendasi.
- **TUNDA:** tidak mengganggu fungsi utama (poles tampilan, animasi, salinan teks).

```text
WAJIB
D-1  Tombol Simpan tidak menyimpan
   Dampak: pengguna klik Simpan, tampil sukses, tetapi data tidak muncul di daftar.
   Tindakan: perbaiki, lalu cek ulang.
```

Tujuan item TUNDA (Claude mengusulkan, bawaan **C**): **A.** akhir modul ini (item kecil, ±1 file) · **B.** pindah ke modul X (bergantung pada modul X; bila X batal, jatuh ke C) · **C.** akhir proyek, dikumpulkan di modul penutup "Sisa".

## Code review

Patokannya risiko perubahan, bukan besar fitur. Review tidak menggantikan verifikasi agen dan browser. Satu review per modul, bukan per tugas; review satu branch penuh oleh skill eksekusi ikut terhitung.

| Perubahan | Review |
| --- | --- |
| Teks, warna token, satu kelas, rename | Tidak perlu; cukup diff, `lint`, `typecheck` |
| Bugfix kecil dengan penyebab jelas | Opsional |
| Modul selesai, refactor besar, atau perubahan perilaku komponen bersama | Wajib, sekali, setelah `Dicek` dan sebelum merge |

Perintah: `/code-review <level> main`. Level selalu ditulis (bila kosong, dipakai level terakhir). Tingkatan model mengikuti `docs/rules/eksekusi.md`.

| Modul | Tingkatan model | Level |
| --- | --- | --- |
| Kecil: UI statis atau CRUD berpola sama | menengah | `low` |
| Biasa | menengah | `medium` |
| Besar, banyak logika bisnis | menengah | `high` |

- `xhigh`, `max`, dan `ultra` hanya bila pengguna menyebutnya. Skill review lain hanya bila pengguna memintanya.
- Setelah `Dicek`, sebutkan perintah dan model (nama model terbaru di sesi), sarankan dijalankan di sesi baru.
- Periksa setiap temuan sebelum diperbaiki; yang valid masuk sisa pekerjaan. Merge tidak dilakukan sebelum review wajib dijalankan, kecuali pengguna memilih melewatinya (catat `review dilewati, <tanggal>` di `docs/PROGRESS.md`).

## Gerbang selesai

Berlaku sebelum: membuat PR siap review, merge (lewat PR maupun lokal), hapus branch, dan menutup PR tanpa merge. Draft PR cukup konfirmasi Tingkat 3 biasa, dengan pemicu ditampilkan sebagai info.

1. Cek `docs/PROGRESS.md`, file plan, dan `git status`, lalu tampilkan setiap **pemicu**: item `WAJIB`; item `KEPUTUSAN` belum dijawab; status modul belum `Dicek`; perubahan belum di-commit (atau, bila remote dipakai, commit belum di-push); kriteria selesai di plan masih `- [ ]`. Item `TUNDA` tampil sebagai info.
2. Untuk hapus branch yang belum di-merge, tampilkan juga commit yang akan hilang (`git log main..<branch> --oneline`).
3. **Ada pemicu:** jangan jalankan aksi. Tampilkan pemicu, lalu pilihan bernomor dari yang paling aman:
   1. **Selesaikan dulu** (Rekomendasi): kerjakan pemicu yang bisa diselesaikan sekarang, lalu cek ulang gerbang.
   2. **Draft PR** (bila remote dipakai): PR sebagai draft, pemicu dicatat di "Sisa pekerjaan", aksi akhir ditunda.
   3. **Lanjut dengan catatan**: jalankan aksi sekarang, pemicu dicatat sesuai poin 4.
   4. **Batal**.

   Opsi yang tidak relevan boleh dihilangkan, urutan tetap. Aksi hanya jalan bila pengguna memilih "lanjut dengan catatan" secara eksplisit (nomor atau nama); "ya"/"ok" dianggap belum memilih. Opsi yang melewati `WAJIB` atau `KEPUTUSAN` tidak boleh menjadi rekomendasi. **Tidak ada pemicu:** konfirmasi Tingkat 3 biasa cukup.
4. Setelah "lanjut dengan catatan": tulis pemicu di "Sisa pekerjaan" pada deskripsi PR (bila ada), dan beri catatan `dilewati saat <aksi>, <tanggal>` pada item itu di `docs/PROGRESS.md`.

## Gerbang antar modul

- Modul berikutnya dimulai hanya setelah tidak ada item `WAJIB` dan pengguna menyatakan lanjut.
- Modul `[x] Ditutup` hanya bila sudah memenuhi definisi Ditutup di bagian Git di atas, tanpa pemicu Gerbang selesai.
- **Merge paksa** (memilih "lanjut dengan catatan") tidak menutup modul: status tetap `[~] Commit` dengan catatan `di-merge, belum selesai`, item `WAJIB` tetap `WAJIB` dan dikerjakan di branch perbaikan `m<n>-<nama>-fix`.
- `KEPUTUSAN` yang belum dijawab saat modul ditutup turun menjadi `TUNDA` (`"menunggu keputusan"`, tujuan C).
- Saat modul penutup "Sisa" dibuka, tampilkan seluruh item tujuan C dan biarkan pengguna memilih yang dikerjakan.
