# Testing {{NAMA_APP}}

Porsi terbesar di integration test API, karena semua aturan dicek di sana.

## Alat

| Jenis | Alat | Yang dites |
| --- | --- | --- |
| Unit | Vitest | Logika di `src/server/` dan `src/lib/` |
| Integration | Vitest + database test | Route handler: endpoint, validasi, hak akses |
| Komponen | Vitest + Testing Library | Form dan daftar {{data}} |
| E2E | Playwright | Daftar, verifikasi, masuk, tambah, ubah, hapus |

## Test wajib

Tiap aturan di PRD (bagian Aturan), Auth, Keamanan, dan Kondisi serta Validasi form di UI/UX punya minimal satu test, untuk fitur yang sedang dikerjakan. Selain itu:

- [ ] Alur utama berhasil: register, verifikasi, login, lalu tambah, ubah, dan hapus {{data}}.
- [ ] User A tidak bisa membaca, mengubah, atau menghapus {{data}} (termasuk fotonya) milik user B.
- [ ] Request tanpa token dan field yang tidak dikenal ditolak.
- [ ] Token Google tidak valid ditolak; Google ditiru saat test. (kalau ada)

## Kapan dijalankan

| Test | Dijalankan |
| --- | --- |
| Unit, integration, komponen | Lokal di setiap sesi (cukup bagian yang berubah); semuanya di GitHub Actions |
| E2E | Manual sebelum deploy |

## Aturan

- Database test terpisah dari database development.
- Satu bagian dianggap selesai kalau test-nya lulus di komputer sendiri; tidak perlu menunggu Actions.
