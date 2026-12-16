# Registry `@reui`

Dipasang bila proyek memakai `@reui` (https://reui.io) untuk variasi komponen tambahan. Terdaftar di `packages/ui/components.json` dan `components.json` setiap app (`https://reui.io/r/{style}/{name}.json`; `{style}` berformat `<base>-<variant>`, sesuai preset proyek).

## Aturan pemakaian

- **Referensi:** https://reui.io/llms.txt dan https://reui.io/docs/mcp.
- **Jenis item:** contoh gratis berpola `c-*` (otomatis menarik primitif `@reui/*`). Blok dan ikon premium butuh lisensi; **Templates** bukan item registry (diunduh manual).
- **Penempatan:** `packages/ui/src/components/reui/<nama>.tsx` atau subfolder `reui/<nama>/...`. Jangan menimpa komponen shadcn dengan versi `@reui`.
- **Instalasi:** `pnpm exec shadcn add @reui/<nama> -c packages/ui`, selalu dengan `--dry-run` dulu. **`@reui` bukan npm scope:** jangan pernah `pnpm add @reui/...` atau `npm i @reui/...`.
- Item `@reui` sering menambah CSS variables (`--destructive-foreground`, `--info`, `--success`, `--warning`, `--invert` + `-foreground`). Setelah instalasi, periksa `git diff` pada `globals.css` dan laporkan yang bertambah/berubah.
- Item `locked`/premium (blok, ikon, template): **jangan dipasang tanpa persetujuan pengguna**.

## MCP `reui`

- Tool `mcp__reui__*` (server `https://mcp.reui.io`) dipakai bersama MCP `shadcn`. Jangan menebak nama item, props, atau perintah dari ingatan, dan jangan memanggil tool yang tidak ada di daftar tool aktif.
- **Alur wajib:** cari item → baca API/props dan contoh → validasi penggunaan sebelum menulis kode → ambil perintah instalasi (sesuaikan menjadi `pnpm exec shadcn ... -c packages/ui`) → jalankan audit setelah memasang.
- **Belum login / token kedaluwarsa** (`invalid_grant`, ±60 hari): minta pengguna menjalankan `/mcp` → `reui` → sign in. **Sesi headless:** MCP butuh personal access token (`reui_pat_...`) di konfigurasi klien. Selama belum terhubung, pakai https://reui.io/llms.txt.

## Lisensi premium di monorepo

- CLI membaca `components.json` dan `.env.local` **hanya** dari direktori `-c`. Letakkan `REUI_LICENSE_KEY` di `packages/ui/.env.local` (jangan dibaca atau di-commit).
- Blok autentikasi di `packages/ui/components.json` memakai header `"Authorization": "Bearer ${REUI_LICENSE_KEY}"`.
- Bila key dikirim lewat environment shell/CI melalui Turborepo (strict mode), daftarkan `REUI_LICENSE_KEY` di `globalEnv` pada `turbo.json`.
