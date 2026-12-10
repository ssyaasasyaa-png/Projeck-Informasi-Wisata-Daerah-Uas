Informasi Wisata Daerah Jelajah Nusantara — Paket Project 

Website informasi dan pemesanan paket wisata Indonesia.

## Identitas
- **Nama:** Syasya Nadia Herliani
- **NIM:** 241091700343
- **Program studi:** Sistem Informasi S-1
- **Universitas:** Universitas Pamulang, Kampus Serang
- **Mata kuliah:** Pemrograman Web 1 (UAS Semester Ganjil 2026/2027)
- **Nomor absen:** 25
- **Tema proyek:** Tema 25 - Website Informasi Pemesanan Paket Wisata

## Deskripsi
Jelajah Nusantara menampilkan enam paket wisata contoh (Bali, Yogyakarta, Labuan Bajo, Raja Ampat, Bromo, Lombok) lengkap dengan harga, durasi, fasilitas, jadwal keberangkatan, dan itinerari. Pengguna dapat mencari dan menyaring paket, melihat detailnya, lalu mengisi formulir pemesanan. Seluruh data paket, harga, dan kontak adalah **data simulasi**; tidak ada pembayaran atau pemesanan sungguhan.

## Tujuan pengembangan
Menerapkan HTML5 semantik, CSS responsif, JavaScript (variabel, fungsi, percabangan, array, perulangan), DOM, event handling, jQuery, dan AJAX dalam satu website yang membantu pengguna membandingkan paket wisata dan menyimulasikan pemesanan.

## Fitur
- Beranda: hero, keunggulan layanan, destinasi unggulan, ringkasan data yang dihitung dari JSON.
- Daftar paket dimuat dengan **AJAX (`$.ajax`)** dari `data/paket-wisata.json`, dengan indikator loading, pesan berhasil, dan pesan gagal.
- Pencarian (nama/lokasi), filter kategori, filter rentang harga, tombol reset, dan pesan jika tidak ada hasil.
- Detail paket dalam modal (tanpa reload), dapat ditutup dengan tombol, klik latar, atau tombol Esc.
- Formulir pemesanan dengan validasi nama, email, telepon, paket, tanggal (tidak boleh lampau), dan jumlah peserta (bilangan bulat positif), serta estimasi total otomatis.
- Tabel pemesanan (nomor, pemesan, paket, keberangkatan, peserta, aksi) dengan konfirmasi sebelum hapus; data tersimpan di `localStorage`.
- Tentang Kami, Kontak (data simulasi) dengan formulir pesan, dan footer.
- Tampilan interaktif: hero dengan awan bergerak, pencarian cepat, kata judul yang berganti, animasi muncul saat digulir, pratinjau paket di formulir, dan tombol kembali ke atas.
- Responsif untuk laptop, tablet, dan smartphone.

## Teknologi
HTML5, CSS3 (Grid, Flexbox, media query), JavaScript, jQuery 3.7.1 (CDN), AJAX, JSON, localStorage.

## Struktur folder

Informasi Wisata Daerah/
├── index.html
├── README.md
├── css/style.css
├── js/script.js
├── data/paket-wisata.json
└── assets/images/  

## Cara menjalankan
AJAX tidak dapat membaca file JSON jika `index.html` dibuka langsung (`file://`). Gunakan server lokal:
1. Pasang **Visual Studio Code** dan ekstensi **Live Server**.
2. Buka folder `jelajah-nusantara` di VS Code (File > Open Folder).
3. Klik kanan `index.html` > **Open with Live Server**.
4. Website terbuka di `http://127.0.0.1:5500`.

Alternatif: `python -m http.server 8000` di folder project, lalu buka `http://localhost:8000`.

## Cara menguji fitur
1. **AJAX:** muat halaman; muncul indikator loading lalu 6 kartu paket. Ganti nama file JSON sementara, muat ulang, dan pesan kesalahan harus muncul.
2. **Pencarian/filter:** ketik "bali"; pilih kategori Bahari; pilih rentang harga; klik Reset filter; ketik "zzz" untuk pesan kosong.
3. **Detail:** klik Lihat Detail, lalu tutup dengan tombol x atau Esc.
4. **Validasi:** kirim formulir kosong, isi email salah, telepon salah, tanggal lampau, jumlah 0 atau desimal.
5. **Tambah/hapus:** isi formulir valid; data muncul di tabel; klik Hapus dan konfirmasi.
6. **localStorage:** muat ulang halaman; data tetap ada. Cek di DevTools > Application > Local Storage.
7. **Responsif:** DevTools > Toggle device toolbar (Ctrl+Shift+M).


## Screenshot

### Halaman Beranda
![Halaman Beranda]<img width="957" height="445" alt="Beranda" src="https://github.com/user-attachments/assets/8f224fc4-95c1-43c8-8eee-f09927dc7ae4" />


### Halaman Paket Wisata
![Halaman Paket Wisata]<img width="958" height="447" alt="Halaman Paket Wisata" src="https://github.com/user-attachments/assets/a291233d-b987-4f3b-a6d1-4ce7f196b58d" />


### Halaman Detail Paket Wisata
![Detail Paket Wisata]<img width="958" height="449" alt="Paket Wisata" src="https://github.com/user-attachments/assets/63503844-1088-48ba-9292-d771e9778b71" />


### Halaman Pemesanan
![Formulir Pemesanan]<img width="946" height="481" alt="Pemesanan" src="https://github.com/user-attachments/assets/7ee36141-27d7-4a03-9540-5dd07f2c2336" />

### Halaman Tentang Kami
![Tentang Kami]<img width="957" height="461" alt="Tentang Kami" src="https://github.com/user-attachments/assets/c084eab4-7615-4692-aa00-c908a0adfac3" />


### Halaman Kontak
![Halaman Kontak]<img width="959" height="445" alt="Kontak" src="https://github.com/user-attachments/assets/69c06471-e555-45e7-a410-b8dd16a5c92d" />

## Tautan
- Website: _(isi setelah GitHub Pages aktif)_
- **Video tutorial:** https://youtu.be/GZltkLBhoxQ

## Catatan
Seluruh data harga, durasi, fasilitas, jadwal keberangkatan, kontak, dan transaksi pemesanan merupakan **data simulasi** untuk keperluan tugas; tidak ada pembayaran, pemesanan sungguhan, maupun database server (data riwayat tersimpan di `localStorage` browser). Aset gambar destinasi disimpan secara lokal di folder `assets/images/` (menggunakan foto untuk Bali, Bromo, Labuan Bajo, Raja Ampat, dan Yogyakarta, serta ilustrasi SVG untuk Lombok) dan dapat diganti dengan foto sendiri atau berlisensi bebas, lalu sesuaikan jalur `gambar` pada `data/paket-wisata.json`.
