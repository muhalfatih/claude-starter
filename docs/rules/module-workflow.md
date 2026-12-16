# Alur Kerja Modul (Fase 2+): Papan Progres, Sisa Pekerjaan & Gerbang

Panduan ini digunakan saat membuat atau memperbarui `docs/PROGRESS.md` dan saat mengelola progres modul/tiket di **Fase 2 dan seterusnya** sampai proyek siap digunakan.

## Transisi dari Fase 1 ke Fase 2+

- Fase 2 dimulai hanya setelah syarat transisi di `docs/rules/project-setup.md` terpenuhi (plan fondasi `[x] Ditutup` dan galeri disetujui).
- Di awal Fase 2, jalankan brainstorming, planning, dan penyusunan spec/PRD/tiket dengan skill proses yang disebut di `CLAUDE.md` ("Fase proyek dan dokumen"), mengacu pada `docs/design-system/<app>.md` dan `apps/galeri`.
- Sebelum modul pertama, putuskan bersama pengguna **test runner** dan **library validasi** (mis. Vitest dan Zod), catat di `docs/PRD.md`/spec, dan masukkan pemasangannya ke plan modul pertama.
- Setelah daftar modul/tiket proyek disepakati, catat seluruh modul tersebut ke papan progres di `docs/PROGRESS.md`, lalu kerjakan satu per satu sampai proyek siap digunakan.

## Status design system

Bagian pertama `docs/PROGRESS.md`. Satu baris per app produk (bukan `apps/galeri`):

```text
APP      STATUS
admin    DISETUJUI
public   BELUM DISETUJUI
```

## Papan progres

Tampilkan di awal dan akhir setiap modul, serta simpan di `docs/PROGRESS.md` (perbarui setiap kali status berubah).

Format:

```text
MODUL            STATUS         SISA
M0 Foundation    [x] Ditutup    -
M1 Login         [x] Ditutup    -
M2 Dashboard     [~] Dicek      WAJIB:1  KEPUTUSAN:1  TUNDA:2
M3 Pengguna      [ ] Antre      -
```

Konvensi penanda status:

- `[ ]` Antre / Rencana / Disetujui
- `[~]` Dikerjakan / Dicek / Commit
- `[x]` Ditutup

## Sisa pekerjaan

Bila ada temuan atau pekerjaan tersisa (dari verifikasi agen, `web-design-guidelines`, maupun verifikasi browser), kelompokkan dan urutkan berdasarkan **WAJIB**, **KEPUTUSAN**, lalu **TUNDA**.

Setiap item ditulis dalam satu blok pendek berisi:

- ID item;
- ringkasan masalah;
- **Dampak:** apa yang dialami pengguna aplikasi dengan bahasa awam (bukan istilah teknis);
- **Tindakan** (atau **Tujuan** untuk item TUNDA).

Definisi kategori:

- **WAJIB** (sebelum lanjut): fungsi utama rusak, data salah/hilang, atau pengguna tidak bisa menyelesaikan tugasnya.
- **KEPUTUSAN** (butuh keputusan pengguna): ada beberapa pilihan desain/perilaku; sertakan opsi A/B dan rekomendasi.
- **TUNDA** (boleh ditunda): tidak mengganggu fungsi utama (poles tampilan, animasi, salinan teks).

Contoh:

```text
WAJIB
D-1  Tombol Simpan tidak menyimpan
   Dampak: pengguna klik Simpan, tampil sukses, tetapi tulisan tidak muncul di halaman daftar.
   Tindakan: perbaiki, lalu cek ulang.

KEPUTUSAN
D-2  Status tampil sebagai badge atau teks?
   Dampak: hanya tampilan; fungsi tetap jalan. Pilih A (badge) / B (teks). Rekomendasi: A.

TUNDA
D-3  Animasi hover kartu belum ada
   Dampak: tampilan terasa kurang halus, fungsi normal.  Tujuan: C
```

## Tujuan item TUNDA

Claude mengusulkan satu tujuan per item TUNDA (bawaan **C**):

