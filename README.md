# Bank Soal UAS UT · Basis Data (MSIM4206)

Aplikasi latihan soal satu file (`index.html`), jalan di PC dan HP, tanpa instalasi.

- 2 mata kuliah (Basis Data 18 set, Struktur Data 27 set), 448 soal, teks disalin persis dari sumber. Soal yang sama tidak dimasukkan dua kali.
- Diagram dan simbol soal digambar ulang sebagai grafik vektor di dalam aplikasi (bukan screenshot).
- Setiap pilihan punya pembahasan. Struktur Data Set A-I memakai kunci buku (Tes Formatif 1-3, tiga foto kunci); set lain masih analisis, isi kunci buku di tab "Kunci & hasil".
- Jawaban dan kunci tersimpan di browser masing-masing (localStorage), tidak tersinkron antar perangkat.

## Pasang di GitHub Pages
1. Upload `index.html` ke repo.
2. Settings → Pages → Branch `main`, folder `/ (root)` → Save.
3. Buka `https://<username>.github.io/<nama-repo>/`
- Suara: "ting" saat jawaban benar, "toot" saat salah. Bisa dimatikan lewat tombol Suara di bagian atas.

## Berkas yang harus ikut di-upload
`index.html`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.png`, `sw.js` (agar bisa dibuka tanpa internet).
Ikon aplikasi (ikon di layar utama HP) diambil dari berkas-berkas ini. Setelah upload, hapus pintasan lama di HP lalu tambahkan lagi dari Chrome: menu titik tiga, "Tambahkan ke layar utama" / "Instal aplikasi".

- Tab **Acak** di tiap mata kuliah: sesi 10 atau 20 soal acak dari semua set mata kuliah itu, dengan pembahasan dan nilai akhir sesi.
