# Rencana Sesi

Satu app Next.js yang di-deploy ke Vercel. **Inti** (sesi 1-5) berakhir dengan app online. **Opsional** (sesi 6-8) menyusul kalau mau.

Satu sesi untuk satu target yang hasilnya bisa dites.

## Plugin per sesi

Aturan model dan plugin ada di `CLAUDE.md`. Tanda `-` berarti tidak ada plugin: cukup ikuti dokumen di kolom Baca. Engineering juga boleh dipanggil kapan saja untuk debug atau code review kalau user meminta.

| Plugin | Dipakai untuk |
| --- | --- |
| Design | Design-critique (hierarki, konsistensi dengan gaya di `ui-ux.md`) dan aksesibilitas tampilan |
| Security Guidance | Memeriksa keamanan kode |
| Engineering | Keputusan arsitektur, strategi testing, code review, dan debug |

Sesi mengisi dokumen (sebelum sesi 1) memakai **Opus** dengan plugin Design dan Engineering; tidak ada kode ditulis di sesi ini.

| Sesi | Plugin |
| --- | --- |
| 1 | Security Guidance, Engineering |
| 2 | Security Guidance |
| 3 | - |
| 4 | Design |
| 5 | Security Guidance, Engineering |
| 6 | Security Guidance |
| 7 | Security Guidance |
| 8 | Design |

## Aturan tampilan (sesi 4 dan 8)

- Tidak ada mockup. Sebelum menulis halaman, baca `docs/ui-ux.md`. Pakai token, Inter, ikon Lucide, dan komponen di sana; jangan membuat SVG, warna, atau font sendiri.
- Sebelum commit: ambil screenshot tiap halaman (1280 px dan 390 px), periksa satu per satu terhadap aturan di `ui-ux.md` (jarak, ukuran huruf, token warna, ikon, keadaan kosong, dialog, toast, hover, pressed, fokus, dan animasi), lalu perbaiki yang menyimpang.
- Panggil plugin Design: **design-critique** dan **accessibility-review**. Catat hasilnya satu-dua baris di `PROGRESS.md`.

## Daftar target

### Inti

| Sesi | Target | Selesai kalau | Baca |
| --- | --- | --- | --- |
| 1 | Setup Next.js, Prisma, Neon, GitHub Actions, keamanan dasar, dan /api/health | App jalan lokal, /api/health menjawab, test lulus | Arsitektur, ERD, Keamanan |
| 2 | Auth lengkap di server (register, verifikasi email, login, refresh token, logout, lupa password, rate limit) | Test auth lulus, kode muncul di `.mail/` | Auth, API, ERD, Keamanan, Testing |
| 3 | CRUD {{data}} di server | Test {{data}}, validasi, dan hak akses lulus | PRD, ERD, API, Keamanan, Testing |
| 4 | Halaman akun dan {{data}} | Bisa daftar sampai masuk, ganti password, dan kelola {{data}}; test komponen dan E2E lulus; screenshot sudah diperiksa | UI/UX, Auth, API, Testing |
| 5 | Deploy ke Vercel, README, dan video demo | Daftar cek Inti di PRD terpenuhi | PRD, Arsitektur, Keamanan |

### Opsional

| Sesi | Target | Selesai kalau | Baca |
| --- | --- | --- | --- |
| 6 | Login Google | Test login Google lulus | Auth, API, UI/UX, Testing |
| 7 | Foto di Vercel Blob | Test upload lulus, foto tampil | PRD, API, ERD, UI/UX, Keamanan, Testing |
| 8 | Mode gelap | Semua halaman benar di kedua tema | UI/UX, Testing |

## Kalimat pembuka sesi

Salin, lalu ganti angkanya:

```
Kerjakan sesi 1 di Rencana Sesi. Baca PROGRESS.md dulu, lalu dokumen di kolom Baca.
```

## Sesi berurutan

Pasangan yang cocok dikerjakan dalam satu percakapan: 2 dan 3, atau 6 sampai 8. Sesi 1 dan 4 dikerjakan sendiri-sendiri karena besar.

```
Kerjakan sesi 2 dan 3 berurutan di Rencana Sesi. Baca PROGRESS.md dulu, lalu dokumen di kolom Baca tiap sesi.
```