- **A. Akhir modul ini:** item kecil (sekitar 1 file) yang hanya menyentuh modul ini; dikerjakan sebelum modul ditutup.
- **B. Pindah ke modul X:** bergantung pada komponen atau data modul X; dikerjakan bersama modul X.
- **C. Akhir proyek:** poles yang tidak memengaruhi fungsi; dikumpulkan di modul penutup "Sisa". Jika modul tujuan B dibatalkan, item otomatis jatuh ke C.

## Code review

Patokannya risiko perubahan, bukan besar-kecilnya fitur. Review tidak menggantikan verifikasi agen dan verifikasi browser.

### Kapan

| Perubahan | Review |
| --- | --- |
| Teks, warna token, satu kelas, rename | Tidak perlu; cukup cek diff, `lint`, dan `typecheck` |
| Bugfix kecil dengan penyebab jelas | Opsional |
| Login, hak akses, pembayaran, hapus/migrasi data, validasi input, secret | Wajib, sekecil apa pun, ditambah `/security-review` |
| Modul selesai (termasuk plan fondasi) | Wajib, sekali, setelah `Dicek` dan sebelum PR di-merge |
| Refactor besar, atau perubahan perilaku komponen bersama di `packages/ui` | Wajib |

Satu review per modul, bukan per tugas atau per commit. Bila skill eksekusi (mis. `superpowers:subagent-driven-development`) sudah menjalankan review satu branch penuh, itu terhitung.

### Skill, model, dan level

Reviewer utama adalah `/code-review <level> main`. Level selalu ditulis, karena bila dikosongkan dipakai level yang terakhir diketik.

| Kasus | Model | Perintah |
| --- | --- | --- |
| Modul kecil: UI statis atau CRUD berpola sama | Sonnet 5.5 | `/code-review low main` |
| Modul biasa | Sonnet 5.5 | `/code-review medium main` |
| Modul besar dengan banyak logika bisnis | Sonnet 5.5 | `/code-review high main` |
| Login, izin, pembayaran, data, migrasi | Opus 5.5 | `/code-review high main`, lalu `/security-review` |

- `xhigh`, `max`, dan `ultra` hanya bila pengguna menyebutnya.
- Skill tambahan, hanya bila pengguna memintanya: `/mattpocock-skills:code-review main` (kesesuaian dengan spec, memakai subagent) dan `/ponytail:ponytail-review` (kode berlebih; sebutkan branch-nya). `/code-review:code-review` tidak dipakai karena tumpang tindih.

### Alur

1. Setelah `Dicek`, sebutkan perintah dan model dari tabel di atas, lalu sarankan dijalankan di sesi baru. Model diganti pengguna lewat `/model`.
2. Periksa setiap temuan sebelum diperbaiki, karena temuan bisa keliru. Yang valid masuk "Sisa pekerjaan" sebagai `WAJIB`, `KEPUTUSAN`, atau `TUNDA`.
3. PR tidak di-merge sebelum review wajib dijalankan, kecuali pengguna memilih melewatinya. Catat `review dilewati, <tanggal>` di `docs/PROGRESS.md`.

## Gerbang antar modul

- Modul berikutnya dimulai **hanya setelah** tidak ada lagi item `WAJIB` dan pengguna menyatakan lanjut.
- Modul berstatus `[x] Ditutup` hanya bila PR-nya sudah di-merge (squash) dan branch-nya dihapus, tanpa pemicu "Gerbang selesai" (lihat "Versioning" di `CLAUDE.md`).
- **Merge paksa** (pengguna memilih opsi "lanjut dengan catatan" di Gerbang selesai) tidak menutup modul: status tetap `[~] Commit` dengan catatan `di-merge, belum selesai`, item `WAJIB` tetap `WAJIB` dan dikerjakan di branch perbaikan `m<n>-<nama>-fix`. Gerbang di atas tetap berlaku.
- Item `KEPUTUSAN` yang belum dijawab saat modul ditutup turun menjadi `TUNDA` dengan catatan `"menunggu keputusan"` (tujuan **C**).
- Saat modul penutup **"Sisa"** dibuka di akhir proyek, tampilkan seluruh item tujuan **C** dalam satu daftar dan biarkan pengguna memilih item mana saja yang ingin dikerjakan.