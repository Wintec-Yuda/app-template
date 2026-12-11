# ERD

[ISI: hubungan antar data, misalnya satu user punya banyak {{data}}]

```
users  1 ──── N  {{model}}
users  1 ──── N  refresh_tokens
```

## users

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | uuid | PK |
| `email` | varchar(254) | Unik; disimpan huruf kecil tanpa spasi di ujung |
| `password_hash` | text | Boleh kosong (akun Google) |
| `google_id` | text | Unik, boleh kosong; dipakai di Rilis 2 |
| `email_verified_at` | timestamptz | Boleh kosong |
| `created_at` | timestamptz |  |

## {{model}}

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | uuid | PK |
| `user_id` | uuid | FK ke `users.id` |
| [ISI] | | |
| `photo_key` | text | Boleh kosong; hanya kalau pakai foto (Rilis 2) |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

## refresh\_tokens

Satu user punya banyak refresh token, satu untuk tiap perangkat yang login.

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | uuid | PK |
| `user_id` | uuid | FK ke `users.id` |
| `token_hash` | text | Unik |
| `family_id` | uuid | Sama untuk semua token dari satu login |
| `expires_at` | timestamptz |  |
| `revoked_at` | timestamptz | Boleh kosong |
| `created_at` | timestamptz |  |

## Index

- `{{model}} (user_id, [ISI])`, sesuai urutan daftar.
- `refresh_tokens (user_id)` dan `refresh_tokens (family_id)`.

## Aturan

- ERD ini ditulis sebagai model di `apps/api/prisma/schema.prisma`.
- Semua kolom dibuat sejak Rilis 1, termasuk yang baru dipakai di Rilis 2.
- Menghapus user ikut menghapus {{data}} dan refresh token miliknya.
- Kode verifikasi dan reset disimpan di Redis, jadi tidak punya tabel.
