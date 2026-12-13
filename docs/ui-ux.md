# UI/UX

Tampilan modern dan minimalis, nyaman di layar lebar dan sempit: layar akun yang tetap, layar data sesuai app, satu warna aksen. Gayanya sudah dikunci (lihat "Gaya").

## Alur

```
Buka aplikasi
  |-- sesi masih ada --> Daftar {{data}}
  +-- tidak ada sesi --> Login

Login (email; Google kalau ada) --> Daftar {{data}}
Register --> Verifikasi kode --> Daftar {{data}}
Lupa password (email) --> Kode reset --> Password baru --> Login

Daftar {{data}} --> Detail / Tambah / Ubah
Daftar {{data}} --> Logout --> Login
```

Kalau login dengan akun yang belum diverifikasi, user diarahkan ke Verifikasi kode.

## Layar

| Layar | Isi |
| --- | --- |
| Register | Email, password (bisa ditampilkan), tombol Daftar, link ke Login; opsional: tombol Google |
| Login | Email, password (bisa ditampilkan), tombol Masuk, link Lupa password, link ke Register; opsional: tombol Google |
| Daftar {{data}} | [ISI: isi tiap item], tombol Tambah, menu Pengaturan |
| Tambah / Ubah | [ISI: input], tombol Simpan, tombol Batal; opsional: pilih atau hapus foto |
| Detail {{data}} | [ISI: yang ditampilkan], tombol Ubah dan Hapus; opsional: foto |
| Verifikasi kode | Input 6 angka, tombol Verifikasi, kirim ulang dengan hitung mundur 60 detik, link Ganti email (kembali ke Register) |
| Lupa password | Input email, tombol Kirim kode, link ke Login |
| Kode reset | Input 6 angka, tombol Verifikasi, kirim ulang dengan hitung mundur 60 detik |
| Password baru | Input password baru (bisa ditampilkan), tombol Simpan, lalu ke Login |

### Isi daftar {{data}}

- [ISI: urutan dan pengelompokan]
- Ketuk item untuk membuka detail.
- Menu Pengaturan berisi Logout; opsional: pilihan Tema.

## Kondisi

| Kondisi | Yang tampil |
| --- | --- |
| Loading | Indikator berputar; tombol dinonaktifkan saat mengirim |
| Kosong | "Belum ada {{data}}" dan tombol Tambah |
| Input salah | Pesan merah di bawah input |
| Gagal memuat | Pesan error dan tombol Coba lagi |
| Berhasil | Daftar langsung berubah |
| Sesi habis | Kembali ke Login |
| {{Data}} tidak ada atau sudah dihapus | "{{Data}} tidak ditemukan" dan link ke daftar |
| Aksi gagal (simpan, ubah, hapus) | Pesan singkat di bawah layar; data kembali seperti semula |

## Validasi form

Berlaku untuk semua form, dengan React Hook Form dan Zod (mode `onTouched`).

| Kapan | Yang terjadi |
| --- | --- |
| Mengetik pertama kali | Belum ada pesan error |
| Pindah dari input | Pesan error muncul kalau salah |
| Memperbaiki input | Pesan hilang begitu isinya benar |
| Form belum lengkap atau salah | Tombol nonaktif; dicek sambil mengetik |
| Sedang mengirim | Tombol nonaktif dengan loading |
| Ditolak server | Pesan di atas tombol |

- Syarat ditulis di bawah input sejak awal, misalnya "Minimal 8 karakter".
- Validasi di FE hanya untuk kenyamanan; server tetap memeriksa semuanya.

## Gaya

Gaya sudah **dikunci di template** dan dipakai semua app. Jangan mencari gaya baru per app: yang berbeda antar app hanya isi layar data, nama, dan logo. Ringkas: modern, datar, rapat tapi lega, satu warna aksen teal.

| Bagian | Keputusan |
| --- | --- |
| Kesan | Datar dan bersih: permukaan putih dengan garis tipis, tanpa bayangan di kartu, tanpa gradasi. Hierarki dibuat oleh ukuran dan berat huruf, bukan oleh warna |
| Font | **Inter** (variabel) lewat `next/font`. Jangan memakai font sistem |
| Ikon | **Lucide** (`lucide-react`). Dilarang membuat SVG sendiri. Ukuran 20 px (16 px di dalam chip atau tombol kecil, 24 px di header), tebal garis 1,75, warna mengikuti teks. Kecuali logo Google: pakai logo resminya |
| Kepadatan | Rapat tapi terbaca: baris daftar 64 px, tombol dan input 40 px (48 px di layar di bawah 768 px), target sentuh minimal 44 px |
| Jarak | Skala 4, 8, 12, 16, 24, 32, 48 px. Dalam kartu 12-16, antar bagian 24 |
| Sudut | Tombol dan input 8 px, chip kecil 6 px, kartu / dialog / laci 12 px, chip filter dan tombol melayang bulat penuh |
| Bayangan | Hanya untuk yang melayang di atas isi: dialog, laci, toast, tombol Tambah melayang (`0 8px 24px` hitam 14%; gelap 50%) |
| Garis | Kartu dan pemisah 1 px warna `border`; input 1 px warna `borderStrong` (kontras 3:1 untuk batas input) |

