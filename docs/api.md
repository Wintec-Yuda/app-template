# API

Route handler Next.js, dipakai oleh halaman di app yang sama. Semua endpoint diawali `/api`, misalnya `/api/auth/login`.

## Endpoint

| Method | Endpoint | Body | Perlu token |
| --- | --- | --- | --- |
| POST | /auth/register | email, password | Tidak |
| POST | /auth/login | email, password | Tidak |
| POST | /auth/logout | tidak ada | Tidak |
| GET | /{{model}} | tidak ada | Ya |
| POST | /{{model}} | [ISI] | Ya |
| PATCH | /{{model}}/:id | [ISI] | Ya |
| DELETE | /{{model}}/:id | tidak ada | Ya |
| GET | /{{model}}/:id | tidak ada | Ya |
| PUT | /{{model}}/:id/photo (kalau ada foto) | photo (multipart) | Ya |
| DELETE | /{{model}}/:id/photo (kalau ada foto) | tidak ada | Ya |
| POST | /auth/verify-email | email, code, password | Tidak |
| POST | /auth/resend-code | email | Tidak |
| POST | /auth/google (kalau ada) | idToken | Tidak |
| POST | /auth/refresh | tidak ada | Refresh token |
| POST | /auth/forgot-password | email | Tidak |
| POST | /auth/verify-reset-code | email, code | Tidak |
| POST | /auth/reset-password | resetToken, newPassword | Tidak |
| GET | /health | tidak ada | Tidak |

Login menyimpan access token dan refresh token di cookie httpOnly. Logout mencabut refresh token dan menghapus cookie.

## Aturan input

- [ISI: aturan tiap field {{data}}]
- `email`: spasi di ujung dibuang dan dijadikan huruf kecil.
- `password`: 8 sampai 72 karakter (rinciannya di Auth).
- [ISI: pakai pagination atau tidak; wajib kalau datanya bisa banyak]

## Response sukses

| Endpoint | Status | Isi |
| --- | --- | --- |
| POST /auth/register | 201 | `{ id, email }` |
| POST /auth/login | 200 | `{ user: { id, email } }` dan cookie |
| POST /auth/logout | 204 | kosong |
| GET /{{model}} | 200 | daftar {{data}}: [ISI: urutan] |
| POST /{{model}} | 201 | satu {{data}} |
| PATCH /{{model}}/:id | 200 | satu {{data}} |
| DELETE /{{model}}/:id | 204 | kosong |
| GET /{{model}}/:id | 200 | satu {{data}} |
| PUT /{{model}}/:id/photo | 200 | satu {{data}} |
| DELETE /{{model}}/:id/photo | 200 | satu {{data}} |
| POST /auth/verify-email | 200 | sama seperti login |
| POST /auth/resend-code | 204 | kosong, juga untuk email yang tidak terdaftar |
| POST /auth/google | 200 | sama seperti login |
| POST /auth/refresh | 200 | cookie baru |
| POST /auth/forgot-password | 204 | kosong |
| POST /auth/verify-reset-code | 200 | { resetToken } |
| POST /auth/reset-password | 204 | kosong |

Bentuk satu {{data}} (tanggal dalam format ISO 8601):

```json
{
  "id": "uuid",
  "[ISI]": "",
  "createdAt": "2026-01-01T00:00:00.000Z",
  "updatedAt": "2026-01-01T00:00:00.000Z"
}
```

## Format error

Semua error memakai bentuk yang sama. `message` berupa teks, atau daftar teks untuk error validasi.

```json
{ "statusCode": 409, "code": "EMAIL_TAKEN", "message": "Email already registered", "error": "Conflict" }
```

| Kode | Status | Dipakai saat |
| --- | --- | --- |
| `VALIDATION_ERROR` | 400 | Input tidak valid |
| `INVALID_CODE` | 400 | Kode atau `resetToken` salah atau kedaluwarsa |
| `INVALID_FILE` | 400 | File foto tidak diterima |
| `INVALID_CREDENTIALS` | 401 | Email atau password salah |
| `UNAUTHORIZED` | 401 | Token tidak ada atau habis |
| `EMAIL_NOT_VERIFIED` | 403 | Login dengan email yang belum diverifikasi |
| `{{MODEL}}_NOT_FOUND` | 404 | {{Data}} tidak ada atau milik user lain |
| `EMAIL_TAKEN` | 409 | Register dengan email yang sudah terverifikasi |
| `TOO_MANY_REQUESTS` | 429 | Melewati batas request |
| `INTERNAL_ERROR` | 500 | Error server; detail tidak dikirim ke client |
