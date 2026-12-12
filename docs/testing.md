# Testing {{NAMA_APP}}

Test wajib ada di BE dan web; mobile menyusul di Rilis 2. Porsi terbesar di integration test BE, karena semua aturan dicek di sana.

## Alat

| Bagian | Jenis | Alat | Yang dites |
| --- | --- | --- | --- |
| BE | Unit | Jest atau Vitest (ikut bawaan proyek) | Logika service |
| BE | Integration | Supertest + database khusus test | Endpoint, validasi, hak akses |
| Web | Komponen | Vitest + Testing Library | Form dan daftar {{data}} |
| Web | E2E | Playwright | Login, tambah, ubah, hapus |
| Mobile (Rilis 2) | Komponen | jest-expo + React Native Testing Library | Layar dan form |
| Mobile (Rilis 2) | E2E | Maestro | Alur yang sama dengan web |

## Test wajib

### Rilis 1: akun

- [ ] Register dan login berhasil, email dobel ditolak.
- [ ] Email yang hanya beda huruf besar dianggap sama.
- [ ] Password kurang dari 8 atau lebih dari 72 karakter ditolak.
- [ ] Password berisi emoji atau huruf non-latin ditolak.
- [ ] Register memasukkan pekerjaan email ke antrean, dan worker mengirimnya.
- [ ] Login sebelum verifikasi ditolak; kalau password benar, kode baru dikirim.
- [ ] Kode salah, kedaluwarsa, atau sudah 5 kali salah ditolak.
- [ ] Kode verifikasi tidak bisa dipakai untuk reset password, dan sebaliknya.
- [ ] Access token habis bisa diperbarui dengan refresh token.
- [ ] Refresh token lama, kedaluwarsa, atau sesudah logout ditolak.
- [ ] Reset password mengganti password dan mencabut semua sesi.
- [ ] Password tidak bisa diganti tanpa `resetToken`, atau dengan token yang sudah dipakai.
- [ ] Request keenam dalam satu menit ditolak untuk login, register, lupa password, kirim ulang kode, dan verifikasi kode.

### Rilis 1: data dan tampilan

- [ ] Tambah, ubah, dan hapus {{data}} berhasil.
- [ ] [ISI: satu cek untuk tiap aturan input di PRD]
- [ ] [ISI: urutan daftar sesuai PRD]
- [ ] User A tidak bisa membaca, mengubah, atau menghapus {{data}} user B.
- [ ] Request tanpa token ditolak.
- [ ] Field yang tidak dikenal di body ditolak.
- [ ] Event realtime sampai ke pemilik, tidak ke user lain. (Rilis 2, kalau pakai realtime)
- [ ] Logout memutus koneksi realtime. (kalau pakai realtime)
- [ ] Setelah verifikasi, dan saat membuka aplikasi dengan sesi aktif, user langsung ke daftar {{data}}.
- [ ] Web dan mobile: error muncul setelah input ditinggalkan, dan tombol nonaktif selama form tidak valid atau sedang mengirim.
- [ ] Aksi yang gagal menampilkan pesan dan mengembalikan data seperti semula.

### Rilis 2

- [ ] Token Google tidak valid ditolak (Google ditiru saat test).
- [ ] Login Google pada email terdaftar membuka akun yang sama.
- [ ] Foto lebih dari 2 MB atau bukan gambar ditolak.
- [ ] Data lokasi GPS pada foto terbuang.
- [ ] User A tidak bisa mengunggah atau menghapus foto di {{data}} user B.
- [ ] Link {{data}} membuka detail yang benar, juga setelah login.
- [ ] Pilihan tema tetap sama setelah aplikasi dibuka ulang.
- [ ] Teks, pesan error, dan email tampil sesuai bahasa yang dipilih.
- [ ] `id.json` dan `en.json` punya kunci yang sama.

## Kapan dijalankan

| Test | Dijalankan |
| --- | --- |
| Test bagian yang sedang dikerjakan (BE, `packages/shared`, komponen web atau mobile) | Lokal di setiap sesi; cukup bagian yang berubah |
| Semua test non-E2E | Otomatis di GitHub Actions saat pull request dan saat masuk ke `main`, hanya untuk folder yang berubah |
| E2E (Playwright dan Maestro) | Manual sebelum tiap rilis |

## Aturan

- Database test terpisah dari database development.
- Satu bagian dianggap selesai kalau test-nya lulus di komputer sendiri; Actions menjadi gerbang sebelum merge, bukan penunggu tiap sesi.
- E2E cukup satu alur utama per platform: daftar, verifikasi, masuk, tambah, ubah, hapus. Layar lain dicakup test komponen.
