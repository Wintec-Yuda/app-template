# DevOps

Database, API, dan web dijalankan dengan satu Docker Compose; mobile (Expo) jalan langsung di Mac.

## Service

| Service | Isi | Port | Di Docker |
| --- | --- | --- | --- |
| db | PostgreSQL 17, data di volume | 5432 | Ya |
| api | NestJS | 3000 | Ya |
| web | Next.js | 3001 | Ya |
| mobile | Expo | bawaan Expo | Tidak |
| redis | Antrean dan kode verifikasi | 6379 | Ya |
| worker | Pengirim email, image sama dengan api | tidak ada | Ya |
| mailpit | Kotak email tiruan, hanya untuk ngoding | 1025, 8025 | Ya |

## Cara menjalankan

| Mode | Perintah | Kapan |
| --- | --- | --- |
| Ngoding | `docker compose up -d db` redis mailpit, lalu `npm run start:dev` di api (worker: npm run start:worker) dan `npm run dev` di web | Sehari-hari |
| Semua | `docker compose up --build` | Demo dan cek sebelum rilis |

## Variabel .env

| Variabel | Isi |
| --- | --- |
| POSTGRES\_USER, POSTGRES\_PASSWORD, POSTGRES\_DB | Akun dan nama database |
| DATABASE\_URL | Host `localhost` saat ngoding, `db` di dalam Compose |
| JWT\_SECRET | Teks acak yang panjang |
| WEB\_ORIGIN | `http://localhost:3001` |
| NEXT\_PUBLIC\_API\_URL | `http://localhost:3000`; ditanam saat web di-build |
| EXPO\_PUBLIC\_API\_URL | `http://<IP Mac>:3000` agar bisa diakses dari HP |
| STORAGE\_DRIVER | local saat ngoding, r2 saat produksi |
| R2\_ACCOUNT\_ID, R2\_ACCESS\_KEY\_ID, R2\_SECRET\_ACCESS\_KEY, R2\_BUCKET | Akses penyimpanan R2 |
| CDN\_URL | Alamat dasar foto |
| R2\_BACKUP\_BUCKET | Bucket privat untuk backup database, terpisah dari bucket foto; dipakai sejak Rilis 1 |
| REDIS\_URL | Alamat Redis |
| SMTP\_HOST, SMTP\_PORT, SMTP\_USER, SMTP\_PASSWORD, MAIL\_FROM | Pengiriman email |
| GOOGLE\_CLIENT\_ID, NEXT\_PUBLIC\_GOOGLE\_CLIENT\_ID, EXPO\_PUBLIC\_GOOGLE\_CLIENT\_ID | Client ID web dari Google Cloud Console |

## Produksi

| Bagian | Aturan |
| --- | --- |
| Compose | File terpisah `docker-compose.prod.yml`, ditambah Caddy untuk HTTPS, tanpa Mailpit |
| Port | Hanya Caddy yang terbuka ke internet |
| Restart | Semua service menyala lagi otomatis (`restart: unless-stopped`) |
| Deploy | Otomatis (CD) untuk API dan web, dipasang di sesi 7. Push ke `main` dan test lulus, lalu GitHub Actions masuk ke VPS lewat SSH: cadangkan database, `git pull`, `docker compose -f docker-compose.prod.yml up -d --build`, cek `GET /health`. APK tetap dibuat manual. Kerja harian di branch lain, karena masuk ke `main` berarti naik ke produksi |
| Test otomatis | GitHub Actions menjalankan test saat pull request dan saat masuk ke `main`, bukan tiap push. Tiap bagian (api, web, mobile, shared) hanya dijalankan kalau foldernya berubah, dan cache `npm` dipakai |
| Backup | Database dicadangkan tiap hari ke bucket R2 terpisah yang privat (di luar server), sejak Rilis 1; cara memulihkan dicoba sekali |
| Cek kesehatan | API punya `GET /health` (tanpa `/v1`) |
| Log | Ukuran log Docker dibatasi supaya disk tidak penuh |

## Aturan

- File `.env` tidak di-commit; `.env.example` di-commit tanpa nilai rahasia.
- API di Compose menunggu db siap, lalu menjalankan `prisma migrate deploy`.
- Test memakai database terpisah, `{{SLUG}}_test`.
- `docker compose down -v` menghapus data database.
- Folder foto lokal disimpan di volume agar tidak hilang.
- Build Docker memakai folder utama sebagai context, supaya `packages/shared` ikut terbawa.
- Node memakai versi LTS yang sama di `.nvmrc`, Dockerfile, dan GitHub Actions.
