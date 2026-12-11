# UI/UX

Tampilan sederhana dan seragam di web dan mobile: layar akun yang tetap, layar data sesuai app, satu warna utama.

## Alur

```
Buka aplikasi
  |-- sesi masih ada --> Daftar {{data}}
  +-- tidak ada sesi --> Login

Login (email; Google di R2) --> Daftar {{data}}
Register --> Verifikasi kode --> Daftar {{data}}
Lupa password (email) --> Kode reset --> Password baru --> Login

Daftar {{data}} --> Detail / Tambah / Ubah
Daftar {{data}} --> Logout --> Login
```

Kalau login dengan akun yang belum diverifikasi, user diarahkan ke Verifikasi kode.

## Layar

Tanda **R2** berarti baru dibuat di Rilis 2; selebihnya Rilis 1.

| Layar | Isi |
| --- | --- |
| Register | Email, password (bisa ditampilkan), tombol Daftar, link ke Login; R2: tombol Google |
| Login | Email, password (bisa ditampilkan), tombol Masuk, link Lupa password, link ke Register; R2: tombol Google |
| Daftar {{data}} | [ISI: isi tiap item], tombol Tambah, menu Pengaturan |
| Tambah / Ubah | [ISI: input], tombol Simpan, tombol Batal; R2 (opsional): pilih atau hapus foto |
| Detail {{data}} | [ISI: yang ditampilkan], tombol Ubah dan Hapus; R2 (opsional): foto, tombol Salin link |
| Verifikasi kode | Input 6 angka, tombol Verifikasi, kirim ulang dengan hitung mundur 60 detik, link Ganti email (kembali ke Register) |
| Lupa password | Input email, tombol Kirim kode, link ke Login |
| Kode reset | Input 6 angka, tombol Verifikasi, kirim ulang dengan hitung mundur 60 detik |
| Password baru | Input password baru (bisa ditampilkan), tombol Simpan, lalu ke Login |

### Isi daftar {{data}}

- [ISI: urutan dan pengelompokan]
- Ketuk item untuk membuka detail.
- Menu Pengaturan berisi Logout; R2 menambah pilihan Tema dan Bahasa.

## Kondisi

| Kondisi | Yang tampil |
| --- | --- |
| Loading | Indikator berputar; tombol dinonaktifkan saat mengirim |
| Kosong | "Belum ada {{data}}" dan tombol Tambah |
| Input salah | Pesan merah di bawah input |
| Gagal memuat | Pesan error dan tombol Coba lagi |
| Berhasil | Daftar langsung berubah |
| Sesi habis | Kembali ke Login |
| Koneksi putus | Tulisan kecil "Menyambung lagi…"; setelah tersambung, daftar dimuat ulang |
| {{Data}} yang dibuka dihapus di perangkat lain | Pesan "{{Data}} sudah dihapus", lalu kembali ke daftar |
| Aksi gagal (simpan, ubah, hapus) | Pesan singkat di bawah layar; data kembali seperti semula |

## Validasi form

Berlaku untuk semua form di web dan mobile, dengan React Hook Form dan Zod (mode `onTouched`).

| Kapan | Yang terjadi |
| --- | --- |
| Mengetik pertama kali | Belum ada pesan error |
| Pindah dari input | Pesan error muncul kalau salah |
| Memperbaiki input | Pesan hilang begitu isinya benar |
| Form belum lengkap atau salah | Tombol nonaktif; dicek sambil mengetik |
| Sedang mengirim | Tombol nonaktif dengan loading |
| Ditolak server | Pesan di atas tombol |

- Syarat ditulis di bawah input sejak awal, misalnya "Minimal 8 karakter".
- Validasi di FE hanya untuk kenyamanan; BE tetap memeriksa semuanya.

## Gaya

| Bagian | Pilihan |
| --- | --- |
| Kesan | Minimalis dan lembut: banyak ruang kosong, tanpa latar putih menyilaukan atau teks hitam pekat |
| Font | Bawaan sistem |
| Jarak | Kelipatan 4 px, umumnya 8 atau 16 |
| Sudut | Tombol dan input 12 px, kartu 16 px |
| Daftar {{data}} | Dikelompokkan dalam kartu; Ubah dan Hapus berupa ikon abu-abu |
| Ikon | SVG buatan sendiri, tanpa library ikon; kanvas 24x24, warna mengikuti teks (currentColor). Web: komponen SVG; mobile: react-native-svg. Kecuali logo Google (R2): pakai logo resminya |

### Warna

Terang dipakai sejak Rilis 1; gelap menyusul di R2.

| Warna | Terang | Gelap |
| --- | --- | --- |
| Latar | #F7F8FA | #14161B |
| Kartu dan input | #FFFFFF | #1C1F26 |
| Teks | #1F2937 | #E6E8EC |
| Teks abu-abu | #5B6472 | #9AA1AE |
| Utama | #3B5BDB | #8EA2FF |
| Bahaya | #C93C37 | #F08A85 |
| Garis kartu | #E5E7EC | #2A2E37 |
| Garis input | #8A919E | #6B7280 |
| Tombol nonaktif | #E9EBF0 | #2A2E37 |

## Mode gelap (R2)

Awalnya mengikuti pengaturan perangkat; user bisa memilih Terang, Gelap, atau Ikuti perangkat, dan pilihannya disimpan di perangkat itu.

- Warna dipakai lewat nama (latar, teks, utama, bahaya), bukan kode warna langsung di komponen.
- Web memakai `next-themes`; mobile memakai `useColorScheme` dan `AsyncStorage`.
- Di mode gelap, teks pada tombol utama berwarna gelap #14161B.

## Bahasa (R2)

Bahasa Indonesia dan Inggris; awalnya mengikuti bahasa perangkat (selain keduanya memakai Inggris), bisa diganti manual dan disimpan di perangkat.

- Pilihan bahasa ada di Login, Register, dan menu Pengaturan.
- Semua teks diambil dari file `id.json` dan `en.json`, termasuk pesan validasi dan error.
- Web memakai `next-intl` tanpa awalan bahasa di URL, supaya link {{data}} tidak berubah.
- Mobile memakai `i18next`, `react-i18next`, dan `expo-localization`.
- Isi yang ditulis user tidak diterjemahkan.

## Komponen

Tombol, input, item {{data}}, pesan error, dan tampilan kosong.

## Beda platform

- Web: konten di tengah, lebar maksimal 640 px; Tambah / Ubah berupa form di halaman daftar.
- Mobile: Tambah / Ubah berupa layar sendiri; tombol minimal setinggi 44 px.
- Keduanya: hapus {{data}} meminta konfirmasi.
- Web: layar akun memakai form yang sama dengan mobile, ditaruh di tengah halaman.

## Gambar layar

Layar akun selalu sama. Gambar layar data dibuat per app. Kalau gambar berbeda dengan teks, ikuti teksnya.

![Mobile: layar akun](mockup/mobile-akun.png)
