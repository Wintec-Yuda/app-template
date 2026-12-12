# API

REST API yang dipakai web (Rilis 1) dan mobile (Rilis 2). Bagian yang menyebut mobile baru dipakai di sesi 7.

Semua endpoint REST diawali `/v1`, misalnya `/v1/auth/login`. Perubahan yang merusak aplikasi lama dibuat di `/v2`, karena aplikasi lama di HP bisa masih dipakai. Pengecualian: GET /health untuk cek kesehatan server, tanpa awalan.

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
| PUT | /{{model}}/:id/photo (Rilis 2) | photo (multipart) | Ya |
| DELETE | /{{model}}/:id/photo (Rilis 2) | tidak ada | Ya |
| POST | /auth/verify-email | email, code, password | Tidak |
| POST | /auth/resend-code | email | Tidak |
| POST | /auth/google (Rilis 2) | idToken | Tidak |
| POST | /auth/refresh | mobile: refreshToken | Refresh token |
| POST | /auth/forgot-password | email | Tidak |
| POST | /auth/verify-reset-code | email, code | Tidak |
| POST | /auth/reset-password | resetToken, newPassword | Tidak |

Login web menyimpan token di cookie httpOnly. Mobile mengirim header `X-Client: mobile` dan menerima kedua token di body. Logout mencabut refresh token (mobile mengirimnya di body) dan menghapus cookie web.

## Aturan input

- [ISI: aturan tiap field {{data}}]
- `email`: spasi di ujung dibuang dan dijadikan huruf kecil.
- `password`: 8 sampai 72 karakter (rinciannya di Auth).
- [ISI: pakai pagination atau tidak; wajib kalau datanya bisa banyak]

## Response sukses

| Endpoint | Status | Isi |
| --- | --- | --- |
| POST /auth/register | 201 | `{ id, email }` |
| POST /auth/login (web) | 200 | `{ user: { id, email } }` dan cookie |
| POST /auth/login (mobile) | 200 | `{ accessToken, refreshToken, user: { id, email } }` |
| POST /auth/logout | 204 | kosong |
| GET /{{model}} | 200 | daftar {{data}}: [ISI: urutan] |
| POST /{{model}} | 201 | satu {{data}} |
| PATCH /{{model}}/:id | 200 | satu {{data}} |
| DELETE /{{model}}/:id | 204 | kosong |
| GET /{{model}}/:id | 200 | satu {{data}} |
| PUT /{{model}}/:id/photo | 200 | satu {{data}} |
| DELETE /{{model}}/:id/photo | 200 | satu {{data}} |
| POST /auth/verify-email | 200 | sama seperti login, web atau mobile |
| POST /auth/resend-code | 204 | kosong, juga untuk email yang tidak terdaftar |
| POST /auth/google | 200 | sama seperti login, web atau mobile |
| POST /auth/refresh | 200 | mobile: { accessToken, refreshToken }; web: cookie baru |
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

Semua error memakai bentuk bawaan NestJS ditambah code, yang diterjemahkan oleh client. `message` berupa teks, atau daftar teks untuk error validasi.

```json
{ "statusCode": 409, "code": "EMAIL_TAKEN", "message": "Email already registered", "error": "Conflict" }
```

| Kode | Status | Dipakai saat |
| --- | --- | --- |
| `VALIDATION_ERROR` | 400 | Input tidak valid |
| `INVALID_CODE` | 400 | Kode atau `resetToken` salah atau kedaluwarsa |
| `INVALID_FILE` | 400 | File foto tidak diterima (Rilis 2) |
| `INVALID_CREDENTIALS` | 401 | Email atau password salah |
| `UNAUTHORIZED` | 401 | Token tidak ada atau habis |
| `EMAIL_NOT_VERIFIED` | 403 | Login dengan email yang belum diverifikasi |
| `{{MODEL}}_NOT_FOUND` | 404 | {{Data}} tidak ada atau milik user lain |
| `EMAIL_TAKEN` | 409 | Register dengan email yang sudah terverifikasi |
| `TOO_MANY_REQUESTS` | 429 | Melewati batas request |
| `INTERNAL_ERROR` | 500 | Error server; detail tidak dikirim ke client |
