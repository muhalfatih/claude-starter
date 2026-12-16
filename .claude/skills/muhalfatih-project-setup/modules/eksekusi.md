# Eksekusi Plan: Tingkatan Model, Effort, dan Sesi

Dibaca saat menulis bagian **Eksekusi** di file plan dan saat pengguna memilih opsi subagent. Format pesan "plan siap" ada di `CLAUDE.md`.

## Tingkatan model

File aturan tidak menyimpan nama model. Saat merekomendasikan, petakan tingkatan ke model yang tersedia di sesi saat itu, dan **tampilkan nama model terbaru beserta versinya** (format `<nama model> <versi> · <effort>`):

- **ringan:** model terkecil/tercepat yang tersedia;
- **menengah:** model kelas menengah;
- **berat:** model terkuat untuk pekerjaan umum.

Model khusus di atas tingkat berat dan effort `max` hanya direkomendasikan bila pengguna menyebutnya. Bila ada model lebih baru yang belum dikenal sesi, sarankan pengguna memperbarui Claude Code.

## Menyusun bagian Eksekusi

1. Tentukan jenis pekerjaan dominan dari tabel. Plan campuran memakai baris terberat.
2. Isi dua mode, masing-masing `sesi · model · effort`: **Hemat** (token serendah mungkin, hasil tetap layak) dan **Maksimal** (kualitas tertinggi yang wajar).
3. Pilih satu rekomendasi dengan alasan satu frasa. Bawaan **Hemat**; pilih **Maksimal** untuk visual inti, arsitektur, keamanan/auth, atau data yang sulit dipulihkan.
4. Tandai langkah yang butuh penilaian mendalam dengan ⚠ dan tingkatan minimalnya (mis. `⚠ berat`), sertakan nama modelnya saat plan ditulis.

| Jenis pekerjaan | Hemat | Maksimal |
| --- | --- | --- |
| Plan mekanis rinci (pasang komponen via CLI, halaman galeri, CRUD berpola sama) | menengah · medium | menengah · high |
| Pekerjaan visual berarti (halaman/layout baru, komponen domain) | menengah · high | berat · high |
| Logika bisnis, validasi, auth, data | menengah · high | berat · high |
| Arsitektur, debugging sulit, migrasi | berat · medium | berat · xhigh |
| Hotfix atau perubahan kecil | ringan · medium | menengah · medium |
| Verifikasi lint/typecheck/build (subagent) | ringan · low | menengah · low |

## Memilih sesi

Biaya token terutama ditentukan ukuran konteks: setiap giliran membaca ulang seluruh konteks. Model hanya bisa diganti pengguna lewat `/model`, dan mengganti model di tengah sesi membuang cache.

- **1. Sesi sama:** konteks masih relevan dan belum panjang, perubahan kecil/menengah, model rekomendasi sama dengan model sesi.
- **2. Sesi baru:** bawaan untuk plan menengah ke atas, konteks sudah panjang, atau model perlu diganti. Pengguna menjalankan `/model`, lalu menulis "kerjakan `docs/plans/<file>.md`".
- **3. Subagent per tugas:** untuk 3+ tugas independen atau output panjang. Total token biasanya lebih besar dari sesi baru; manfaatnya kualitas dan konteks utama yang ringkas. Cocok untuk mode Maksimal.

## Eksekusi lewat subagent

- Sesi utama menjadi orkestrator dan menetapkan model + effort tiap subagent menurut tabel.
- Semua gerbang persetujuan (komponen baru, item `KEPUTUSAN`) dijawab pengguna **sebelum** subagent dijalankan.
- Subagent mengerjakan file dan verifikasi lokal. Aksi git Tingkat 2 dan 3 dijalankan sesi utama.
- File bersama (`docs/components.md`, katalog galeri, `docs/PROGRESS.md`, file plan) hanya diperbarui sesi utama.
- Tugas yang menyentuh file yang sama berurutan; hanya tugas tanpa file bersama yang boleh paralel.
- Prompt subagent memuat: path plan, nomor/nama tugas, file yang boleh diubah, kriteria selesai, dan perintah verifikasinya.
