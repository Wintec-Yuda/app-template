# Keamanan

Standar ini berlaku untuk semua endpoint, dan dipasang sejak sesi 1.

Semua aturan di PRD wajib dicek di server, bukan hanya di form.

| Risiko | Penanganan |
| --- | --- |
| Input sembarangan | Skema Zod `strict` di setiap route handler (field tidak dikenal ditolak) |
| Coba password berkali-kali | Hitungan per IP di tabel `rate_limits` (memori tidak dipakai, karena di Vercel tidak bertahan): login, register, lupa password, kirim ulang kode, dan verifikasi kode 5 kali per menit; lainnya 100 kali per menit |
| SQL injection | Query Prisma biasa; tidak memakai `$queryRawUnsafe` |
| Akses data orang lain | Setiap query {{data}} disaring dengan `userId` dari token, di route handler |
| Halaman terlindungi | Redirect di proxy hanya untuk kenyamanan; API tetap memeriksa token |
| Password bocor | Hash bcrypt; tidak pernah dikirim di response atau ditulis di log |
| Token dicuri | Access token 15 menit; refresh token 7 hari, diganti setiap dipakai; cookie httpOnly, `Secure` di produksi |
| Request palsu dari situs lain | Cookie `SameSite=Lax`; request yang mengubah data ditolak kalau `Origin` bukan `APP_URL`; tanpa CORS |
| Header tidak aman | Header keamanan di `next.config` |
| Secret bocor | Disimpan di `.env` dan di Vercel, tidak di-commit; yang berawalan `NEXT_PUBLIC_` terlihat oleh siapa saja |
| Kode verifikasi ditebak | Maksimal 5 kali salah, berlaku 10 menit, disimpan sebagai hash |
| Kode tertulis di lokal | Folder `.mail/` hanya dipakai di luar produksi dan tidak di-commit |
| Request terlalu besar | Body JSON maksimal 100 KB |
| Token Google palsu (kalau ada) | Server memverifikasi tanda tangan, audience, dan masa berlaku dengan `google-auth-library` |
| Upload berbahaya (kalau ada foto) | Periksa isi file, bukan hanya ekstensi; maksimal 2 MB; nama file dibuat server |
| Library bermasalah | Jalankan `npm audit` sebelum rilis |
