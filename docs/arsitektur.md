# Arsitektur {{NAMA_APP}}

Satu API NestJS melayani web dan mobile: data lewat REST, kabar perubahan lewat Socket.IO.

```
Web (Next.js)  ──┐  REST + Socket.IO
                 ├───────────────────▶ API (NestJS) ──▶ PostgreSQL
Mobile (Expo)  ──┘                       │    │
                                         │    └──▶ Foto: Cloudflare R2 + CDN (Rilis 2)
                                         ▼
                                       Redis ──▶ Worker ──▶ Email (SMTP)

Login Google (Rilis 2): web/mobile ambil ID token dari Google, API memverifikasinya
```

Rincian ada di tab ERD, API, Auth, Realtime, CDN, Deeplink, dan DevOps. Urutan membuat ada di tab Rencana Sesi.

## Stack

| Bagian | Pilihan |
| --- | --- |
| BE | NestJS, TypeScript, Prisma |
| Database | PostgreSQL |
| Auth | JWT (web: cookie httpOnly; mobile: header Authorization), password di-hash dengan bcrypt |
| Realtime | Socket.IO |
| Web | Next.js, TypeScript |
| Mobile | React Native (Expo), TypeScript |
| File | Cloudflare R2 dengan CDN (Rilis 2) |
| Deeplink | Android App Links, Expo Router (Rilis 2) |
| Worker | BullMQ dan Redis, email lewat SMTP |
| Login sosial | Google (OpenID Connect) (Rilis 2) |
| Ambil data di web dan mobile | TanStack Query; event realtime memicu ambil ulang daftar |
| Styling | Web: Tailwind CSS; mobile: StyleSheet bawaan |
| Repo | Satu repo dengan npm workspaces |

## Struktur folder

```
{{SLUG}}/
  CLAUDE.md            aturan singkat untuk sesi coding
  PROGRESS.md          sudah sampai mana
  docs/                salinan dokumen ini
  package.json         daftar workspaces
  docker-compose.yml
  docker-compose.prod.yml
  .env.example
  .nvmrc               versi Node
  .github/             GitHub Actions
  apps/
    api/               NestJS (port 3000) dan worker, Dockerfile
    web/               Next.js (port 3001), Dockerfile
    mobile/            Expo
  packages/
    shared/            dipakai web dan mobile
```

## Isi tiap aplikasi

| Bagian | Dibagi menjadi |
| --- | --- |
| `apps/api` | Modul `auth`, `users`, `{{model}}`, `mail`, `realtime`, `storage` |
| `apps/web` | Folder per fitur: `auth`, `{{model}}`; hanya tampilan, routing, dan penyimpanan token (cookie httpOnly) |
| `apps/mobile` | Folder per fitur: `auth`, `{{model}}`; hanya tampilan, navigasi, dan penyimpanan token (`expo-secure-store`) |
| `packages/shared` | Skema validasi Zod, tipe data, teks `id.json` dan `en.json`, warna, klien API (penyimpanan token disuntikkan oleh web atau mobile), hook TanStack Query per fitur, hook realtime, dan logika form |

- Yang dipakai web dan mobile ditaruh di `packages/shared`, jangan disalin. Logika (ambil data, refresh token, realtime, validasi form) ditulis sekali di `packages/shared` saat mengerjakan web; sesi mobile hanya membuat tampilan dan memakai ulang hook yang sudah ada.
- `packages/shared` tidak boleh mengimpor `next`, `react-native`, atau `expo`. Hal yang beda antar platform (penyimpanan token, alamat socket) diberikan dari luar.
- BE tetap memvalidasi sendiri lewat DTO.
- `npm install` dijalankan sekali di folder utama.
