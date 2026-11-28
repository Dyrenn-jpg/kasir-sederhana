# Kasir Sederhana

Aplikasi catatan transaksi kasir berbasis web sederhana untuk mencatat item belanja, menghitung total bayar, dan mencetak ringkasan struk.

![Tampilan halaman web YouTube Music pada peramban untuk pengujian tautan gambar relatif dokumentasi](docs/demo.png)

## Daftar Isi

- [Fitur](#fitur)
- [Instalasi](#instalasi)
- [Persyaratan](#persyaratan)
- [Lisensi](#lisensi)

## Fitur

- [x] Menambah daftar barang beserta harga satuan dan jumlah unit
- [x] Menghitung subtotal per item dan total keseluruhan secara otomatis
- [x] Melakukan reset transaksi untuk memulai pesanan baru
- [ ] Menyimpan riwayat transaksi ke database permanen

## Instalasi

1. Kloning repository proyek ke direktori lokal komputer Anda:

   ```bash
   git clone [https://github.com/username/kasir-sederhana.git](https://github.com/username/kasir-sederhana.git)
   ```

2. Masuk ke folder utama proyek:

   ```bash
   cd kasir-sederhana
   ```

3. Salin file konfigurasi contoh menjadi file konfigurasi aktif:

   ```bash
   cp .env.example .env
   ```

4. Jalankan server lokal atau buka berkas aplikasi pada peramban:

   ```bash
   php -S localhost:8000 -t public
   ```

## Persyaratan

| Komponen | Keterangan | Versi / Spesifikasi |
| :--- | :--- | :--- |
| Sistem Operasi | Lingkungan pengembangan lokal | Windows 11 / Linux / macOS |
| Runtime / Server | Menjalankan aplikasi dan skrip | PHP 8.3+ |
| Version Control | Mengelola riwayat perubahan kode | Git 2.40+ |

## Lisensi

Proyek ini menggunakan lisensi terbuka yang dapat dilihat pada berkas [LICENSE](LICENSE).