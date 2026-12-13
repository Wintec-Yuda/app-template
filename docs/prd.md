# PRD {{NAMA_APP}}

## 1. Kenapa

**Masalah:** [ISI: masalah yang dialami user, satu kalimat]

**Tujuan:** [ISI: apa yang bisa dilakukan user setelah app jadi]

## 2. Untuk siapa

[ISI: siapa pemakainya, dan role apa saja]

## 3. Apa

Satu backend (BE) dipakai oleh web dan mobile.

**Rilis 1** adalah inti dan hanya BE dan web. **Rilis 2** menyusul setelah Rilis 1 jalan dan memuat mobile (semua kolom Mobile di tabel di bawah dikerjakan di Rilis 2) serta fitur bertanda 2.

### Akun

| Fitur | Rilis | BE (API) | Web | Mobile |
| --- | --- | --- | --- | --- |
| Register | 1 | Buat akun | Form daftar | Layar daftar |
| Verifikasi email | 1 | Kirim dan cek kode | Form kode | Layar kode |
| Login | 1 | Cek akun, beri token | Form login | Layar login |
| Lupa password | 1 | Kirim dan cek kode, ganti password | Form email, kode, password baru | Layar email, kode, password baru |
| Logout | 1 | Cabut refresh token | Tombol logout, hapus cookie | Tombol logout, hapus token |
| Login dengan Google | 2 | Verifikasi token Google | Tombol Google | Tombol Google |

### {{Data}}

| Fitur | Rilis | BE (API) | Web | Mobile |
| --- | --- | --- | --- | --- |
| Lihat daftar | 1 | Kirim data milik user | Halaman daftar | Layar daftar |
| Detail | 1 | Kirim satu data | Halaman detail | Layar detail |
| Tambah | 1 | Validasi dan simpan | Form tambah | Layar tambah |
| Ubah | 1 | Perbarui data | Tombol ubah | Layar ubah |
| Hapus | 1 | Hapus data | Tombol hapus | Tombol hapus |
| [ISI: fitur khas app] | [1/2] | | | |
| Sinkron realtime (opsional) | 2 | Kirim event perubahan | Daftar ikut berubah | Daftar ikut berubah |
| Lampiran foto (opsional) | 2 | Simpan foto di folder lokal | Pilih file | Pilih dari galeri |
| Link ke data (opsional) | 2 | Pakai endpoint detail | Salin link | Buka dari link |

### Tampilan dan bahasa

| Fitur | Rilis | BE (API) | Web | Mobile |
| --- | --- | --- | --- | --- |
| Mode gelap | 2 | tidak ada | Pilihan tema | Pilihan tema |
| Bahasa Indonesia dan Inggris | 2 | Email sesuai bahasa | Pilihan bahasa | Pilihan bahasa |

Warna tema dan teks terjemahan disiapkan sejak Rilis 1 supaya layar tidak perlu dibongkar lagi di Rilis 2.

### Aturan

- [ISI: aturan input dan batasan {{data}}]
- Satu email hanya untuk satu akun.
- Password 8 sampai 72 karakter.
- User hanya bisa melihat dan mengubah datanya sendiri. [ISI: ubah kalau ada role lain]
- Akun email harus diverifikasi dengan kode sebelum bisa login.
- Login Google dan email yang sama membuka akun dan data yang sama.
- Login bertahan 7 hari sejak aplikasi terakhir dipakai.

**Tidak dibuat:** [ISI: fitur yang sengaja tidak dibuat]

## 4. Kapan selesai

Semua jalan di Mac, tanpa layanan berbayar. Hasilnya ditunjukkan lewat repo GitHub publik dengan README dan video demo. Nomor versi dinaikkan setiap rilis.

### Rilis 1

- [ ] User bisa register, login, dan logout di web.
- [ ] Kode verifikasi sampai di email dan user langsung masuk setelah memasukkannya.
- [ ] Password bisa diganti lewat kode email di web.
- [ ] Tambah, ubah, dan hapus {{data}} berjalan di web.
- [ ] [ISI: hasil yang bisa dicek untuk fitur khas app]
- [ ] User tidak bisa membuka data milik user lain.
- [ ] Semua test lulus.
- [ ] `.env` tidak ada di repo maupun riwayat commit; `.env.example` lengkap tanpa nilai rahasia.
- [ ] Dari clone baru, isi `.env`, lalu `docker compose up --build` langsung jalan.
- [ ] `npm audit` sudah dijalankan dan hasilnya ditangani.
- [ ] README berisi screenshot, diagram arsitektur, badge CI, cara menjalankan, dan link video demo web.

### Rilis 2

- [ ] Aplikasi mobile: semua yang ada di Rilis 1 berjalan di HP dan sinkron dengan web.
- [ ] Login Google berhasil di web dan mobile.
- [ ] Foto yang diunggah tampil di web dan mobile.
- [ ] Link {{SLUG}}:// membuka detail {{data}} di aplikasi Android.
- [ ] Mode gelap bisa dipilih di web dan mobile, dan semua layar tetap terbaca.
- [ ] Aplikasi bisa dipakai dalam bahasa Indonesia dan Inggris, termasuk email kode.
- [ ] Semua yang di Rilis 1 dicek lagi.
- [ ] `http://localhost:3001` dan sidik jari SHA-1 kunci development build terdaftar di Google Cloud Console.
- [ ] README dan video demo sudah diperbarui: web dan HP berdampingan (Android lewat development build, iOS dari simulator), dan realtime kalau dipakai.
