# PRD {{NAMA_APP}}

## 1. Kenapa

**Masalah:** [ISI: masalah yang dialami user, satu kalimat]

**Tujuan:** [ISI: apa yang bisa dilakukan user setelah app jadi]

## 2. Untuk siapa

[ISI: siapa pemakainya, dan role apa saja]

## 3. Apa

App web. **Inti** dibuat dulu (sesi 1-5) sampai online. **Opsional** (sesi 6-8) menyusul kalau mau.

### Akun

| Fitur | Bagian | API | Halaman |
| --- | --- | --- | --- |
| Register | Inti | Buat akun | Form daftar |
| Verifikasi email | Inti | Kirim dan cek kode | Form kode |
| Login | Inti | Cek akun, beri token | Form login |
| Lupa password | Inti | Kirim dan cek kode, ganti password | Form email, kode, password baru |
| Logout | Inti | Cabut refresh token | Tombol logout |
| Login dengan Google | Opsional | Verifikasi token Google | Tombol Google |

### {{Data}}

| Fitur | Bagian | API | Halaman |
| --- | --- | --- | --- |
| Lihat daftar | Inti | Kirim data milik user | Halaman daftar |
| Detail | Inti | Kirim satu data | Halaman detail |
| Tambah | Inti | Validasi dan simpan | Form tambah |
| Ubah | Inti | Perbarui data | Tombol ubah |
| Hapus | Inti | Hapus data | Tombol hapus |
| [ISI: fitur khas app] | [Inti/Opsional] | | |
| Lampiran foto | Opsional | Simpan foto di Vercel Blob | Pilih file |
| Mode gelap | Opsional | tidak ada | Pilihan tema |

Warna selalu dipakai lewat token, supaya mode gelap bisa ditambah tanpa membongkar halaman.

### Aturan

- [ISI: aturan input dan batasan {{data}}]
- Satu email hanya untuk satu akun.
- Password 8 sampai 72 karakter.
- User hanya bisa melihat dan mengubah datanya sendiri. [ISI: ubah kalau ada role lain]
- Akun email harus diverifikasi dengan kode sebelum bisa login.
- Login Google dan email yang sama membuka akun dan data yang sama.
- Login bertahan 7 hari sejak app terakhir dipakai.
- Foto (kalau ada): satu per {{data}}, JPG, PNG, atau WebP, maksimal 2 MB, data lokasi dibuang. Foto lama dihapus saat diganti atau saat {{data}}nya dihapus.

**Tidak dibuat:** aplikasi mobile, realtime, deeplink, dua bahasa. [ISI: fitur lain yang sengaja tidak dibuat]

## 4. Kapan selesai

Hasilnya ditunjukkan lewat app yang online, repo GitHub publik dengan README, dan video demo.

### Inti

- [ ] User bisa register, login, dan logout.
- [ ] Kode verifikasi sampai di email dan user langsung masuk setelah memasukkannya.
- [ ] Password bisa diganti lewat kode email.
- [ ] Tambah, ubah, dan hapus {{data}} berjalan.
- [ ] [ISI: hasil yang bisa dicek untuk fitur khas app]
- [ ] User tidak bisa membuka data milik user lain.
- [ ] Semua test lulus dan `npm audit` sudah ditangani.
- [ ] `.env` tidak ada di repo maupun riwayat commit; `.env.example` lengkap tanpa nilai rahasia.
- [ ] App online di Vercel; daftar sampai tambah {{data}} berhasil di sana.
- [ ] README berisi screenshot, diagram arsitektur, badge CI, cara menjalankan, alamat app, dan link video demo.

### Opsional (yang dikerjakan saja)

- [ ] Login Google berhasil.
- [ ] Foto yang diunggah tampil.
- [ ] Mode gelap bisa dipilih dan semua halaman tetap terbaca.
