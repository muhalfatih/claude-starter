# Multi-App

Dipasang bila proyek punya lebih dari satu app produk (mis. `admin` dan `public`). Melengkapi `CLAUDE.md`, `docs/rules/fase-1.md`, dan `docs/rules/galeri.md`.

## Fase 1 untuk app kedua dan seterusnya

- Tambahkan baris app baru di "Status design system" (`docs/PROGRESS.md`) dengan status `BELUM DISETUJUI`, lalu jalankan alur diskusi `docs/rules/fase-1.md` untuk app itu.
- Di setiap topik, sebutkan mana yang **sama** dengan app yang sudah disetujui (tetap di `globals.css`) dan mana yang **berbeda** (masuk `themes/<app>.css`). Pada topik tipografi & bentuk, tanyakan apakah bentuk/struktur komponen sama (cukup token) atau berbeda style (paket `packages/ui-<app>`, lihat di bawah).
- Daftar komponen dimulai dari komponen yang sudah ada di `packages/ui`, diselaraskan dengan PRD/spec bila sudah ada.
- Setelah disetujui: buat `docs/design-system/<app>.md`, ubah status app menjadi `DISETUJUI`, buat plan fondasi `docs/plans/M<n>-<app>.md` (`M<n>` = nomor modul berikutnya), dan tambahkan modulnya ke papan progres.

## Komponen domain bersama

- Komponen domain yang dipakai lebih dari satu app: `packages/ui/src/components/domain/shared/<nama>.tsx`. Pindahkan dari `domain/<app>/` ke `shared/` saat app kedua membutuhkannya (dengan persetujuan).
- Komponen `domain/<app>/` tidak boleh diimpor app lain.

## ID komponen multi-app

- Format menjadi `[<APP>-]<SUMBER>-<FUNGSI>-<nomor>`. **Tanpa awalan** = komponen bersama, boleh dipakai semua app (`UI-FORM-03`, `SH-INFO-02`). **Dengan awalan** (kode 3 huruf, mis. `ADM` = `admin`, `PUB` = `public`) = khusus app itu (`ADM-DOM-DATA-01`).
- Sumber tambahan: `SH` (domain bersama, `domain/shared/`). Komponen `DOM` selalu memakai awalan app.
- Katalog `docs/components.md` menambah kolom `Boleh dipakai`. App hanya memakai komponen tanpa awalan atau berawalan kodenya sendiri.

## Galeri multi-app

- Galeri mengimpor `globals.css` dan **semua** `themes/<app>.css`, dengan pemilih app (`admin`, `public`, …) berupa dropdown di header `sidebar-01` (lihat "Layout" di `docs/rules/galeri.md`).
- `data-app` dipasang di `<html>` dari komponen klien (`document.documentElement.dataset.app = app`), dengan nilai awal di root layout galeri agar tidak berkedip.
- Indeks hanya menampilkan komponen yang boleh dipakai app terpilih.
- Halaman `domain/<app>/` mengunci pemilih ke app-nya (mis. lewat `apps/galeri/app/components/domain/<app>/layout.tsx`). Halaman `domain/shared/` ada di `apps/galeri/app/components/domain/shared/<nama>/page.tsx`.

## Paket UI terpisah (`packages/ui-<app>`)

Bila salah satu kondisi ini muncul, jangan diakali dengan override token berlebihan atau varian `cva` bercabang. Usulkan paket `packages/ui-<app>` (dengan `components.json` sendiri dan flag `-c packages/ui-<app>`):

- app butuh style shadcn berbeda dari preset bersama (bentuk, struktur, atau animasi, bukan sekadar warna/font/radius);
- komponen yang sama harus berperilaku/tersusun berbeda antar-app sehingga varian `cva` bercabang per app;
- `themes/<app>.css` mulai butuh selector kelas komponen, bukan hanya variabel.

Semua komponennya mendapat ID berawalan app dan halaman galeri di `apps/galeri/app/components/<app>/<sumber>/<nama>/page.tsx` dengan pemilih app terkunci. Perpindahan ini plan besar tersendiri; kerjakan hanya setelah disetujui, lalu perbarui `CLAUDE.md`.
