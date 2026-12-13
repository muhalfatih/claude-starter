# Eksekusi plan: model, effort, dan sesi

Dibaca saat menulis bagian **Eksekusi** di file plan (`docs/plans/<file>.md`) dan saat pengguna memilih opsi subagent. Format pesan "plan siap" ada di `CLAUDE.md` ("Eksekusi plan").

## Menyusun bagian Eksekusi

1. Tentukan jenis pekerjaan dominan plan dari tabel di bawah. Plan campuran memakai baris yang paling berat.
2. Isi dua mode, masing-masing `sesi · model · effort`:
   - **Hemat**: biaya token serendah mungkin dengan hasil yang tetap layak.
   - **Maksimal**: kualitas tertinggi yang wajar untuk plan itu.
3. Pilih satu mode sebagai rekomendasi, dengan alasan satu frasa. Bawaannya **Hemat**. Pilih **Maksimal** bila plan menyangkut visual inti, arsitektur, keamanan/auth, atau data yang sulit dipulihkan.
4. Tandai langkah yang butuh penilaian mendalam dengan ⚠ dan model minimalnya (mis. `⚠ Opus 5.5`), supaya pengguna Hemat tahu langkah mana yang sebaiknya dikerjakan dengan model lebih kuat.

Selesai bila bagian Eksekusi di atas plan memuat kedua mode, satu rekomendasi beralasan, dan setiap langkah berisiko sudah bertanda ⚠.

## Model dan effort per jenis pekerjaan

| Jenis pekerjaan | Hemat | Maksimal |
| --- | --- | --- |
| Plan mekanis yang rinci (pasang komponen via CLI, halaman galeri, CRUD berpola sama) | Sonnet 5.5 · medium | Sonnet 5.5 · high |
| Pekerjaan visual berarti (halaman/layout baru, komponen domain) | Sonnet 5.5 · high | Opus 5.5 · high |
| Logika bisnis, validasi, auth, data | Sonnet 5.5 · high | Opus 5.5 · high |
| Arsitektur, debugging sulit, migrasi | Opus 5.5 · medium | Opus 5.5 · xhigh |
| Hotfix atau perubahan kecil | Haiku 5.5 · medium | Sonnet 5.5 · medium |
| Verifikasi lint/typecheck/build (subagent) | Haiku 5.5 · low | Sonnet 5.5 · low |

Fable 5.2 dan effort `max` direkomendasikan hanya bila pengguna menyebutnya.

## Memilih sesi

Biaya token terutama ditentukan oleh **ukuran konteks**: setiap giliran membaca ulang seluruh konteks. Model hanya bisa diganti pengguna lewat `/model`, dan mengganti model di tengah sesi membuang cache sehingga giliran berikutnya membaca ulang seluruh konteks dengan harga penuh.

- **1. Sesi sama**: konteks sesi masih relevan dan belum panjang, perubahan kecil/menengah, dan model yang direkomendasikan sama dengan model sesi saat ini.
- **2. Sesi baru**: bawaan untuk plan menengah ke atas, untuk konteks yang sudah panjang, atau saat model perlu diganti. Pengguna menjalankan `/model` dulu, lalu menulis "kerjakan `docs/plans/<file>.md`". File plan adalah serah terimanya.
- **3. Subagent per tugas**: untuk plan dengan 3 tugas independen atau lebih, atau pekerjaan yang outputnya panjang (log build, pencarian luas). Total tokennya biasanya **lebih besar** dari sesi baru, karena tiap subagent mulai dari nol. Manfaatnya adalah kualitas (konteks terfokus per tugas, review per tugas) dan konteks sesi utama yang tetap ringkas. Opsi ini cocok untuk mode Maksimal.

## Aturan eksekusi lewat subagent

Sesi utama menjadi orkestrator; subagent mengerjakan tugas.

- Sesi utama menetapkan `model` dan `effort` tiap subagent menurut tabel di atas (pengguna sudah mengizinkannya lewat pilihan opsi 3).
- Semua gerbang persetujuan (komponen baru, item `KEPUTUSAN`) dijawab pengguna **sebelum** subagent dijalankan, karena subagent tidak bisa bertanya ke pengguna.
- Subagent mengerjakan perubahan file dan verifikasi lokal. Aksi git Tingkat 2 dan 3 (lihat "Versioning" di `CLAUDE.md`) dijalankan sesi utama.
- File bersama (`docs/components.md`, katalog `apps/galeri`, `docs/PROGRESS.md`, file plan) hanya diperbarui sesi utama, setelah membaca laporan subagent.
- Tugas yang menyentuh file yang sama dijalankan berurutan; hanya tugas tanpa file bersama yang boleh paralel.
- Prompt subagent memuat: path file plan, nomor/nama tugas, file yang boleh diubah, kriteria selesai tugas itu, dan perintah verifikasinya.
