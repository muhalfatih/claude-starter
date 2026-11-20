# Fase 1 — Awal Proyek: Design System, Tampilan, Komponen UI & UX (Per App)

Berlaku untuk setiap app berstatus `BELUM DISETUJUI` (lihat "Status design system" di `CLAUDE.md`).

Fokus **Fase 1** adalah menyepakati pondasi visual, komponen UI, dan prinsip UX terlebih dahulu hingga galeri komponen selesai ditinjau. Brainstorming fitur produk, planning, penyusunan spec/PRD, tiket, dan implementasi proyek baru dimulai di **Fase 2**.

## Alur diskusi Fase 1

Bahas satu topik per giliran. Bila pengguna menjawab beberapa topik sekaligus atau sudah memberi keputusan lengkap (mis. kode warna dan font), terima jawabannya dan tanyakan hanya yang masih kosong.

1. **Identitas & arah tampilan:** warna utama/brand, logo, nada visual (formal, ramah, padat data), serta gambaran singkat jenis app (mis. dashboard internal, portal publik, SaaS) sekadar untuk menentukan karakter visual—tanpa masuk ke detail spesifikasi fitur.
2. **Tipografi & bentuk:** font, radius, kepadatan (nyaman vs ringkas). Untuk app kedua dan seterusnya, tanyakan juga apakah bentuk/struktur komponennya sama dengan app yang sudah ada (cukup token di `themes/<app>.css`) atau berbeda style (paket `packages/ui-<app>`, lihat "ID komponen" di `CLAUDE.md`).
3. **Tema:** terang saja atau terang + gelap.
4. **Perangkat, UX & aksesibilitas:** perangkat utama (HP/laptop), target sentuh, kontras, pola tata letak & navigasi utama, serta standar umpan balik UX (loading, empty state, error, konfirmasi aksi, notifikasi/toast).
5. **Komponen UI awal yang dibutuhkan:** diturunkan dari karakter tampilan dan pola UX yang sudah dibahas (dan menyelaraskan dengan spec/PRD bila sudah ada pada penambahan app berikutnya), ditambah komponen yang dibutuhkan galeri bila `apps/galeri` belum ada (lihat `docs/rules/gallery.md`). Tawarkan dalam satu daftar (shadcn + `@reui`) dengan **usulan ID, nama, sumber, dan alasan** per item. Persetujuan atas daftar ini berlaku untuk pemasangan semua item di dalamnya. Untuk app kedua dan seterusnya, mulai dari komponen yang sudah ada di `packages/ui`. *(Komponen tambahan spesifik fitur tetap bisa diajukan belakangan di Fase 2.)*

Untuk app kedua dan seterusnya, sebutkan juga di setiap topik mana yang **sama** dengan app yang sudah disetujui (tetap di `globals.css`) dan mana yang **berbeda** (masuk `themes/<app>.css`).

Hasil diskusi dirangkum dan disetujui pengguna sebelum eksekusi.

## Tindakan otomatis pasca-persetujuan diskusi

Begitu rangkuman Fase 1 disetujui, langsung kerjakan otomatis (tanpa menunggu pilihan sesi):

- **Untuk app pertama:** buat tiga file fondasi di `docs/`:
  1. `docs/PROGRESS.md`: bagian "Status design system" (app pertama `DISETUJUI`), papan progres dimulai dari `M0 Foundation`, dan sisa pekerjaan. Format: `docs/rules/module-workflow.md`.
  2. `docs/design-system/<app>.md`: identitas, warna, font, radius, kepadatan, tema, perangkat, standar UX, dan daftar komponen awal.
  3. `docs/plans/M0-foundation.md`: plan eksekusi teknis fondasi UI (lihat "Eksekusi teknis fondasi" di bawah).
  *(Dokumen produk seperti `docs/PRD.md`, spec, dan daftar tiket fitur belum dibuat di sini; baru disusun pada Fase 2.)*
- **Untuk app kedua dan seterusnya:**
  1. Buat `docs/design-system/<app>.md`
  2. Perbarui status app tersebut menjadi `DISETUJUI` di `docs/PROGRESS.md`
  3. Buat plan fondasi `docs/plans/M<n>-<app>.md` (`M<n>` = nomor modul berikutnya di papan progres, mis. `docs/plans/M4-public.md`), dan tambahkan modulnya ke papan progres.

Setelah dokumen dibuat, laporkan ringkasan filenya sekaligus tawarkan pilihan sesi untuk mengeksekusi file plan teknis tersebut (lihat "Eksekusi plan" di `CLAUDE.md`).

## Eksekusi teknis fondasi & transisi ke Fase 2

Eksekusi teknis tetap menunggu pilihan sesi pengguna sebelum mengubah kode. Isi plannya mencakup:

- Penulisan token di `packages/ui/src/styles/globals.css` (bagian bersama) dan `packages/ui/src/styles/themes/<app>.css` (bagian khusus app).
- Pemasangan komponen UI awal sesuai aturan di `CLAUDE.md`, serta pembuatan komponen domain awal di `packages/ui/src/components/domain/<app>/` bila disepakati.
- Perakitan galeri komponen di `apps/galeri` (dibuat bila belum ada; lihat `docs/rules/gallery.md`), lalu ditinjau dan disetujui pengguna dengan tema app tersebut.

**Transisi ke Fase 2:** setelah plan fondasi (`M0-foundation.md`, atau `M<n>-<app>.md` untuk app berikutnya) selesai, modulnya ditutup di `docs/PROGRESS.md`, dan `apps/galeri` disetujui pengguna dengan tema app tersebut, app itu resmi masuk **Fase 2**. Langkah awal Fase 2 ada di `docs/rules/module-workflow.md`.