# Fase 1: Design System, Tampilan, Komponen UI & UX

Berlaku untuk app berstatus `BELUM DISETUJUI` (lihat "Status design system" di `CLAUDE.md`). Fokusnya menyepakati pondasi visual, komponen UI, dan prinsip UX sampai galeri komponen disetujui. Brainstorming fitur, PRD/spec, tiket, dan implementasi baru dimulai di Fase 2.

## Prasyarat

Monorepo sudah dibuat oleh `/muhalfatih-project-setup` (ada `apps/`, `packages/ui`, `pnpm-workspace.yaml`). Bila belum ada, jalankan dulu langkah scaffold di skill itu.

## Alur diskusi

Selama diskusi, acuan hanya `CLAUDE.md`, `docs/setup.md`, dan file ini. Jangan membuat file di `docs/` atau kode apa pun sebelum rangkuman disetujui.

Bahas satu topik per giliran. Bila pengguna menjawab beberapa topik sekaligus, terima jawabannya dan tanyakan hanya yang masih kosong. Topik yang sudah dijawab di dokumen pengguna (PRD, spec) cukup dikonfirmasi.

1. **Identitas & arah tampilan:** warna utama/brand, logo, nada visual (formal, ramah, padat data), dan jenis app (dashboard internal, portal publik, SaaS) sekadar untuk menentukan karakter visual.
2. **Tipografi & bentuk:** font, radius, kepadatan (nyaman vs ringkas).
3. **Tema:** terang saja atau terang + gelap.
4. **Perangkat, UX & aksesibilitas:** perangkat utama (HP/laptop), target sentuh, kontras, pola tata letak & navigasi utama, serta standar umpan balik (loading, empty state, error, konfirmasi aksi, toast).
5. **Komponen UI awal:** diturunkan dari topik di atas, ditambah komponen yang dibutuhkan galeri bila `apps/galeri` belum ada (lihat `docs/rules/galeri.md`). Tawarkan dalam satu daftar dengan **usulan ID, nama, sumber, dan alasan** per item. Persetujuan atas daftar ini berlaku untuk semua item di dalamnya.

Hasil diskusi dirangkum dan disetujui pengguna sebelum eksekusi.

## Tindakan otomatis pasca-persetujuan

Begitu rangkuman disetujui, langsung buat (tanpa menunggu pilihan sesi):

1. `docs/PROGRESS.md`: "Status design system" (app ini `DISETUJUI`), papan progres mulai dari `M0 Foundation`, dan sisa pekerjaan. Format: `docs/rules/alur-modul.md`.
2. `docs/design-system/<app>.md`: identitas, warna, font, radius, kepadatan, tema, perangkat, standar UX, daftar komponen awal.
3. `docs/plans/M0-foundation.md`: plan eksekusi fondasi (lihat di bawah).

PRD, spec, dan tiket belum dibuat di sini. Setelah dokumen dibuat, laporkan ringkasannya dan tawarkan pilihan sesi untuk plan fondasi (lihat "Eksekusi plan" di `CLAUDE.md`).

## Isi plan fondasi

- Token di `packages/ui/src/styles/globals.css` (bersama) dan `packages/ui/src/styles/themes/<app>.css` (khusus app).
- Pemasangan komponen awal, dan komponen domain awal di `packages/ui/src/components/domain/<app>/` bila disepakati.
- Perakitan `apps/galeri` (dibuat bila belum ada), lalu ditinjau dan disetujui pengguna dengan tema app tersebut.

## Transisi ke Fase 2

Setelah plan fondasi ditutup di `docs/PROGRESS.md` dan galeri disetujui dengan tema app itu, app resmi masuk Fase 2. Langkah awal Fase 2 ada di `docs/rules/alur-modul.md`.
