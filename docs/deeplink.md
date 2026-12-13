> Opsional. Hapus file ini kalau app tidak perlu link ke aplikasi.

# Deeplink

Link `{{SLUG}}://{{model}}/<id>` membuka detail {{data}} di aplikasi Android.

Fitur ini dikerjakan di **Rilis 2**. Nama paket Android `{{PAKET_ANDROID}}` sudah dipakai sejak sesi mobile pertama (sesi 7, Rilis 2), dan tidak diganti.

## Perilaku

| Kondisi | Hasil |
| --- | --- |
| Android, aplikasi terpasang | Aplikasi membuka detail {{data}} |
| Link web localhost:3001/{{model}}/\<id> di Mac | Web membuka detail {{data}} |
| Belum login | Login dulu, lalu kembali ke {{data}} itu |
| {{Data}} milik user lain atau sudah dihapus | "{{Data}} tidak ditemukan" |
| Tombol kembali setelah dibuka dari link | Menuju Daftar {{data}}, bukan keluar aplikasi |

## Cara kerja

| Bagian | Yang disiapkan |
| --- | --- |
| Mobile | Expo Router; skema `{{SLUG}}://` lewat intent filter |
| iOS | Hanya skema `{{SLUG}}://` di simulator |

Deeplink dites dengan development build, bukan Expo Go, memakai `npx uri-scheme open {{SLUG}}://{{model}}/<id> --android`.

- Setelah login, user hanya boleh diarahkan kembali ke alamat di dalam aplikasi sendiri (`/{{model}}/...`), tidak pernah ke situs lain.
- Tombol Salin link menyalin {{SLUG}}://{{model}}/\<id>. Aplikasi chat bisa saja tidak membuatnya bisa diketuk; ini batas versi lokal.
