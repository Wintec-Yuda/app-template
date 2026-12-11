# UI/UX

Tampilan modern dan minimalis, seragam di web dan mobile: layar akun yang tetap, layar data sesuai app, satu warna aksen. Gayanya sudah dikunci (lihat "Gaya").

## Alur

```
Buka aplikasi
  |-- sesi masih ada --> Daftar {{data}}
  +-- tidak ada sesi --> Login

Login (email; Google di R2) --> Daftar {{data}}
Register --> Verifikasi kode --> Daftar {{data}}
Lupa password (email) --> Kode reset --> Password baru --> Login

Daftar {{data}} --> Detail / Tambah / Ubah
Daftar {{data}} --> Logout --> Login
```

Kalau login dengan akun yang belum diverifikasi, user diarahkan ke Verifikasi kode.

## Layar

Tanda **R2** berarti baru dibuat di Rilis 2; selebihnya Rilis 1.

| Layar | Isi |
| --- | --- |
| Register | Email, password (bisa ditampilkan), tombol Daftar, link ke Login; R2: tombol Google |
| Login | Email, password (bisa ditampilkan), tombol Masuk, link Lupa password, link ke Register; R2: tombol Google |
| Daftar {{data}} | [ISI: isi tiap item], tombol Tambah, menu Pengaturan |
| Tambah / Ubah | [ISI: input], tombol Simpan, tombol Batal; R2 (opsional): pilih atau hapus foto |
| Detail {{data}} | [ISI: yang ditampilkan], tombol Ubah dan Hapus; R2 (opsional): foto, tombol Salin link |
| Verifikasi kode | Input 6 angka, tombol Verifikasi, kirim ulang dengan hitung mundur 60 detik, link Ganti email (kembali ke Register) |
| Lupa password | Input email, tombol Kirim kode, link ke Login |
| Kode reset | Input 6 angka, tombol Verifikasi, kirim ulang dengan hitung mundur 60 detik |
| Password baru | Input password baru (bisa ditampilkan), tombol Simpan, lalu ke Login |

### Isi daftar {{data}}

- [ISI: urutan dan pengelompokan]
- Ketuk item untuk membuka detail.
- Menu Pengaturan berisi Logout; R2 menambah pilihan Tema dan Bahasa.

## Kondisi

| Kondisi | Yang tampil |
| --- | --- |
| Loading | Indikator berputar; tombol dinonaktifkan saat mengirim |
| Kosong | "Belum ada {{data}}" dan tombol Tambah |
| Input salah | Pesan merah di bawah input |
| Gagal memuat | Pesan error dan tombol Coba lagi |
| Berhasil | Daftar langsung berubah |
| Sesi habis | Kembali ke Login |
| Koneksi putus | Tulisan kecil "Menyambung lagi…"; setelah tersambung, daftar dimuat ulang |
| {{Data}} yang dibuka dihapus di perangkat lain | Pesan "{{Data}} sudah dihapus", lalu kembali ke daftar |
| Aksi gagal (simpan, ubah, hapus) | Pesan singkat di bawah layar; data kembali seperti semula |

## Validasi form

Berlaku untuk semua form di web dan mobile, dengan React Hook Form dan Zod (mode `onTouched`).

| Kapan | Yang terjadi |
| --- | --- |
| Mengetik pertama kali | Belum ada pesan error |
| Pindah dari input | Pesan error muncul kalau salah |
| Memperbaiki input | Pesan hilang begitu isinya benar |
| Form belum lengkap atau salah | Tombol nonaktif; dicek sambil mengetik |
| Sedang mengirim | Tombol nonaktif dengan loading |
| Ditolak server | Pesan di atas tombol |

- Syarat ditulis di bawah input sejak awal, misalnya "Minimal 8 karakter".
- Validasi di FE hanya untuk kenyamanan; BE tetap memeriksa semuanya.

## Gaya

Gaya sudah **dikunci di template** dan dipakai semua app. Jangan mencari gaya baru per app: yang berbeda antar app hanya isi layar data, nama, dan logo. Ringkas: modern, datar, rapat tapi lega, satu warna aksen teal.

