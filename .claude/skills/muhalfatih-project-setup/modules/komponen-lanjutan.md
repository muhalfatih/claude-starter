# Komponen Lanjutan: Versi CLI, Perintah Penimpa & Hapus Komponen

Dibaca saat menaikkan versi shadcn CLI, menimpa file komponen/preset, migrasi `cn`, atau menghapus komponen. Melengkapi "Komponen" di `CLAUDE.md`.

## Versi shadcn CLI

- `shadcn` adalah `devDependency` root dengan versi persis (`-E`). Perintah harian memakai `pnpm exec shadcn`.
- **Belum terpasang:** `pnpm add -D -w -E shadcn@latest`, lalu laporkan versinya.
- **Upgrade (dengan persetujuan):** uji dulu `pnpm dlx shadcn@<versi-baru> add <komponen> -c packages/ui --dry-run`, laporkan perbedaan output, lalu setelah disetujui `pnpm add -D -w -E shadcn@<versi-baru>`.

## Perintah penimpa (`--overwrite`, `--reinstall`, `apply`, `eject`)

Kustomisasi besar sebaiknya di token tema atau komponen `domain/`, karena perintah berikut dapat menimpa komponen, `globals.css`, atau konfigurasi:

- `pnpm exec shadcn add <komponen> --overwrite -c packages/ui`
- `pnpm exec shadcn init --reinstall -c packages/ui`
- `pnpm exec shadcn apply <preset> -c packages/ui` (termasuk `--only theme`/`--only font`, yang tetap bisa menimpa token)
- `pnpm exec shadcn eject -c packages/ui` (**tidak bisa dibatalkan** lewat CLI; kembali hanya lewat git, Tingkat 3)

Keempatnya **wajib disetujui pengguna** dulu:

- Sebelum `add --overwrite`: cek `pnpm exec shadcn add <komponen> --diff -c packages/ui` (atau `--view`) dan `git diff`, sebutkan kustomisasi yang akan tertimpa.
- Sebelum `init --reinstall`, `apply`, `eject`: pastikan working tree bersih dan semua sudah di-commit, lalu jelaskan file/token/dependensi yang bisa berubah atau hilang.

## Migrasi `cn`

Komponen baru dapat mengimpor `import { cn } from "cn"`. Jangan diubah manual. Bila pengguna ingin menyatukan komponen lama, ajukan dulu, lalu `pnpm exec shadcn migrate cn -c packages/ui` dan periksa `git diff`.

## Hapus komponen

CLI tidak punya `remove`. Setelah disetujui:

1. Cari semua pemakaiannya (impor `@workspace/ui/components/<nama>`) dan laporkan file terdampak.
2. Hapus file komponen (termasuk subfolder), semua impornya, halaman galerinya, dan tandai ID-nya `dihapus` di `docs/components.md`.
3. Hapus dependensi yang hanya dipakai komponen itu (`pnpm remove <paket> --filter @workspace/ui`) dan CSS variables miliknya bila tidak dipakai lagi.
4. Jalankan `pnpm typecheck` dan `pnpm build` dari root.
