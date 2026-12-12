# Cara memakai template

## 1. Salin folder

```
cd ~/PROJECTS
cp -R template-app nama-app-baru
```

## 2. Isi dokumennya

Buka sesi di folder app baru dengan model Sonnet, lalu kirim (ganti bagian dalam kurung):

```
Aku mau buat app [nama] untuk [siapa], supaya [tujuan]. Fitur utamanya [fitur].
Baca PANDUAN.md, lalu isi semua {{...}} dan [ISI] di docs/ (kecuali {{DOMAIN}} di docs/online.md, biarkan), README.md, CLAUDE.md, dan PROGRESS.md.
Gaya UI/UX sudah dikunci di docs/ui-ux.md: jangan mencari gaya baru, ikuti token, font, ikon, dan komponennya.
Tidak perlu mockup gambar; tulis isi layar data app ini di docs/ui-ux.md saja.
Tanya dulu kalau ada yang belum jelas. Jangan coding.
```

Gaya UI/UX **tidak diubah per app**. Kalau ada yang perlu diubah (misalnya warna aksen), ubah di template, bukan di app.

## 3. Baca hasilnya

Periksa PRD, UI/UX, ERD, dan API. Pastikan tidak ada lagi `{{` atau `[ISI`, kecuali `{{DOMAIN}}` di `docs/online.md` (diisi nanti, kalau mau online).

## 4. Mulai coding

Semua sesi memakai Sonnet. Plugin tiap sesi ada di tabel "Model dan plugin per sesi" di `docs/rencana-sesi.md`. Pakai Opus hanya kalau sebuah masalah macet, dan ganti model hanya di batas sesi. Kirim:

```
Kerjakan sesi 1 di Rencana Sesi. Baca PROGRESS.md dulu, lalu dokumen di kolom Baca.
```

## 5. Kembalikan temuan ke template

Selesai satu rilis, buka sesi di `~/PROJECTS`, lalu kirim (ganti nama foldernya):

```
Baca "Usulan untuk template" di [nama-app]/PROGRESS.md. Tampilkan dulu usulannya.
Yang aku setujui, masukkan ke template-app (docs/ kalau terdampak). Jangan bawa hal yang khusus app itu.
```

## Isian

| Isian | Arti | Contoh |
| --- | --- | --- |
| `{{NAMA_APP}}` | Nama app | Todo List |
| `{{SLUG}}` | Nama folder dan skema link, huruf kecil tanpa spasi | apptodo |
| `{{PAKET_ANDROID}}` | Nama paket Android, dipakai mulai sesi 7 (Rilis 2), tidak bisa diganti setelah APK dibagikan | com.yuda.apptodo |
| `{{DOMAIN}}` | Domain induk; hanya muncul di `docs/online.md`, diisi kalau mau online (sesi 12) | contoh.com |
| `{{data}}` / `{{Data}}` | Benda utama yang dikelola | tugas / Tugas |
| `{{model}}` | Nama tabel dan endpoint (bahasa Inggris, jamak) | tasks |
| `{{MODEL}}` | Awalan kode error (tunggal, huruf besar) | TASK |

App dengan lebih dari satu data utama: ulangi bagian `{{data}}` di PRD, ERD, API, dan Rencana Sesi.

## Mau online?

Semua app dibuat lokal dulu (jalan di komputer sendiri, tanpa layanan berbayar), sudah lengkap sebagai portfolio. Kalau nanti mau online (VPS, domain, HTTPS, APK), selesaikan Rilis 2 dulu, lalu kirim:

```
Kerjakan sesi 12 (online) di Rencana Sesi. Domainnya [domain]. Baca PROGRESS.md dulu, lalu docs/online.md dan dokumen di kolom Baca.
```

## Isi dokumen

| Jenis | File |
| --- | --- |
| Selalu sama | auth, keamanan, devops, testing, rilis, arsitektur, online |
| Diisi per app | prd, ui-ux, erd, api, rencana-sesi |
| Opsional | realtime, cdn, deeplink |

Kalau modul opsional tidak dipakai, hapus filenya dan juga barisnya di PRD, UI/UX, API, ERD, Arsitektur, Keamanan, DevOps, Testing, Rilis, Rencana Sesi, dan PROGRESS.md.
