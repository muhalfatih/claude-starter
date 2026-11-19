# Aturan Komponen Lanjutan, CLI & Migrasi

Panduan ini melengkapi bagian "Komponen: penempatan dan instalasi" dan "Registry @reui" di `CLAUDE.md`.

## Versi shadcn CLI

- `shadcn` dipasang sebagai `devDependency` di root workspace dengan versi persis (`-E`), sehingga versinya tercatat di `package.json` dan lockfile. Semua perintah harian memakai `pnpm exec shadcn`, bukan `pnpm dlx`.
- **Jika belum terpasang:** pasang sekali dengan `pnpm add -D -w -E shadcn@latest`, lalu laporkan versi yang terpasang ke pengguna.
- **Upgrade versi:** naikkan versi hanya dengan persetujuan pengguna.
  1. Uji dulu versi baru pada satu komponen tanpa menulis file:
     `pnpm dlx shadcn@<versi-baru> add <komponen> -c packages/ui --dry-run`
  2. Laporkan perubahan output/struktur yang terlihat.
  3. Setelah disetujui, perbarui versi root: `pnpm add -D -w -E shadcn@<versi-baru>`.

## Menimpa file komponen & preset (`--overwrite`, `--reinstall`, `apply`, `eject`)

Kustomisasi besar sebaiknya ditempatkan di token tema atau komponen pembungkus (`domain/`), bukan di file hasil CLI, karena perintah berikut dapat menimpa file komponen, `globals.css`, atau konfigurasi paket:

- `pnpm exec shadcn add <komponen> --overwrite -c packages/ui` (menimpa file komponen terkait).
- `pnpm exec shadcn init --reinstall -c packages/ui` (memasang ulang seluruh komponen UI yang sudah ada).
- `pnpm exec shadcn apply <preset> -c packages/ui` (menerapkan preset/tema ke proyek). Varian `--only theme` atau `--only font` memang tidak memasang ulang komponen, tetapi tetap dapat menimpa token di `globals.css`, sehingga tetap masuk aturan ini.
- `pnpm exec shadcn eject -c packages/ui` (meng-inline `shadcn/tailwind.css` ke proyek sekaligus menghapus dependensi `shadcn` pada target package). **Tidak dapat dibatalkan** lewat CLI; satu-satunya jalan kembali adalah `git` (mis. `git restore`/`git revert`, yang tunduk pada aturan Versioning Tingkat 3).

Keempat perintah di atas **wajib mendapat persetujuan pengguna terlebih dahulu**, dengan langkah pemeriksaan sebelum eksekusi sebagai berikut:

- **Khusus sebelum `add --overwrite`:**
  1. Periksa perbedaan file komponen terkait dengan flag resmi terbaru: `pnpm exec shadcn add <komponen> --diff -c packages/ui` (atau `--view` untuk melihat isi file hasil perubahan), serta `git diff` bila ada perubahan lokal yang belum di-commit.
  2. Beri tahu pengguna kustomisasi mana saja yang akan tertimpa, lalu tunggu persetujuan.
- **Khusus sebelum `init --reinstall`, `apply`, atau `eject`:**
  1. Pastikan *working tree* Git dalam keadaan bersih (`git status`) dan seluruh perubahan lokal sudah di-commit agar rollback lewat Git aman bila diperlukan.
  2. Jelaskan dampak perintah (file/token/dependensi yang berpotensi berubah atau terhapus), lalu tunggu persetujuan.

## Migrasi `cn` (paket `cn` vs `@workspace/ui/lib/utils`)

Komponen baru dari `shadcn` dan `@reui` dapat mengimpor `import { cn } from "cn"` (paket npm tersendiri yang dipasang otomatis oleh CLI) alih-alih `@workspace/ui/lib/utils`.

- Jangan mengubah manual impor `cn` pada file hasil CLI.
- Jika pengguna ingin menyatukan seluruh komponen lama agar memakai paket `cn`, ajukan dulu dan jalankan migrasi resmi hanya setelah disetujui: `pnpm exec shadcn migrate cn -c packages/ui` (periksa `git diff` sesudahnya).

## Prosedur hapus komponen

`shadcn` CLI tidak memiliki perintah `remove`. Setelah penghapusan disetujui pengguna, jalankan langkah berikut secara berurutan:

