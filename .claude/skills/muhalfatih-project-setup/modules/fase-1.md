# Fase 1: Design System, Tampilan, Komponen UI & UX

Berlaku untuk app berstatus `BELUM DISETUJUI` (lihat "Status design system" di `CLAUDE.md`). Fokusnya menyepakati pondasi visual, peta halaman dan mockup seluruh halaman, komponen UI, dan prinsip UX sampai galeri komponen disetujui. Brainstorming fitur, PRD/spec, tiket, dan implementasi baru dimulai di Fase 2.

## Prasyarat

Monorepo sudah dibuat oleh `/muhalfatih-project-setup` (ada `apps/`, `packages/ui`, `pnpm-workspace.yaml`). Bila belum ada, jalankan dulu langkah scaffold di skill itu.

## Alur diskusi

Selama diskusi, acuan hanya `CLAUDE.md`, `docs/setup.md`, dan file ini. Jangan membuat file di `docs/` atau kode apa pun sebelum rangkuman disetujui, kecuali mockup di langkah 6–7 (lihat "Mockup").

Bahas satu topik per giliran. Bila pengguna menjawab beberapa topik sekaligus, terima jawabannya dan tanyakan hanya yang masih kosong. Topik yang sudah dijawab di dokumen pengguna (PRD, spec) cukup dikonfirmasi.

1. **Identitas & arah tampilan:** warna utama/brand, logo, nada visual (formal, ramah, padat data), dan jenis app (dashboard internal, portal publik, SaaS) sekadar untuk menentukan karakter visual.
2. **Tipografi & bentuk:** font, radius, kepadatan (nyaman vs ringkas).
3. **Tema:** terang saja atau terang + gelap.
4. **Perangkat, UX & aksesibilitas:** perangkat utama (HP/laptop), target sentuh, kontras, pola tata letak & navigasi utama, serta standar umpan balik (loading, empty state, error, konfirmasi aksi, toast).
5. **Peta halaman:** daftar semua halaman app: nama, tujuan, isi utama, dan posisinya di navigasi. Sengaja ringan: tanpa alur fitur, aturan bisnis, validasi, atau model data (itu Fase 2). Halaman yang sudah ada di PRD/spec cukup dikonfirmasi. Tandai 2–3 halaman yang paling mewakili (mis. dashboard, daftar/tabel, form) sebagai **halaman contoh**.
6. **Opsi arah desain:** buat 2–3 arah desain yang jelas berbeda (mis. lapang, padat data, lebih ber-brand), masing-masing hanya untuk halaman contoh, di alat mockup dari `docs/setup.md`. Sebutkan perbedaan tiap opsi dalam 1–2 baris. Pengguna memilih satu arah atau gabungan.
7. **Mockup semua halaman:** gambar semua halaman di peta halaman dengan arah terpilih, termasuk state penting (kosong, loading, error) untuk halaman utama. Revisi sampai pengguna menyetujui.
8. **Komponen UI awal:** diturunkan dari mockup yang disetujui (semua komponen yang tampil di halaman), ditambah komponen yang dibutuhkan galeri bila `apps/galeri` belum ada (lihat `docs/rules/galeri.md`). Tawarkan dalam satu daftar dengan **usulan ID, nama, sumber, dan alasan** per item. Persetujuan atas daftar ini berlaku untuk semua item di dalamnya.

Hasil diskusi dirangkum dan disetujui pengguna sebelum eksekusi.

## Mockup

- **Alat:** sesuai "Alat mockup" di `docs/setup.md` (`artifact`, `figma`, `wonder`, atau `pencil`), dipakai untuk semua app. Muat skill/MCP alat itu sebelum memakainya; bila alat tidak tersedia atau belum login, laporkan dan tawarkan alat lain (pilihan baru dicatat di `docs/setup.md`).
- Panggil `frontend-design` sebelum membuat opsi arah desain.
- **Acuan preset:** semua opsi dan mockup memakai gaya shadcn sesuai `components.json` (`base-maia`, font Geist, ikon lucide) dan hanya memakai komponen yang ada di shadcn (atau `@reui` bila dipakai), agar bisa dirakit ulang dari galeri. Warna, radius, dan kepadatan boleh berbeda antar-opsi: itu yang dipilih, lalu diturunkan menjadi token tema.
- **Penyimpanan:** `artifact`, `figma`, dan `wonder` dicatat berupa link; `pencil` disimpan di `docs/design/<app>.pen`. Satu file/halaman kanvas per app, opsi yang tidak dipilih ditandai, bukan dihapus.
- **Persetujuan** opsi dan mockup di Fase 1 juga berlaku untuk versi terakhir di alat: baca ulang sebelum melanjutkan, dan rangkum perubahan manual pengguna bila ada.
- **Status:** mockup adalah acuan visual, bukan kode. Halaman app tetap dirakit dari komponen galeri; bila berbeda dengan mockup, galeri yang berlaku dan perbedaannya disampaikan.

