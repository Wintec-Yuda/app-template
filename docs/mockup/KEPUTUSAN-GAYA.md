# Keputusan gaya UI/UX

Dua arah dibuat dengan layar kunci yang sama (daftar data terisi, web 1280 px dan mobile 390 px, data contoh generik): `arah-a.png` dan `arah-b.png`. Yang terpilih: **Arah B**. Dinilai dengan design-critique dan pemeriksaan kontras; gaya terkunci ada di `docs/ui-ux.md`.

| | Arah A "Lembut" | Arah B "Datar" (terpilih) |
| --- | --- | --- |
| Palet | Indigo #4F46E5 di atas latar kebiruan | Teal #0F766E di atas netral abu-hangat |
| Font | Plus Jakarta Sans | Inter |
| Kartu | Satu kartu per item, sudut 20 px, bayangan lembut, jarak 12 px | Satu kartu per grup, baris dipisah garis 1 px, sudut 12 px, tanpa bayangan |
| Kepadatan | Longgar: 5 item terlihat di mobile dan web | Rapat: 7 item terlihat dengan lebar yang sama |
| Ikon | Lucide | Lucide |

## Kenapa B

1. **Hierarki lebih jelas.** Di A, kartu terpisah dengan bayangan membuat semua item sama kuat dan teks terpotong lebih cepat. Di B, judul, deskripsi, dan metadata terbaca sebagai satu baris yang bisa dipindai; yang terpilih ditandai `primarySoft`.
2. **Cocok untuk app apa saja.** Daftar yang dipisah garis berlaku untuk catatan, tugas, transaksi, kontak, dan data bertabel; kartu besar dengan bayangan hanya cocok untuk konten yang jarang dan visual.
3. **Web lebar tidak kosong.** Kepadatan B memuat sidebar, daftar, dan detail dua kolom tanpa ruang mati; A cenderung meminta kolom kosong.
4. **Kontras AA.** Semua pasangan token B diukur dan lulus (teks 17:1, teks abu 7:1, tombol 5,5:1, garis input 3,3:1). Indigo A juga lulus, tetapi aksen A di atas latar kebiruan memberi kontras teks abu lebih rendah.
5. **Lebih murah dan konsisten dibuat.** Datar tanpa bayangan dan gradasi berarti lebih sedikit gaya yang bisa melenceng di web (Tailwind) dan mobile (React Native), yang bayangannya berbeda.
6. **Inter** tersedia untuk web dan mobile dengan tampilan sama, tanpa jatuh ke font sistem.

Arah A disimpan hanya sebagai pembanding dan tidak boleh dipakai di app.
