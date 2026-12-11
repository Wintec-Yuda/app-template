# Cara memakai template

## 1. Salin folder

```
cd ~/PROJECTS
cp -R template-app nama-app-baru
```

## Pilih lokal atau online

AI wajib menanyakan ini di awal, dan tidak menebak.

| | Lokal | Online |
| --- | --- | --- |
| Jalan di | Komputer sendiri | VPS dengan domain |
| Biaya | Tanpa layanan berbayar | Server, domain, penyimpanan |
| Cocok untuk | Portfolio, belajar | App yang dipakai orang lain |
| Hasil rilis | README dan video demo | Web online dan APK |

- **Lokal:** salin semua isi `versi-lokal/` menimpa file yang sama, lalu hapus folder `versi-lokal/`.
- **Online:** hapus folder `versi-lokal/`, lalu hapus bagian "Pertama kali: lokal atau online" di `CLAUDE.md`.

Lakukan ini sebelum mengisi dokumen.

## 2. Isi dokumennya

Buka sesi di folder app baru dengan model Sonnet dan plugin Design, lalu kirim (ganti bagian dalam kurung):

```
Aku mau buat app [nama] untuk [siapa], supaya [tujuan]. Fitur utamanya [fitur].
Versinya [lokal atau online].
Baca PANDUAN.md, lalu isi semua {{...}} dan [ISI] di docs/, README.md, CLAUDE.md, dan PROGRESS.md.
Gaya UI/UX sudah dikunci di docs/ui-ux.md: jangan mencari gaya baru, ikuti token, font, ikon, dan komponennya.
Buat mockup layar data app ini saja (daftar, detail, form Tambah/Ubah, kosong, dialog hapus; web dan mobile) di docs/mockup/,
dengan menyalin docs/mockup/sumber/data-*.html dan mengganti isinya. Layar akun tidak dibuat ulang.
Tanya dulu kalau ada yang belum jelas. Jangan coding.
```

Gaya UI/UX **tidak diubah per app**. Kalau ada yang perlu diubah (misalnya warna aksen), ubah di template, bukan di app.

## 3. Baca hasilnya

Periksa PRD, UI/UX, ERD, dan API. Lihat gambar mockup layar datanya: cocok dengan isi app? Pastikan tidak ada lagi `{{` atau `[ISI`.

## 4. Mulai coding

Semua sesi memakai Sonnet. Plugin tiap sesi ada di tabel "Model dan plugin per sesi" di `docs/rencana-sesi.md`. Pakai Opus hanya kalau sebuah masalah macet, dan ganti model hanya di batas sesi. Kirim:

```
Kerjakan sesi 1 di Rencana Sesi. Baca PROGRESS.md dulu, lalu dokumen di kolom Baca.
```

## 6. Kembalikan temuan ke template

Selesai satu rilis, buka sesi di `~/PROJECTS`, lalu kirim (ganti nama foldernya):

```
Baca "Usulan untuk template" di [nama-app]/PROGRESS.md. Tampilkan dulu usulannya.
Yang aku setujui, masukkan ke template-app (docs/ dan versi-lokal/ kalau terdampak). Jangan bawa hal yang khusus app itu.
```

## Isian

| Isian | Arti | Contoh |
| --- | --- | --- |
| `{{NAMA_APP}}` | Nama app | Todo List |
| `{{SLUG}}` | Nama folder dan skema link, huruf kecil tanpa spasi | apptodo |
| `{{PAKET_ANDROID}}` | Nama paket Android, tidak bisa diganti setelah APK dibagikan | com.yuda.apptodo |
| `{{DOMAIN}}` | Domain induk (versi online saja) | contoh.com |
| `{{data}}` / `{{Data}}` | Benda utama yang dikelola | tugas / Tugas |
| `{{model}}` | Nama tabel dan endpoint (bahasa Inggris, jamak) | tasks |
| `{{MODEL}}` | Awalan kode error (tunggal, huruf besar) | TASK |

App dengan lebih dari satu data utama: ulangi bagian `{{data}}` di PRD, ERD, API, dan Rencana Sesi.

## Isi dokumen

| Jenis | File |
| --- | --- |
| Selalu sama | auth, keamanan, devops, testing, rilis, arsitektur |
| Diisi per app | prd, ui-ux, erd, api, rencana-sesi |
| Opsional | realtime, cdn, deeplink |

Kalau modul opsional tidak dipakai, hapus filenya dan juga barisnya di PRD, UI/UX, API, ERD, Arsitektur, Keamanan, DevOps, Testing, Rilis, Rencana Sesi, dan PROGRESS.md.