## Mockup selama pengembangan (Fase 2+)

Mockup yang disetujui adalah acuan tata letak untuk semua halaman dan dijaga tetap sesuai dengan app.

- **Permintaan pengguna yang mengubah tampilan** (lewat chat maupun mockup) ditangani bertingkat. Sebutkan tingkatnya dalam satu baris sebelum mengerjakan (mis. "Ini kecil: langsung dikodekan, mockup disusulkan"); pengguna boleh mengoreksi. Bila ragu, pakai tingkat yang lebih tinggi.

  | Tingkat | Contoh | Alur |
  | --- | --- | --- |
  | **Kecil:** elemen baru di tata letak yang ada, memakai komponen/varian yang sudah tampil di galeri; atau teks/label | tombol "Ekspor", kolom tabel, satu field form, badge status | Langsung dikodekan. Mockup disusulkan sebelum modul ditutup dan disebut di laporan |
  | **Sedang/besar:** section/halaman baru, ubah tata letak/alur/navigasi, atau butuh komponen/varian baru | panel filter, dashboard baru, halaman detail jadi bertab | Claude memperbarui mockup dulu di alat mockup dari `docs/setup.md` dengan arah desain yang sama, minta persetujuan, baru masuk plan modul dan dikodekan |
  | **Pengguna bilang "langsung saja"** | permintaan apa pun | Langsung dikodekan; mockup disusulkan sebelum modul ditutup. Bila tergolong sedang/besar, ingatkan sekali sebelum mulai |

  Di semua tingkat, komponen/varian baru tetap butuh persetujuan dan tampil di galeri sebelum dipakai.
- **Persetujuan mockup = versi terakhir di alat.** Saat pengguna menyetujui ("setuju"), baca ulang mockup dari alatnya lewat skill/MCP-nya, lalu eksekusi versi itu, bukan versi yang dibuat Claude sebelumnya. Bila ada perubahan manual dari pengguna, rangkum perbedaannya dalam beberapa baris sebelum mulai. Hal yang sama berlaku setiap kali mengerjakan halaman yang mockupnya mungkin diubah pengguna: baca mockup terbaru, bukan dari ingatan atau dokumen lama.
- **Perbedaan karena alasan teknis** (data sungguhan, batas komponen, responsif, state tambahan, temuan aksesibilitas, perbedaan render alat dan browser, keputusan teknis Fase 2):
  - Perbedaan besar (struktur halaman, alur, navigasi, menghapus/memindah section) ditanyakan **sebelum** dikerjakan.
  - Perbedaan kecil dikerjakan, lalu dilaporkan di laporan modul beserta alasannya (mis. "tabel menjadi kartu di 375px karena kolom terpotong").
  - Untuk setiap perbedaan, pengguna memilih: **perbarui mockup**, atau **terima sebagai catatan** di bagian "Perbedaan dari mockup" di `docs/design-system/<app>.md`.
- Modul belum boleh ditutup selama ada perbedaan yang belum diputuskan.

## Tindakan otomatis pasca-persetujuan

Begitu rangkuman disetujui, langsung buat (tanpa menunggu pilihan sesi):

1. `docs/PROGRESS.md`: "Status design system" (app ini `DISETUJUI`), papan progres mulai dari `M0 Foundation`, dan sisa pekerjaan. Format: `docs/rules/alur-modul.md`.
2. `docs/design-system/<app>.md`: identitas, warna, font, radius, kepadatan, tema, perangkat, standar UX, peta halaman, arah desain terpilih, lokasi mockup (link atau path), daftar komponen awal, dan bagian kosong "Perbedaan dari mockup".
3. `docs/plans/M0-foundation.md`: plan eksekusi fondasi (lihat di bawah).

PRD, spec, dan tiket belum dibuat di sini. Setelah dokumen dibuat, laporkan ringkasannya dan tawarkan pilihan sesi untuk plan fondasi (lihat "Eksekusi plan" di `CLAUDE.md`).

## Isi plan fondasi

- Token di `packages/ui/src/styles/globals.css` (bersama) dan `packages/ui/src/styles/themes/<app>.css` (khusus app), diturunkan dari arah desain terpilih.
- Pemasangan komponen awal, dan komponen domain awal di `packages/ui/src/components/domain/<app>/` bila disepakati.
- Perakitan `apps/galeri` (dibuat bila belum ada), lalu ditinjau dan disetujui pengguna dengan tema app tersebut.

## Transisi ke Fase 2

Setelah plan fondasi ditutup di `docs/PROGRESS.md` dan galeri disetujui dengan tema app itu, app resmi masuk Fase 2. Langkah awal Fase 2 ada di `docs/rules/alur-modul.md`.
