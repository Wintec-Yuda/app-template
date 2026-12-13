# ERD

[ISI: hubungan antar data, misalnya satu user punya banyak {{data}}]

```
users  1 ──── N  {{model}}
users  1 ──── N  refresh_tokens
users  1 ──── N  email_codes
```

## users

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | uuid | PK |
| `email` | varchar(254) | Unik; disimpan huruf kecil tanpa spasi di ujung |
| `password_hash` | text | Boleh kosong (akun Google) |
| `google_id` | text | Unik, boleh kosong; dipakai kalau ada Login Google |
| `email_verified_at` | timestamptz | Boleh kosong |
| `created_at` | timestamptz |  |

## {{model}}

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `id` | uuid | PK |
| `user_id` | uuid | FK ke `users.id` |
| [ISI] | | |
| `photo_url` | text | Boleh kosong; hanya kalau pakai foto |
| `created_at` | timestamptz |  |
| `updated_at` | timestamptz |  |

## refresh_tokens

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

## email_codes

Kode verifikasi, kode reset, dan `resetToken`. Satu baris per user per jenis.

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `user_id` | uuid | FK ke `users.id` |
| `purpose` | enum | `verify`, `reset`, atau `reset_token` |
| `code_hash` | text |  |
| `attempts` | int | Jumlah salah |
| `expires_at` | timestamptz |  |
| `sent_at` | timestamptz | Untuk jeda kirim ulang |

## rate_limits

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| `key` | text | PK; gabungan IP dan jenis aksi |
| `count` | int |  |
| `reset_at` | timestamptz |  |

## Index

- `{{model}} (user_id, [ISI])`, sesuai urutan daftar.
- `refresh_tokens (user_id)` dan `refresh_tokens (family_id)`.
- `email_codes (user_id, purpose)` unik.

## Aturan

- ERD ini ditulis sebagai model di `prisma/schema.prisma`.
- Menghapus user ikut menghapus {{data}}, refresh token, dan kode miliknya.
