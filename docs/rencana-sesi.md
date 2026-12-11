# Rencana Sesi

Satu sesi untuk satu target yang hasilnya bisa dites.

## Sebelum mulai

Model dan plugin ditentukan per sesi, supaya kuota tidak habis di pekerjaan rutin. Di awal sesi, AI mengecek model dan plugin sesuai tabel di bawah. Kalau ada yang kurang, AI berhenti dan memberi tahu, tanpa menulis kode.

- **Opus:** sesi mengisi dokumen, arsitektur, auth dan keamanan, skema data, rilis, dan bug yang macet.
- **Sonnet:** pekerjaan rutin seperti CRUD, layar web dan mobile, styling, dan tes sederhana.
- Model tidak diganti di tengah sesi. Ganti di batas sesi. Kalau macet (gagal dua kali di masalah yang sama), catat di `PROGRESS.md`, lalu buka sesi baru dengan Opus.
- Ketiga plugin tetap terpasang, tetapi hanya dipanggil di sesi yang tercantum di tabel. Engineering juga boleh dipanggil kapan saja untuk debug atau code review kalau user meminta.

| Plugin | Dipakai untuk |
| --- | --- |
| Design | Meninjau tab UI/UX dan tampilan |
| Security Guidance | Memeriksa keamanan kode |
| Engineering | Keputusan arsitektur, strategi testing, code review, dan debug |

## Model dan plugin per sesi

Sesi mengisi dokumen (sebelum sesi 1) memakai Opus dengan plugin Design dan Engineering.

| Sesi | Model | Plugin |
| --- | --- | --- |
| 1 | Opus | Security Guidance, Engineering |
| 2 | Opus | Security Guidance |
| 3 | Opus | Security Guidance |
| 4 | Sonnet | Security Guidance |
| 5 | Sonnet | Design, Security Guidance |
| 6 | Sonnet | Design |
| 7 | Opus | Security Guidance |
| 8 | Sonnet | Design, Security Guidance |
| 9 | Sonnet | Design |
| 10 | Opus | Security Guidance, Engineering |
| 11 | Opus | Security Guidance |
| 12 | Sonnet | Security Guidance |
| 13 | Sonnet | Design |
| 14 | Sonnet | Design |
| 15 | Opus | Security Guidance, Engineering |

## Cara menentukan target

1. Ambil fitur dari PRD.
2. Urutkan menurut ketergantungan: auth sebelum data, API sebelum web dan mobile.
3. Pecah sampai tiap target punya satu hasil yang bisa dicek.
4. Kalau target menyentuh lebih dari satu aplikasi atau lebih dari satu fitur, pertimbangkan dipecah lagi.

## Daftar target

### Rilis 1

| Sesi | Target | Selesai kalau | Baca |
| --- | --- | --- | --- |
| 1 | Setup repo, Docker, Prisma, GitHub Actions, keamanan dasar, dan /health | Semua service jalan, test lulus di Actions | Arsitektur, DevOps, ERD, Keamanan |
| 2 | BE: register, verifikasi email, Redis, dan worker | Test verifikasi lulus, kode masuk di Mailpit | Auth, API, Keamanan, Testing |
| 3 | BE: login, token (termasuk setelah verifikasi), refresh token, logout, dan lupa password | Test auth lulus | Auth, API, Testing |
| 4 | BE: CRUD {{data}} | Test {{data}}, validasi, dan hak akses lulus | ERD, API, Keamanan, Testing |
| 5 | Web: akun; warna tema dan teks terjemahan disiapkan | Bisa daftar sampai masuk, dan ganti password | UI/UX, mockup, Auth, API, Testing |
| 6 | Web: {{data}} | Test komponen dan E2E web lulus | UI/UX, mockup, API, Testing |
| 7 | Realtime: gateway di BE dan event di web (opsional) | Test event lulus, dua tab sinkron | Realtime, API, Testing |
| 8 | Mobile: akun; warna tema dan teks terjemahan disiapkan | Bisa daftar sampai masuk di HP, dan ganti password | UI/UX, mockup, Auth, API, Testing |
| 9 | Mobile: {{data}} dan realtime | Test mobile lulus, sinkron dengan web | UI/UX, mockup, API, Realtime, Testing |
| 10 | Rilis 1: deploy, CD, backup harian, APK, dan halaman download | Daftar cek Rilis 1 di tab Rilis terpenuhi | Rilis, DevOps, Testing |

### Rilis 2

| Sesi | Target | Selesai kalau | Baca |
| --- | --- | --- | --- |
| 11 | Login Google: BE, web, mobile | Test login Google lulus di ketiganya | Auth, API, UI/UX, Testing |
| 12 | Foto dan CDN: BE, web, mobile (opsional) | Test upload lulus, foto tampil di web dan mobile | CDN, API, UI/UX, Keamanan, Testing |
| 13 | Deeplink: detail di web dan mobile (opsional) | Link {{SLUG}}:// membuka data yang benar | Deeplink, UI/UX, Testing |
| 14 | Mode gelap dan dua bahasa: web, mobile, dan email | Semua layar benar di kedua tema dan kedua bahasa | UI/UX, Auth, Testing |
| 15 | Rilis 2: deploy, APK baru, dan App Links | Daftar cek Rilis 2 di tab Rilis terpenuhi | Rilis, DevOps, Deeplink, Testing |

## Kalimat pembuka sesi

Salin, lalu ganti angkanya:

```
Kerjakan sesi 1 di Rencana Sesi. Baca PROGRESS.md dulu, lalu dokumen di kolom Baca.
```

## Di setiap sesi

- Awal: baca PROGRESS.md dan dokumen yang terkait target.
- Akhir: test lulus, PROGRESS.md diperbarui, lalu commit.
