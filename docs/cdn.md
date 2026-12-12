> Opsional. Hapus file ini kalau app tidak menyimpan foto.

# CDN

Foto {{data}} disimpan di folder di Mac dan dibuka lewat API di `/uploads`; database hanya menyimpan nama filenya. CDN tidak dipakai karena semuanya lokal.

Fitur ini dikerjakan di **Rilis 2**.

## Alur upload

1. Client mengecilkan foto (sisi terpanjang 1600 px), lalu mengirimnya ke API.
2. API memeriksa pemilik {{data}}, jenis, dan ukuran file.
3. API membuang data tambahan foto (misalnya lokasi GPS), menyimpan file dengan nama acak, lalu mencatat `photo_key`.
4. API mengembalikan {{data}} berisi `photoUrl` dan mengirim `{{model}}:updated`.
5. Client memuat foto dari /uploads.

## Aturan

- Satu {{data}} satu foto: JPG, PNG, atau WebP, maksimal 2 MB.
- Foto diganti dengan nama file baru, supaya cache lama tidak tampil.
- Foto lama dihapus saat diganti atau saat {{data}}nya dihapus.
- Saat menambah {{data}} berfoto, {{data}} disimpan dulu baru fotonya. Kalau foto gagal, {{data}} tetap ada dan muncul pesan untuk mencoba lagi.
- PHOTO\_URL diarahkan ke /uploads memakai IP Mac, supaya foto bisa dibuka dari HP (Rilis 2).
- /uploads diberi header Cross-Origin-Resource-Policy: cross-origin, karena bawaan helmet memblokir foto di web.
- Penyimpanan file dibuat di modul storage, supaya nanti mudah dipindah ke CDN.

Siapa pun yang memegang URL foto bisa membukanya. Nama acak membuatnya sulit ditebak, tetapi cara ini tidak cocok untuk file rahasia.
