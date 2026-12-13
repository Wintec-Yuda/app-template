# Arsitektur {{NAMA_APP}}

Satu app Next.js berisi tampilan dan API sekaligus, di-deploy ke Vercel.

```
Browser ──▶ Next.js (halaman + route handler /api) ──▶ PostgreSQL (Neon)
                          │
                          └──▶ SMTP ──▶ Email
```

Rincian ada di tab ERD, API, Auth, dan Keamanan. Urutan membuat ada di tab Rencana Sesi.

## Stack

| Bagian | Pilihan |
| --- | --- |
| App | Next.js (App Router), TypeScript |
| Database | PostgreSQL di Neon, Prisma |
| Auth | JWT dengan `jose` di cookie httpOnly, password di-hash dengan bcrypt |
| Email | Nodemailer lewat SMTP, dikirim langsung dengan `after()` tanpa antrean |
| Validasi | Zod, skema yang sama dipakai form dan API |
| Ambil data | TanStack Query |
| Form | React Hook Form |
| Styling | Tailwind CSS |
| Hosting | Vercel |

Tidak ada Docker, Redis, atau worker. Jangan menambahnya.

## Struktur folder

```
{{SLUG}}/
  CLAUDE.md            aturan singkat untuk sesi coding
  PROGRESS.md          sudah sampai mana
  docs/                salinan dokumen ini
  prisma/              schema.prisma dan migrasi
  src/app/             halaman dan src/app/api/ (route handler)
  src/features/        satu folder per fitur: auth, {{model}}
  src/server/          hanya jalan di server: database, auth, email, rate limit
  src/lib/             dipakai server dan browser: skema Zod, tipe
  .env.example
  .nvmrc               versi Node
  .github/             GitHub Actions
```

- Route handler tetap tipis: validasi, cek user, lalu panggil fungsi di `src/server/`.
- Data diambil dan diubah lewat `/api` dengan TanStack Query, bukan Server Actions.
- Browser tidak pernah mengimpor `src/server/` (dijaga dengan `server-only`).

## Lingkungan

| Lingkungan | App | Database | Email |
| --- | --- | --- | --- |
| Lokal | `npm run dev`, http://localhost:3000 | Branch `dev` di Neon | Ditulis ke folder `.mail/` kalau SMTP kosong |
| Test | Vitest dan Playwright | Branch `test` di Neon; di GitHub Actions pakai service Postgres | Sama seperti lokal |
| Produksi | Vercel, `*.vercel.app` | Branch `main` di Neon | SMTP (misalnya Gmail dengan app password) |

## Variabel .env

| Variabel | Isi |
| --- | --- |
| DATABASE_URL | Koneksi Neon yang pooled, dipakai app |
| DIRECT_URL | Koneksi Neon langsung, dipakai migrasi |
| JWT_SECRET | Teks acak yang panjang; beda antara lokal dan produksi |
| APP_URL | Alamat app, dipakai untuk cek Origin |
| SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASSWORD, MAIL_FROM | Boleh kosong di lokal |
| NEXT_PUBLIC_GOOGLE_CLIENT_ID | Hanya kalau sesi Login Google dikerjakan |
| BLOB_READ_WRITE_TOKEN | Hanya kalau sesi Foto dikerjakan |

## Deploy

- Repo GitHub disambungkan ke Vercel; push ke `main` langsung naik ke produksi.
- Perintah build di Vercel: `prisma migrate deploy && next build`.
- Variabel `.env` diisi di Vercel. Lingkungan Preview memakai branch `dev`, supaya tidak menyentuh data produksi.
- Membuat akun Neon, Vercel, dan app password dikerjakan user.
- Paket gratis Vercel hanya untuk pemakaian non-komersial.

## Cek otomatis

- GitHub Actions menjalankan lint, cek tipe, dan test saat pull request dan saat masuk ke `main`.
- `GET /api/health` menjawab kalau app dan database hidup.
- Node memakai versi LTS yang sama di `.nvmrc`, Vercel, dan GitHub Actions.