| Bagian | Keputusan |
| --- | --- |
| Kesan | Datar dan bersih: permukaan putih dengan garis tipis, tanpa bayangan di kartu, tanpa gradasi. Hierarki dibuat oleh ukuran dan berat huruf, bukan oleh warna |
| Font | **Inter** (variabel) di web dan mobile. Web: `next/font`; mobile: `@expo-google-fonts/inter`. Jangan memakai font sistem |
| Ikon | **Lucide** (`lucide-react` di web, `lucide-react-native` di mobile). Dilarang membuat SVG sendiri. Ukuran 20 px (16 px di dalam chip atau tombol kecil, 24 px di header), tebal garis 1,75, warna mengikuti teks. Kecuali logo Google (R2): pakai logo resminya |
| Kepadatan | Rapat tapi terbaca: baris daftar 64 px, tombol dan input 40 px di web dan 48 px di mobile, target sentuh minimal 44 px |
| Jarak | Skala 4, 8, 12, 16, 24, 32, 48 px. Dalam kartu 12-16, antar bagian 24 |
| Sudut | Tombol dan input 8 px, chip kecil 6 px, kartu / dialog / laci 12 px, chip filter dan tombol melayang bulat penuh |
| Bayangan | Hanya untuk yang melayang di atas isi: dialog, laci, toast, tombol Tambah melayang (`0 8px 24px` hitam 14%; gelap 50%) |
| Garis | Kartu dan pemisah 1 px warna `border`; input 1 px warna `borderStrong` (kontras 3:1 untuk batas input) |

### Warna

Terang dipakai sejak Rilis 1; gelap menyusul di R2. Nama di kolom pertama adalah nama token yang sama di `colors.ts` (mobile), Tailwind / CSS variable (web), dan mockup. Komponen memakai nama, bukan kode warna.

| Token | Terang | Gelap | Dipakai untuk |
| --- | --- | --- | --- |
| `bg` | #FAFAFA | #09090B | Latar halaman |
| `surface` | #FFFFFF | #131316 | Kartu, input, sidebar, dialog |
| `surfaceMuted` | #F4F4F5 | #1C1C20 | Chip netral, hover |
| `text` | #18181B | #F4F4F5 | Teks utama |
| `textMuted` | #52525B | #A1A1AA | Teks pendukung, label kecil |
| `primary` | #0F766E | #2DD4BF | Tombol utama, centang |
| `onPrimary` | #FFFFFF | #04201D | Teks di atas `primary` |
| `primarySoft` | #E6F4F1 | #0E2A27 | Item terpilih, chip aktif, menu aktif |
| `primaryText` | #0F766E | #5EEAD4 | Link dan teks beraksen |
| `danger` | #B91C1C | #F87171 | Error, tombol Hapus |
| `dangerSoft` | #FDECEC | #2D1515 | Latar pesan error besar |
| `border` | #E4E4E7 | #27272A | Garis kartu dan pemisah |
| `borderStrong` | #8A8A94 | #6B6B75 | Garis input dan kotak centang |
| `disabled` | #EFEFF1 | #1F1F23 | Latar tombol nonaktif |
| `disabledText` | #71717A | #71717A | Teks tombol nonaktif |
| `success` | #15803D | #4ADE80 | Ikon berhasil |

Kontras (diukur): teks 17:1, `textMuted` 7:1, `onPrimary` di `primary` 5,5:1 (terang) dan 9,2:1 (gelap), `primaryText` di `primarySoft` 4,8:1, `danger` 6:1, `borderStrong` 3,3:1 atau lebih. Semua lulus WCAG AA. Warna tidak boleh jadi satu-satunya pembeda: status selalu ada teksnya ("Aktif", "Selesai").

### Tipografi