1. Cari seluruh pemakaiannya (`grep` impor `@workspace/ui/components/<nama>` atau `reui/<nama>` di seluruh repo) dan laporkan semua file yang terdampak.
2. Hapus file komponen secara manual (termasuk subfoldernya bila bersarang), lalu hapus atau ganti seluruh impornya, termasuk halaman dan entri di `apps/galeri`.
3. Hapus dependensi yang hanya dipakai oleh komponen tersebut (`pnpm remove <paket> --filter @workspace/ui`) serta CSS variables miliknya di `packages/ui/src/styles/globals.css` dan semua `themes/<app>.css` bila tidak dipakai lagi.
4. Jalankan `pnpm typecheck` dan `pnpm build` dari root untuk memastikan tidak ada impor atau referensi yang tertinggal.

## Kapan pindah ke package UI terpisah (`packages/ui-<app>`)

Bila salah satu kondisi di bawah ini muncul, **jangan diakali** dengan override token berlebihan atau cabang varian `cva` yang rumit. Sampaikan ke pengguna dan usulkan package terpisah `packages/ui-<app>` (dengan `components.json` sendiri dan flag `-c packages/ui-<app>`):

- app membutuhkan style shadcn yang berbeda dari `base-maia` (mis. bentuk, struktur, atau animasi komponen berbeda, bukan sekadar warna/font/radius);
- komponen yang sama harus berperilaku atau tersusun berbeda antar-app sehingga varian `cva` mulai bercabang per app;
- `themes/<app>.css` mulai membutuhkan selector kelas komponen, bukan hanya definisi variabel CSS.

Perpindahan ke package terpisah adalah plan besar tersendiri (ikuti "Eksekusi plan" di `CLAUDE.md`). Kerjakan hanya setelah pengguna menyetujuinya, lalu perbarui `CLAUDE.md` sesuai struktur barunya.

## Catatan lanjutan `@reui` (Monorepo, Lisensi & MCP)

### Lisensi premium di monorepo (`-c packages/ui`)

Jika proyek memakai lisensi Pro/Ultimate untuk memasang blok atau ikon berbayar dari `@reui`:

- `shadcn` CLI membaca `components.json` dan `.env.local` **hanya** dari direktori target `-c` dan tidak menelusuri folder induknya.
- Letakkan `REUI_LICENSE_KEY` di `packages/ui/.env.local` (bukan hanya di `.env.local` root) agar instalasi dengan `-c packages/ui` tidak gagal dengan error environment variable atau *unauthorized*. (Tetap patuhi aturan keamanan: jangan membaca atau meng-commit isi `.env.local`.)
- Konfigurasi blok autentikasi `@reui` di `packages/ui/components.json` memakai header `"Authorization": "Bearer ${REUI_LICENSE_KEY}"`.
- Jika key dikirim lewat environment shell/CI melalui task Turborepo 2 (strict mode), pastikan `REUI_LICENSE_KEY` terdaftar di `globalEnv` pada `turbo.json`.

### Panduan kerja MCP `reui`

Saat terhubung ke server `https://mcp.reui.io`, gunakan tool aktif yang diekspos oleh MCP (`mcp__reui__*`) sesuai tahap kerja:

- **Eksplorasi & pencarian:** cari komponen, blok, contoh, dan ikon berdasarkan kebutuhan.
- **Inspeksi:** baca API props, contoh penggunaan, dan pratinjau sebelum merancang implementasi.
- **Validasi & audit:** validasi penggunaan komponen sebelum menulis kode, lalu jalankan checklist audit setelah memasang dan menyesuaikan item.
- **Instalasi:** ambil perintah instalasi dan konteks proyek, lalu sesuaikan pemanggil CLI-nya menjadi `pnpm exec shadcn ... -c packages/ui`.

Aturan kendala koneksi:

- Jangan memanggil nama tool yang tidak ada di daftar tool MCP aktif pada sesi berjalan.
- **Sesi lokal (dengan browser):** jika MCP belum login atau token OAuth kedaluwarsa (`invalid_grant`, biasanya setelah ~60 hari), minta pengguna menjalankan `/mcp` → pilih `reui` → sign in / reconnect.
- **Sesi headless (cloud/CI tanpa browser):** OAuth tidak bisa digunakan; beri tahu pengguna bahwa MCP `reui` memerlukan personal access token (`reui_pat_...`) pada konfigurasi klien MCP.
- Selama MCP belum terhubung, gunakan https://reui.io/llms.txt sebagai referensi sementara.