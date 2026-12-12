> Opsional. Hapus file ini kalau app tidak perlu realtime.

# Realtime

Socket.IO hanya memberi kabar; data tetap diambil lewat REST.

- Token dicek saat koneksi dibuka: web lewat cookie (`withCredentials: true`), mobile (Rilis 2) lewat `auth.token`.
- Server memasukkan client ke room `user:<id>`.
- Server mengirim `{{model}}:created`, `{{model}}:updated`, atau `{{model}}:deleted` setelah data tersimpan.
- Client mengambil ulang `GET /{{model}}` saat menerima event dan saat tersambung kembali.
- Kalau koneksi ditolak karena access token habis, client melakukan refresh lalu menyambung lagi.
- Isi tiap event cukup `{ id }`, supaya layar Detail tahu {{data}} mana yang berubah atau dihapus.
- Kalau {{data}} yang sedang diubah berganti di perangkat lain, ketikan user tidak ditimpa; simpanan terakhir yang dipakai.
- Mobile (Rilis 2, sesi 7): saat aplikasi dibuka lagi dari background, sambung ulang dan ambil daftar.
- Saat logout, client memutus koneksi.
- Saat access token habis, server memutus koneksi; client refresh lalu menyambung lagi.

**Catatan untuk app lain:** susunan ini untuk satu server API. Kalau server API lebih dari satu, tambahkan Redis adapter untuk Socket.IO.