### Warna

Terang dipakai dulu; gelap opsional. Nama di kolom pertama adalah nama token di Tailwind / CSS variable. Komponen memakai nama, bukan kode warna.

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
| Display | 28 / 34 | 700 | Judul layar akun |
| Title | 20-22 / 28-30 | 600 | Judul halaman, judul detail |
| Heading | 17 / 24 | 600 | Judul dialog dan laci, keadaan kosong |
| Item | 15 / 22 | 600 | Judul item di daftar |
| Body | 14 / 20 | 400 | Isi, input, deskripsi |
| Label | 14 / 20 | 500 | Label input, menu |
| Caption | 12-13 / 16-18 | 400-500 | Chip, tanggal, hint; judul grup 12 px huruf kapital dengan jarak huruf 0,04 em |

Judul besar memakai jarak huruf -0,02 em. Teks input di layar di bawah 768 px minimal 16 px (supaya iOS tidak memperbesar halaman).

## Komponen

Semua komponen memakai token di atas. Tidak ada mockup: model dan skill Design merancang layarnya langsung dari aturan di bagian ini.

| Komponen | Aturan |
| --- | --- |
| Tombol utama | Latar `primary`, teks `onPrimary`, tebal 600, sudut 8 px. Satu tombol utama per layar atau dialog |
| Tombol sekunder | Latar `surface`, garis `borderStrong`, teks `text` |
| Tombol bahaya | Latar `danger`, hanya di dialog hapus; di halaman, Hapus berupa tombol sekunder dengan teks `danger` |
| Tombol nonaktif | Latar `disabled`, teks `disabledText`; dipakai saat form belum valid atau sedang mengirim |
| Tombol Tambah | Tombol utama di bilah atas; di bawah 768 px tombol melayang di kanan bawah dengan ikon dan teks "Tambah" |
| Input | Label di atas (tebal 500), kotak 1 px `borderStrong`, tinggi 40 / 48 px (lebar / sempit). Fokus: garis `primary` dan cincin `primarySoft`. Error: garis dan teks `danger` di bawah. Hint di bawah dalam `textMuted` |
| Input kode | Satu kotak, 24 px, tebal 600, jarak huruf lebar, rata tengah |
| Item daftar | Satu baris: kotak centang (kalau data bisa selesai), judul 15 px tebal, satu baris deskripsi `textMuted` yang dipotong "…", lalu chip dan tanggal. Dikelompokkan dalam satu kartu per grup (garis tipis antar baris), bukan kartu terpisah. Item terpilih: latar `primarySoft` |
| Judul grup | 12 px huruf kapital, `textMuted`, jarak atas 20 px |
| Chip | Tinggi 22 px, bulat penuh. Status aktif `primarySoft`/`primaryText`; lainnya `surfaceMuted`/`textMuted` |
| Chip filter (di bawah 768 px) | Tinggi 36 px, bulat penuh; terpilih: latar `text`, teks `bg` |
| Dialog | Lebar 400 px di tengah; di bawah 768 px menempel di bawah selebar layar, sudut 12 px, judul berupa pertanyaan, penjelasan akibat, tombol Batal (sekunder) lalu tombol aksi di kanan. Latar belakang digelapkan |
| Laci form | Tambah / Ubah muncul dari kanan, lebar 440 px (selebar layar di bawah 768 px); kepala berisi judul dan tombol tutup, kaki berisi Batal dan Simpan |
| Toast | Latar `text`, teks `bg`, ikon centang, di bawah tengah, hilang sendiri dalam 4 detik; kalau error: ikon dan pesan singkat |
| Keadaan kosong | Ikon di kotak `primarySoft` 56 px, judul "Belum ada {{data}}", satu kalimat, tombol Tambah |
| Loading | Lihat "Interaksi dan animasi" |
| Logo | Kotak 40 px bulat 12 px berwarna `primary` dengan ikon Lucide putih; ganti ikon dan nama sesuai app |

## Interaksi dan animasi

Berlaku untuk semua komponen. Tidak ada animasi dekoratif: gerakan hanya untuk memberi tahu apa yang berubah.

