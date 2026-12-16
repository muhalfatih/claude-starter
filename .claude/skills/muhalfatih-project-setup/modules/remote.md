# Remote: Jadwal Push & PR

Dipasang bila proyek memakai remote (mis. GitHub). Jadwal yang dipilih tercatat di `docs/setup.md` ("Remote"). Semua push dan PR tetap Tingkat 3 (penjelasan + konfirmasi), di jadwal mana pun.

## Jadwal

- **a. Per fitur:** setiap fitur/tiket dikerjakan di branch `m<n>-<fitur>` dari `main`, lalu di-push dan dibuatkan PR saat fitur itu `Dicek`. Modul ditutup setelah semua PR fiturnya di-merge.
- **b. Per modul:** branch `m<n>-<nama>` per modul. Push dan PR dibuat setelah modul `Commit`. Modul ditutup setelah PR-nya di-merge dan branch dihapus.
- **c. Di akhir:** semua pekerjaan, termasuk perubahan kecil, masuk ke branch `dev` (bukan `main`); modul besar boleh memakai branch lokal `m<n>-<nama>` dari `dev`. Modul ditutup dengan merge lokal ke `dev` (squash, `M<n>: <nama modul>`). `dev` di-push berkala ke remote sebagai cadangan, tanpa PR, minimal setiap modul ditutup. PR `dev` → `main` dibuat saat tahap atau proyek selesai, dan melewati Gerbang selesai untuk seluruh modul di dalamnya.

## Aturan bersama

- Di jadwal a dan b, perubahan sangat kecil dan hotfix boleh di-commit langsung ke `main`, lalu di-push (Tingkat 3). Pengecualian "commit langsung ke `main`" lain di bagian Git `docs/rules/alur-modul.md` tidak berlaku, karena setiap perubahan lain melewati PR.
- Sebelum push, cek `git status` dan `git branch -vv` (ahead/behind). Bila branch tertinggal dari remote, jelaskan dan tawarkan `pull`/`rebase` (Tingkat 3) sebelum push.
- Deskripsi PR memuat ringkasan modul/fitur, ID komponen yang dipakai, hasil verifikasi, dan bagian "Sisa pekerjaan" bila ada.
