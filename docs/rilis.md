# Rilis

Web dan API online dengan HTTPS, Android dibagikan sebagai APK lewat website, iOS ditampilkan lewat video.

## Tujuan rilis

| Bagian | Cara |
| --- | --- |
| API, web, database | Satu VPS dengan Docker Compose |
| HTTPS dan domain | Reverse proxy Caddy: `app.{{DOMAIN}}` ke web, `api.{{DOMAIN}}` ke API |
| Android | APK dari EAS Build, disimpan di GitHub Releases |
| Halaman download | `/download` di web: tombol unduh APK, nomor versi, cara pasang |
| iOS | Video dari simulator Xcode di halaman download |

## Sebelum rilis

### Rilis 1

- [ ] Semua test lulus.
- [ ] `.env` produksi memakai password dan `JWT_SECRET` baru.
- [ ] Database dan Redis tidak bisa diakses dari internet; Redis memakai password; Mailpit tidak dijalankan.
- [ ] `WEB_ORIGIN`, `NEXT_PUBLIC_API_URL`, dan `EXPO_PUBLIC_API_URL` memakai alamat HTTPS produksi.
- [ ] Database dicadangkan sebelum migrasi.
- [ ] Layanan SMTP aktif dan domain pengirim sudah diverifikasi.
- [ ] `npm audit` sudah dijalankan dan hasilnya ditangani.
- [ ] Backup harian aktif dan pemulihannya sudah dicoba.
- [ ] Bucket backup di R2 sudah dibuat, privat, dan terpisah dari bucket foto.
- [ ] Secrets GitHub untuk deploy sudah diisi, dan deploy otomatis sudah dicoba sekali.

### Rilis 2

- [ ] Semua yang di Rilis 1 dicek lagi.
- [ ] Domain web dan sidik jari SHA-1 kunci APK terdaftar di Google Cloud Console.
- [ ] STORAGE\_DRIVER=r2 dan CDN\_URL produksi sudah diisi; hanya bucket foto yang terhubung ke CDN.

## Setelah rilis

### Rilis 1

- [ ] Register, login, dan tambah {{data}} berhasil di web produksi.
- [ ] APK bisa diunduh, dipasang, dan sinkron dengan web.

### Rilis 2

- [ ] Login Google berhasil di web dan APK produksi.
- [ ] Foto tampil lewat CDN.
- [ ] `assetlinks.json` bisa diakses dan link {{data}} membuka aplikasi Android.

## Aturan

- Nomor versi dinaikkan setiap rilis.
- Kunci tanda tangan APK disimpan baik; tanpa kunci yang sama, aplikasi lama tidak bisa diperbarui.
- Nama paket Android `{{PAKET_ANDROID}}` dipakai sejak APK pertama dan tidak diganti.
