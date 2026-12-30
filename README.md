# Portofolio Anggit Muhammad Ikzan S

Situs statis: HTML, CSS, dan JavaScript tanpa proses build. Buka `index.html` di browser untuk mencobanya.

## Isi folder

- `index.html`: teks halaman (pembuka, tentang, keahlian, pengalaman, kontak)
- `assets/js/proyek.js`: daftar proyek
- `assets/js/pratinjau.js`: pratinjau interaktif dengan data fiktif
- `assets/js/scene.js`: benda 3D di pembuka (Three.js r159, disertakan sebagai `three.min.js`)
- `assets/js/kotak.js`: kotak keahlian yang bisa dilempar (Matter.js, disertakan sebagai `matter.min.js`)
- `assets/css/style.css`: warna, huruf, dan tata letak
- `assets/img/`: foto dan gambar proyek
- `proyek/`: tempat aplikasi demo, satu folder per aplikasi

## Menambah proyek

1. Taruh aplikasi demo di `proyek/nama-aplikasi/` dengan `index.html` di dalamnya.
2. Di `assets/js/proyek.js`, salin satu blok proyek dan ubah isinya.
3. Isi `demo: "proyek/nama-aplikasi/"`. Tombol "Buka demo" muncul otomatis.

GitHub Pages hanya menjalankan HTML, CSS, dan JavaScript. Aplikasi PHP atau Laravel perlu versi demo statis dengan data fiktif.

## Sebelum mengunggah demo

Pastikan tidak ada kata sandi, berkas `.env`, alamat server internal, nama orang, nomor pegawai, atau data pelanggan yang asli.

Lisensi pihak ketiga: Three.js (MIT), Matter.js (MIT), huruf Gabarito (SIL Open Font License 1.1).
