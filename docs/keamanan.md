# Keamanan

Standar ini berlaku untuk semua endpoint, dan dipasang sejak sesi 1.

Semua aturan di PRD wajib dicek di BE, bukan hanya di web atau mobile.

| Risiko | Penanganan |
| --- | --- |
| Input sembarangan | DTO + `class-validator`; `ValidationPipe` dengan `whitelist` dan `forbidNonWhitelisted` |
| Coba password berkali-kali | `@nestjs/throttler`: login, register, lupa password, kirim ulang kode, dan verifikasi kode 5 kali per menit; lainnya 100 kali per menit |
| SQL injection | Query Prisma biasa; tidak memakai `$queryRawUnsafe` |
| Akses data orang lain | Setiap query {{data}} disaring dengan `userId` dari token |
| Password bocor | Hash bcrypt; tidak pernah dikirim di response atau ditulis di log |
| Token dicuri | Access token 15 menit; refresh token 7 hari, diganti setiap dipakai; web memakai cookie httpOnly, mobile memakai `expo-secure-store` |
| Request palsu dari situs lain | Cookie `SameSite=Lax`; CORS hanya untuk alamat web, dengan `credentials` |
| Header tidak aman | `helmet` |
| Secret bocor | Disimpan di `.env`, tidak di-commit; sediakan `.env.example` |
| Upload file berbahaya | Periksa isi file, bukan hanya ekstensi; maksimal 2 MB; nama file dibuat server |
| Foto dibuka orang lain | Nama file acak; URL hanya diberikan kepada pemilik {{data}} |
| Kode verifikasi ditebak | Maksimal 5 kali salah, berlaku 10 menit, disimpan sebagai hash |
| Token Google palsu | API memverifikasi tanda tangan, audience, dan masa berlaku dengan google-auth-library |
| Batas percobaan mengenai semua orang | Di belakang Caddy, aktifkan trust proxy hanya untuk Caddy, supaya API membaca IP asli user |
| Database dan Redis dibuka orang luar | Di produksi portnya tidak dibuka ke internet, Redis memakai password, dan Mailpit tidak dijalankan |
| Kode atau token tertinggal | Pekerjaan email yang selesai atau gagal total dihapus dari antrean; kode dan token tidak ditulis di log |
| Request terlalu besar | Body JSON maksimal 100 KB; upload foto maksimal 2 MB |
| Library bermasalah | Jalankan npm audit sebelum tiap rilis |
| Kunci deploy bocor | SSH key dan user server khusus deploy; kunci disimpan di GitHub Secrets; deploy hanya dari branch main |

Saat online, web dan API harus berada di domain induk yang sama (misalnya `app.{{DOMAIN}}` dan `api.{{DOMAIN}}`) agar cookie terkirim. Cookie juga diberi atribut Secure, sehingga hanya dikirim lewat HTTPS.
