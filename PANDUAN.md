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

Baca CLAUDE.md dan PANDUAN.md, lalu isi semua {{...}} dan [ISI] di docs/, README.md, CLAUDE.md, dan PROGRESS.md untuk app ini. Tentukan sendiri data utama, fitur, dan pecahan sesi di rencana-sesi.md. Jangan ubah docs/ui-ux.md.
Jangan coding dan jangan commit. Kalau ada yang benar-benar tidak bisa kamu putuskan sendiri, tanya sekali saja. Di akhir, cek dengan grep bahwa tidak ada {{ atau [ISI yang tersisa, lalu rangkum keputusan dan asumsimu.
```

Kalau mau Opus tidak menebak isi PRD dari nama saja, ganti baris pertama dengan satu kalimat ide, misalnya `App: Todo List untuk mahasiswa`.

Gaya UI/UX **tidak diubah per app**. Kalau ada yang perlu diubah (misalnya warna aksen), ubah di template, bukan di app.

## 3. Baca hasilnya

Periksa PRD, UI/UX, ERD, dan API. Pastikan tidak ada lagi `{{` atau `[ISI`.

## 4. Mulai coding

Pakai Sonnet (aturan lengkapnya di `CLAUDE.md`), lalu kirim:

```
Kerjakan sesi 1 di Rencana Sesi. Baca PROGRESS.md dulu, lalu dokumen di kolom Baca.
```

## 5. Kembalikan temuan ke template

Setelah app online, buka sesi di `~/PROJECTS`, lalu kirim (ganti nama foldernya):

```
Baca "Usulan untuk template" di app-[nama app]/PROGRESS.md. Tampilkan dulu usulannya.
Yang aku setujui, masukkan ke app-template (docs/ kalau terdampak). Jangan bawa hal yang khusus app itu.
```

## Isian

| Isian | Arti | Contoh |
| --- | --- | --- |
| `{{NAMA_APP}}` | Nama app | Todo List |
| `{{SLUG}}` | Nama folder, huruf kecil tanpa spasi | apptodo |
| `{{data}}` / `{{Data}}` | Benda utama yang dikelola | tugas / Tugas |
| `{{model}}` | Nama tabel dan endpoint (bahasa Inggris, jamak) | tasks |
| `{{MODEL}}` | Awalan kode error (tunggal, huruf besar) | TASK |

App dengan lebih dari satu data utama: ulangi bagian `{{data}}` di PRD, ERD, API, dan Rencana Sesi.

## Isi dokumen

| Jenis | File |
| --- | --- |
| Selalu sama | auth, keamanan, testing, arsitektur |
| Diisi per app | prd, ui-ux, erd, api, rencana-sesi |

Kalau fitur opsional (Login Google, foto, mode gelap) tidak akan dipakai, hapus barisnya di PRD, UI/UX, API, ERD, Rencana Sesi, dan PROGRESS.md.
