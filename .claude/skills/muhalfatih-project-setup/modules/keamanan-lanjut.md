# Keamanan Lanjut

Dipasang bila proyek punya login, hak akses, pembayaran, atau data pribadi. Melengkapi aturan keamanan di `CLAUDE.md`.

- Perubahan yang menyentuh login, hak akses, pembayaran, hapus/migrasi data, validasi input, atau secret **wajib** di-review sekecil apa pun: `/code-review high main` dengan model tingkat **berat** (lihat `docs/rules/eksekusi.md`), lalu `/security-review`.
- Plan modul berisi hal di atas memakai rekomendasi **Maksimal** dan menandai langkah terkait dengan `⚠ berat`.
- Hak akses dicek di sisi server pada setiap Server Action dan Route Handler, bukan hanya disembunyikan di UI.
- Cek sesi dan hak akses hanya lewat `@workspace/auth` (`requireUser`, `requireRole`, `permissions.ts`), tidak ditulis ulang di app. Perubahan pada `packages/auth` selalu masuk review wajib di atas.
- Pesan error ke pengguna tidak membocorkan detail internal (stack trace, query, keberadaan akun).
- Data pribadi tidak dicetak ke log, dan tidak dipakai sebagai contoh di test atau dokumen; gunakan data rekaan.
- Migrasi atau penghapusan data massal: jelaskan dampak dan cara rollback, lalu tunggu konfirmasi pengguna sebelum dijalankan.
