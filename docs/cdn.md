> Opsional. Hapus file ini kalau app tidak menyimpan foto.

# CDN

Foto {{data}} disimpan di Cloudflare R2 dan dikirim lewat CDN; database hanya menyimpan nama filenya.

Fitur ini dikerjakan di **Rilis 2**.

## Alur upload

1. Client mengecilkan foto (sisi terpanjang 1600 px), lalu mengirimnya ke API.
2. API memeriksa pemilik {{data}}, jenis, dan ukuran file.
3. API membuang data tambahan foto (misalnya lokasi GPS), menyimpan file dengan nama acak, lalu mencatat `photo_key`.
4. API mengembalikan {{data}} berisi `photoUrl` dan mengirim `{{model}}:updated`.
5. Client memuat foto langsung dari CDN.

## Aturan

- Satu {{data}} satu foto: JPG, PNG, atau WebP, maksimal 2 MB.
- Foto diganti dengan nama file baru, supaya cache lama tidak tampil.
- Foto lama dihapus saat diganti atau saat {{data}}nya dihapus.
- Saat ngoding, foto disimpan di folder lokal (`STORAGE_DRIVER=local`).
- Saat menambah {{data}} berfoto, {{data}} disimpan dulu baru fotonya. Kalau foto gagal, {{data}} tetap ada dan muncul pesan untuk mencoba lagi.
- Saat ngoding, API menyajikan folder foto di `/uploads` dan `CDN_URL` diarahkan ke sana, memakai IP Mac supaya bisa dibuka dari HP.

Siapa pun yang memegang URL foto bisa membukanya. Nama acak membuatnya sulit ditebak, tetapi cara ini tidak cocok untuk file rahasia.
