# Alur Kerja Modul (Fase 2+): Papan Progres, Sisa Pekerjaan & Gerbang

Panduan ini digunakan saat membuat atau memperbarui `docs/PROGRESS.md` dan saat mengelola progres modul/tiket di **Fase 2 dan seterusnya** sampai proyek siap digunakan.

## Transisi dari Fase 1 ke Fase 2+

- Fase 2 dimulai hanya setelah `M0 Foundation` (Fase 1: design system, komponen UI awal, dan `apps/galeri`) berstatus `[x] Ditutup` dan galeri disetujui pengguna.
- Di awal Fase 2, jalankan tahap brainstorming, planning, dan penyusunan spesifikasi/PRD/tiket proyek dengan **menyesuaikan skill yang digunakan** dan **mengacu pada dokumen Fase 1** (`docs/design-system/<app>.md` dan `apps/galeri`).
- Setelah daftar modul/tiket proyek disepakati, catat seluruh modul tersebut ke papan progres di `docs/PROGRESS.md`, lalu kerjakan satu per satu sampai proyek siap digunakan.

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

## Gerbang antar modul

- Modul berikutnya dimulai **hanya setelah** tidak ada lagi item `WAJIB` dan pengguna menyatakan lanjut.
- Item `KEPUTUSAN` yang belum dijawab saat modul ditutup turun menjadi `TUNDA` dengan catatan `"menunggu keputusan"` (tujuan **C**).
- Saat modul penutup **"Sisa"** dibuka di akhir proyek, tampilkan seluruh item tujuan **C** dalam satu daftar dan biarkan pengguna memilih item mana saja yang ingin dikerjakan.