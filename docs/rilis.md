# Rilis

Semua jalan di Mac, tanpa layanan berbayar. Hasilnya ditunjukkan lewat README di GitHub dan video demo.

## Tujuan rilis

| Bagian | Cara |
| --- | --- |
| API, web, database | Docker Compose di Mac |
| Android (Rilis 2) | Expo Go, lalu development build (`npx expo run:android`) |
| iOS (Rilis 2) | Video dari simulator Xcode |
| Portfolio | Repo GitHub publik dengan README |
| Demo | Rilis 1: video web (dua tab, memperlihatkan realtime). Rilis 2: video web dan HP berdampingan |

## Sebelum rilis

### Rilis 1

- [ ] Semua test lulus.
- [ ] `.env` tidak ada di repo maupun riwayat commit; `.env.example` lengkap tanpa nilai rahasia.
- [ ] Dari clone baru, isi `.env`, lalu `docker compose up --build` langsung jalan.
- [ ] `npm audit` sudah dijalankan dan hasilnya ditangani.

### Rilis 2

- [ ] Semua yang di Rilis 1 dicek lagi.
- [ ] `http://localhost:3001` dan sidik jari SHA-1 kunci development build terdaftar di Google Cloud Console.

## Selesai kalau

### Rilis 1

- [ ] Register, login, dan tambah {{data}} berhasil di web.
- [ ] Perubahan di satu tab web langsung muncul di tab lain (kalau realtime dipakai).
- [ ] README berisi screenshot, diagram arsitektur, badge CI, cara menjalankan, dan link video demo.

### Rilis 2

- [ ] Aplikasi mobile berjalan di HP dan sinkron dengan web.
- [ ] Login Google berhasil di web dan HP.
- [ ] Foto yang diunggah tampil di web dan HP.
- [ ] Link `{{SLUG}}://{{model}}/<id>` membuka detail {{data}}.
- [ ] README dan video demo sudah diperbarui.

## Aturan

- Nomor versi dinaikkan setiap rilis.
- Nama paket Android `{{PAKET_ANDROID}}` dipakai sejak sesi mobile pertama (sesi 7) dan tidak diganti.

## Online

Rilis online (VPS, APK, halaman download) adalah sesi 12 dan daftar ceknya ada di `docs/online.md`.
