# {{NAMA_APP}}

[ISI: satu kalimat tentang app]. App web Next.js (tampilan dan API jadi satu) yang di-deploy ke Vercel. Semua keputusan ada di `docs/`.

## Wajib sebelum coding

- Semua sesi coding (1-8) memakai **Sonnet**. Satu-satunya sesi yang memakai **Opus** adalah sesi mengisi dokumen (sebelum sesi 1, lihat `PANDUAN.md`), selain untuk masalah yang macet. Haiku tidak dipakai.
- Plugin **Design**, **Security Guidance**, dan **Engineering** terpasang, tetapi hanya dipanggil di sesi yang tercantum di tabel "Plugin per sesi" di `docs/rencana-sesi.md`.
- Model tidak diganti di tengah sesi. Kalau macet (gagal dua kali di masalah yang sama), catat di `PROGRESS.md`, lalu minta user membuka sesi baru dengan Opus untuk masalah itu saja.

Di awal setiap sesi coding, cek plugin. Kalau ada yang kurang atau sesinya berjalan di Opus (lebih boros kuota), beri tahu user, lalu lanjutkan.

## Awal setiap sesi

1. Baca `PROGRESS.md`.
2. Buka `docs/rencana-sesi.md`, cari sesi yang diminta.
3. Baca hanya dokumen di kolom Baca sesi itu.

Nama di kolom Baca sama dengan nama file di `docs/` (huruf kecil; UI/UX = `ui-ux.md`).

## Aturan

- Kerjakan sesi yang diminta saja. Jangan mengerjakan target sesi lain.
- Kalau user meminta beberapa sesi berurutan dalam satu percakapan (misalnya "sesi 2 dan 3"), kerjakan satu per satu: selesaikan target, test lulus, perbarui `PROGRESS.md`, dan commit sebelum mulai sesi berikutnya. Panggil plugin yang tercantum untuk masing-masing sesi. Kalau percakapan sudah terasa panjang atau ada masalah yang macet, berhenti setelah commit dan minta user membuka sesi baru.
- Jangan menambah fitur yang tidak ada di `docs/prd.md`.
- Gaya UI/UX sudah terkunci di `docs/ui-ux.md` (tanpa mockup gambar): pakai tokennya, Inter, dan ikon Lucide. Jangan membuat font, warna, atau SVG sendiri. Sesi 4 dan 8 memeriksa screenshot terhadap `ui-ux.md` dengan design-critique sebelum commit.
- Fitur bertanda Opsional (sesi 6-8) tidak dibuat sebelum user memintanya.
- Susunan sengaja sederhana: jangan menambah aplikasi mobile, backend terpisah, Docker, Redis, worker, atau realtime.
- Kalau dokumen kurang jelas atau saling bertentangan, tanya dulu.
- Kalau keputusan berubah, perbarui dokumen di `docs/` pada sesi yang sama.

## Menjalankan app

Kalau user bilang "jalankan app":

1. Kalau kode belum ada, bilang bahwa sesi 1 harus dikerjakan dulu, lalu berhenti.
2. Cek alat di `README.md` (`git --version`, `node -v`).
3. Kalau ada yang kurang, sebutkan apa yang akan dipasang dan caranya. Pasang hanya setelah user mengizinkan. Langkah yang butuh password, persetujuan lisensi, atau klik di layar dikerjakan user.
4. Kalau `.env` belum ada, buat dari `.env.example`, isi `JWT_SECRET` acak, dan minta user mengisi koneksi Neon. Jangan menimpa `.env` yang sudah ada, dan jangan menampilkan isinya.
5. Jalankan sesuai `README.md`, lalu pastikan `/api/health` menjawab dan web terbuka.
6. Laporkan alamat yang bisa dibuka. Kalau gagal, sebutkan errornya; mengubah kode mengikuti aturan "Wajib sebelum coding".

Di sesi 1, coba semua perintah di `README.md` dan betulkan yang salah. Kalau alat atau perintah berubah, perbarui `README.md` di sesi itu juga.

## Usulan untuk template

Kalau saat bekerja ketemu dokumen yang salah, kurang, atau aturan yang tidak cocok, dan itu bisa terjadi juga di app lain, perbaiki di app ini lalu catat satu baris di `PROGRESS.md` bagian "Usulan untuk template". Hal yang khusus app ini tidak dicatat. Jangan mengubah folder `app-template` dari sesi app.

## Akhir setiap sesi

Test bagian yang dikerjakan lulus di komputer sendiri, `PROGRESS.md` diperbarui, lalu commit. Jangan menunggu GitHub Actions.

Setelah sesi 5 (deploy) selesai: push ke `main` langsung naik ke produksi. Kerja di branch lain, dan jangan push atau merge ke `main` tanpa diminta.
