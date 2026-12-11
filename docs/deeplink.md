> Opsional. Hapus file ini kalau app tidak perlu link ke aplikasi.

# Deeplink

Satu link, `https://app.{{DOMAIN}}/{{model}}/<id>`, membuka aplikasi Android kalau terpasang, atau web kalau tidak.

Fitur ini dikerjakan di **Rilis 2**. Nama paket Android `{{PAKET_ANDROID}}` sudah dipakai sejak sesi mobile pertama (Rilis 1), karena tidak bisa diganti setelah APK dibagikan.

## Perilaku

| Kondisi | Hasil |
| --- | --- |
| Android, aplikasi terpasang | Aplikasi membuka detail {{data}} |
| Aplikasi tidak terpasang | Web membuka detail {{data}} |
| Belum login | Login dulu, lalu kembali ke {{data}} itu |
| {{Data}} milik user lain atau sudah dihapus | "{{Data}} tidak ditemukan" |
| Tombol kembali setelah dibuka dari link | Menuju Daftar {{data}}, bukan keluar aplikasi |

## Cara kerja

| Bagian | Yang disiapkan |
| --- | --- |
| Mobile | Expo Router; skema `{{SLUG}}://` dan intent filter untuk domain web |
| Android App Links | File `/.well-known/assetlinks.json` di web, berisi nama paket dan sidik jari SHA-256 kunci APK |
| iOS | Hanya skema `{{SLUG}}://` di simulator; Universal Links perlu akun Apple Developer berbayar |

Deeplink dites dengan development build, bukan Expo Go. Verifikasi App Links baru bisa dilakukan setelah web online dengan HTTPS.

- Setelah login, user hanya boleh diarahkan kembali ke alamat di dalam aplikasi sendiri (`/{{model}}/...`), tidak pernah ke situs lain.
- Link yang dibuka dari aplikasi chat kadang tetap tampil di browser bawaannya; halaman web tetap berfungsi.