| Gaya | Ukuran / tinggi baris | Berat | Dipakai untuk |
| --- | --- | --- | --- |
| Display | 28 / 34 | 700 | Judul layar akun dan judul layar mobile |
| Title | 20-22 / 28-30 | 600 | Judul halaman web, judul detail |
| Heading | 17 / 24 | 600 | Judul dialog dan laci, keadaan kosong |
| Item | 15 / 22 | 600 | Judul item di daftar |
| Body | 14 / 20 web, 16 / 24 mobile | 400 | Isi, input, deskripsi |
| Label | 14 / 20 | 500 | Label input, menu |
| Caption | 12-13 / 16-18 | 400-500 | Chip, tanggal, hint; judul grup 12 px huruf kapital dengan jarak huruf 0,04 em |

Judul besar memakai jarak huruf -0,02 em. Teks input di mobile minimal 16 px.

## Komponen

Semua komponen memakai token di atas. Contoh gambarnya ada di `mockup/data-web.png`, `mockup/data-mobile.png`, dan `mockup/akun-*.png`; kode HTML-nya di `mockup/sumber/style.css`.

| Komponen | Aturan |
| --- | --- |
| Tombol utama | Latar `primary`, teks `onPrimary`, tebal 600, sudut 8 px. Satu tombol utama per layar atau dialog |
| Tombol sekunder | Latar `surface`, garis `borderStrong`, teks `text` |
| Tombol bahaya | Latar `danger`, hanya di dialog hapus; di halaman, Hapus berupa tombol sekunder dengan teks `danger` |
| Tombol nonaktif | Latar `disabled`, teks `disabledText`; dipakai saat form belum valid atau sedang mengirim |
| Tombol Tambah | Web: tombol utama di bilah atas. Mobile: tombol melayang di kanan bawah dengan ikon dan teks "Tambah" |
| Input | Label di atas (tebal 500), kotak 1 px `borderStrong`, tinggi 40 / 48 px. Fokus: garis `primary` dan cincin `primarySoft`. Error: garis dan teks `danger` di bawah. Hint di bawah dalam `textMuted` |
| Input kode | Satu kotak, 24 px, tebal 600, jarak huruf lebar, rata tengah |
| Item daftar | Satu baris: kotak centang (kalau data bisa selesai), judul 15 px tebal, satu baris deskripsi `textMuted` yang dipotong "…", lalu chip dan tanggal. Dikelompokkan dalam satu kartu per grup (garis tipis antar baris), bukan kartu terpisah. Item terpilih (web): latar `primarySoft` |
| Judul grup | 12 px huruf kapital, `textMuted`, jarak atas 20 px |
| Chip | Tinggi 22 px, bulat penuh. Status aktif `primarySoft`/`primaryText`; lainnya `surfaceMuted`/`textMuted` |
| Chip filter (mobile) | Tinggi 36 px, bulat penuh; terpilih: latar `text`, teks `bg` |
| Dialog | Lebar 400 px (web, di tengah) atau 326 px (mobile, di bawah), sudut 12 px, judul berupa pertanyaan, penjelasan akibat, tombol Batal (sekunder) lalu tombol aksi di kanan. Latar belakang digelapkan |
| Laci form (web) | Tambah / Ubah muncul dari kanan, lebar 440 px; kepala berisi judul dan tombol tutup, kaki berisi Batal dan Simpan |
| Toast | Latar `text`, teks `bg`, ikon centang, di bawah tengah, hilang sendiri dalam 4 detik; kalau error: ikon dan pesan singkat |
| Keadaan kosong | Ikon di kotak `primarySoft` 56 px, judul "Belum ada {{data}}", satu kalimat, tombol Tambah |
| Loading | Daftar: 5 baris kerangka (abu `surfaceMuted`); tombol: indikator kecil menggantikan teks |
| Logo | Kotak 40 px bulat 12 px berwarna `primary` dengan ikon Lucide putih; ganti ikon dan nama sesuai app |

## Layar web yang lebar

Layar data di web tidak boleh terlihat kosong:

