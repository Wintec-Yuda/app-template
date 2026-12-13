# {{SLUG}}

[ISI: satu kalimat tentang app]. Dibuat dengan Next.js, Prisma, dan PostgreSQL (Neon), di-deploy ke Vercel.

## Alat yang dibutuhkan

| Alat | Cara pasang |
| --- | --- |
| Git | Homebrew atau bawaan Xcode Command Line Tools |
| Node (versi di `.nvmrc`) | nvm atau Homebrew |
| Akun Neon | neon.com, buat project dengan branch `dev` dan `test` |

## Cara menjalankan

Perintah ini baru berlaku setelah sesi 1, dan dicoba serta dibetulkan di sesi itu. Dengan Claude Code, cukup buka folder ini dan bilang **"jalankan app"**.

Pertama kali:

```
cp .env.example .env      # lalu isi nilainya
npm install
npx prisma migrate dev
```

Sehari-hari:

```
npm run dev
```

| Bagian | Alamat |
| --- | --- |
| App | http://localhost:3000 |
| Cek API | http://localhost:3000/api/health |

Kalau SMTP kosong, email (termasuk kode verifikasi) ada di folder `.mail/`.

## Dokumen

- Dokumen: folder `docs/` (mulai dari `docs/prd.md`)
- Urutan mengerjakan: `docs/rencana-sesi.md`
- Sudah sampai mana: `PROGRESS.md`
