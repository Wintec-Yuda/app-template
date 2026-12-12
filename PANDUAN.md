# Cara memakai template

## 1. Salin folder

```
cd ~/PROJECTS
cp -R app-template app-[nama app]
```

Nama folder app selalu `app-[nama app]` di `~/PROJECTS`.

## 2. Isi dokumennya

Buka sesi di folder app baru dengan model **Opus** (hanya untuk mengisi dokumen; sesi coding tetap Sonnet), lalu kirim (ganti bagian dalam kurung siku):

```
Nama app: [nama app]
Folder ini: ~/PROJECTS/app-[nama app]. Slug: nama folder tanpa strip (app-todo jadi apptodo).

Baca CLAUDE.md dan PANDUAN.md, lalu isi semua {{...}} dan [ISI] di docs/, README.md, CLAUDE.md, dan PROGRESS.md untuk app ini. Tentukan sendiri paket Android, data utama, fitur, modul opsional, dan pecahan sesi di rencana-sesi.md. Biarkan {{DOMAIN}} di docs/online.md, dan jangan ubah docs/ui-ux.md.
Jangan coding dan jangan commit. Kalau ada yang benar-benar tidak bisa kamu putuskan sendiri, tanya sekali saja. Di akhir, cek dengan grep bahwa tidak ada {{ atau [ISI yang tersisa, lalu rangkum keputusan dan asumsimu.
```

Kalau mau Opus tidak menebak isi PRD dari nama saja, ganti baris pertama dengan satu kalimat ide, misalnya `App: Todo List untuk mahasiswa`.

Gaya UI/UX **tidak diubah per app**. Kalau ada yang perlu diubah (misalnya warna aksen), ubah di template, bukan di app.

## 3. Baca hasilnya

Periksa PRD, UI/UX, ERD, dan API. Pastikan tidak ada lagi `{{` atau `[ISI`, kecuali `{{DOMAIN}}` di `docs/online.md` (diisi nanti, kalau mau online).

## 4. Mulai coding

Semua sesi coding memakai Sonnet. Plugin tiap sesi ada di tabel "Model dan plugin per sesi" di `docs/rencana-sesi.md`. Pakai Opus hanya kalau sebuah masalah macet, dan ganti model hanya di batas sesi. Kirim:

```
Kerjakan sesi 1 di Rencana Sesi. Baca PROGRESS.md dulu, lalu dokumen di kolom Baca.
```

## 5. Kembalikan temuan ke template

Selesai satu rilis, buka sesi di `~/PROJECTS`, lalu kirim (ganti nama foldernya):

```
Baca "Usulan untuk template" di app-[nama app]/PROGRESS.md. Tampilkan dulu usulannya.
Yang aku setujui, masukkan ke app-template (docs/ kalau terdampak). Jangan bawa hal yang khusus app itu.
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