### Keadaan komponen

| Keadaan | Tampilan |
| --- | --- |
| Hover | Baris daftar, menu, dan tombol sekunder: latar `surfaceMuted`. Tombol utama: sedikit lebih gelap (terang) atau lebih terang (gelap), 8% |
| Pressed | Sama dengan hover, ditambah geser 1 px ke bawah pada tombol |
| Fokus keyboard | Cincin 2 px `primary` dengan jarak 2 px di semua elemen yang bisa difokus, tidak boleh dihapus (`:focus-visible`) |
| Terpilih | Latar `primarySoft` dengan teks tetap `text`; sidebar: teks `primaryText` |
| Nonaktif | Latar `disabled`, teks `disabledText`, kursor biasa, tanpa hover |
| Loading (tombol) | Teks diganti indikator 16 px; lebar tombol tetap supaya tidak melompat; tombol nonaktif |
| Loading (daftar) | 5 baris kerangka `surfaceMuted` berdenyut pelan (opasitas 1 ke 0,6, 1,2 detik) |

Target sentuh minimal 44 px; area klik boleh lebih besar dari tampilan visualnya.

### Animasi

| Yang bergerak | Gerakan | Durasi |
| --- | --- | --- |
| Hover, pressed, warna, fokus | Perubahan warna dan opasitas saja | 150 ms |
| Dialog | Latar menggelap (fade), kotak fade dan naik 8 px | 200 ms |
| Laci form | Masuk dari kanan | 250 ms |
| Toast | Naik 12 px dan fade dari bawah; keluar fade | 200 ms masuk, 150 ms keluar |
| Menu dan dropdown | Fade dan naik 4 px | 150 ms |
| Item ditambah atau dihapus | Tidak dianimasikan; daftar langsung berubah | 0 |

- Satu easing untuk semuanya: `ease-out` (`cubic-bezier(0.16, 1, 0.3, 1)`). Keluar lebih cepat daripada masuk.
- Hanya menganimasikan `opacity` dan `transform`; jangan menganimasikan lebar, tinggi, atau tata letak.
- Hormati `prefers-reduced-motion`: semua gerakan diganti fade 100 ms, tanpa geser.
- Tidak boleh: pantulan, goyangan, konfeti, animasi yang berulang terus (selain kerangka loading), atau animasi yang membuat user menunggu sebelum bisa bertindak.
- Pakai `transition` di CSS; tanpa library animasi tambahan.

## Tata letak

Layar data di web tidak boleh terlihat kosong:

- Sidebar tetap 240 px: logo dan nama, filter dengan jumlah, Pengaturan, lalu akun di bawah.
- Bilah atas 64 px: judul, pencarian 280 px, tombol Tambah.
- Konten **dua kolom** (daftar 460 px, detail mengisi sisanya); detail tidak membuka halaman baru. Isi kolom detail dibatasi 640 px dari kiri.
- Total lebar konten maksimal 1440 px dan diletakkan di tengah; di bawah 1024 px sidebar jadi ikon dan detail membuka layar sendiri; di bawah 768 px satu kolom: sidebar jadi menu, detail dan form memenuhi layar, tombol Tambah melayang.
- Layar akun: kartu 400 px di tengah di atas `bg`, logo di atasnya.

## Mode gelap (opsional)

Awalnya mengikuti pengaturan perangkat; user bisa memilih Terang, Gelap, atau Ikuti perangkat, dan pilihannya disimpan di browser.

- Warna dipakai lewat nama token (`bg`, `surface`, `text`, `primary`, `danger`, dst.), bukan kode warna langsung di komponen.
- Pakai `next-themes`.
- Di mode gelap, teks pada tombol utama memakai `onPrimary` (gelap, #04201D).

## Cara merancang layar

Tidak ada mockup gambar. Layar dirancang dan dibuat langsung oleh model dengan skill Design, hanya dari aturan di dokumen ini:

- Pakai token warna, Inter, ikon Lucide, skala tipografi, jarak, sudut, dan komponen di atas. Jangan menambah gaya baru.
- Layar akun: kartu 400 px di tengah, logo, judul Display, subjudul, form, tombol utama selebar form, tautan di bawah. Kode 6 angka memakai satu kotak "Input kode".
- Layar data: daftar berkelompok dengan baris 64 px, sidebar, daftar, dan detail dua kolom (lihat "Tata letak"). Hapus meminta konfirmasi lewat dialog, dan berhasil atau gagal diberi tahu lewat toast.
- Sebelum commit, jalankan design-critique dan accessibility-review pada screenshot (lebar 1280 dan 390 px), lalu perbaiki yang tidak sesuai aturan di dokumen ini.