- Sidebar tetap 240 px: logo dan nama, filter dengan jumlah, Pengaturan, lalu akun di bawah.
- Bilah atas 64 px: judul, pencarian 280 px, tombol Tambah.
- Konten **dua kolom** (daftar 460 px, detail mengisi sisanya); detail tidak membuka halaman baru. Isi kolom detail dibatasi 640 px dari kiri.
- Total lebar konten maksimal 1440 px dan diletakkan di tengah; di bawah 1024 px sidebar jadi ikon dan detail membuka layar sendiri; di bawah 768 px tampilan sama dengan mobile.
- Layar akun: kartu 400 px di tengah di atas `bg`, logo di atasnya.

## Mode gelap (R2)

Awalnya mengikuti pengaturan perangkat; user bisa memilih Terang, Gelap, atau Ikuti perangkat, dan pilihannya disimpan di perangkat itu.

- Warna dipakai lewat nama token (`bg`, `surface`, `text`, `primary`, `danger`, dst.), bukan kode warna langsung di komponen.
- Web memakai `next-themes`; mobile memakai `useColorScheme` dan `AsyncStorage`.
- Di mode gelap, teks pada tombol utama memakai `onPrimary` (gelap, #04201D).

## Bahasa (R2)

Bahasa Indonesia dan Inggris; awalnya mengikuti bahasa perangkat (selain keduanya memakai Inggris), bisa diganti manual dan disimpan di perangkat.

- Pilihan bahasa ada di Login, Register, dan menu Pengaturan.
- Semua teks diambil dari file `id.json` dan `en.json`, termasuk pesan validasi dan error.
- Web memakai `next-intl` tanpa awalan bahasa di URL, supaya link {{data}} tidak berubah.
- Mobile memakai `i18next`, `react-i18next`, dan `expo-localization`.
- Isi yang ditulis user tidak diterjemahkan.

## Beda platform

- Web: daftar dan detail berdampingan; Tambah / Ubah berupa laci dari kanan di halaman daftar (lihat "Layar web yang lebar").
- Mobile: detail dan Tambah / Ubah berupa layar sendiri dengan bilah atas 56 px; tombol minimal setinggi 44 px; aksi Simpan di bawah layar.
- Keduanya: hapus {{data}} meminta konfirmasi lewat dialog, dan berhasil atau gagal diberi tahu lewat toast.
- Layar akun memakai isi yang sama di web dan mobile.

## Gambar layar

Gambar ini adalah **acuan wajib**: sesi 4 dan 6 membandingkan hasilnya dengan gambar. Kalau gambar berbeda dengan teks, ikuti gambar untuk tampilan dan teks untuk perilaku. Layar akun dan contoh layar data generik sudah ada di template; app baru hanya membuat gambar layar datanya sendiri (lihat `PANDUAN.md`).

| Gambar | Isi |
| --- | --- |
| `mockup/akun-mobile.png` | Login, Register (input salah), Verifikasi, Lupa password, Kode reset, Password baru |
| `mockup/akun-web.png` | Enam layar akun yang sama di web |
| `mockup/data-web.png` | Contoh generik: daftar + detail, Tambah, Ubah, dialog hapus, kosong, toast |
| `mockup/data-mobile.png` | Contoh generik: daftar, detail, Tambah, Ubah, kosong, dialog hapus |
| `mockup/data-web-gelap.png`, `mockup/akun-gelap.png` | Tema gelap (R2) |
| `mockup/arah-a.png`, `mockup/arah-b.png` | Dua arah yang dibandingkan; lihat `mockup/KEPUTUSAN-GAYA.md` |

Sumber HTML-nya ada di `mockup/sumber/`: salin satu file `data-*.html`, ganti isinya dengan data app, buka di browser (Chrome atau Edge), lalu simpan gambar layar sebagai `docs/mockup/<nama>.png`. `style.css` memuat semua token di atas; app tidak boleh menambah gaya baru di sana.

![Mobile: layar akun](mockup/akun-mobile.png)
![Web: layar akun](mockup/akun-web.png)
![Web: contoh layar data](mockup/data-web.png)
![Mobile: contoh layar data](mockup/data-mobile.png)
