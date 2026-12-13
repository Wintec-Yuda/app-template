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

Tiap aturan di PRD (bagian Aturan), Auth, Keamanan, dan Kondisi serta Validasi form di UI/UX punya minimal satu test, untuk fitur yang sedang dikerjakan. Selain itu:

- [ ] Alur utama berhasil: register, verifikasi, login, lalu tambah, ubah, dan hapus {{data}}.
- [ ] User A tidak bisa membaca, mengubah, atau menghapus {{data}} (termasuk fotonya) milik user B.
- [ ] Request tanpa token dan field yang tidak dikenal ditolak.
- [ ] Event realtime sampai ke pemilik saja, dan logout memutus koneksi. (kalau pakai realtime)
- [ ] Token Google tidak valid ditolak; Google ditiru saat test. (Rilis 2)
- [ ] `id.json` dan `en.json` punya kunci yang sama. (Rilis 2)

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
