# Laravel Library App

Laravel library app adalah sebuah aplikasi web yang memungkinkan pengguna untuk meminjam buku dari perpustakaan secara online dengan menggunakan framework Laravel. Aplikasi ini memiliki fitur autentikasi laravel, yaitu proses verifikasi identitas pengguna sebelum mengakses fitur-fitur tertentu. Salah satu fitur utama dari aplikasi ini adalah loan buku, yaitu fitur yang memungkinkan pengguna untuk memilih buku yang ingin dipinjam, melihat jumlah buku yang tersedia, dan mengembalikan buku sesuai dengan batas waktu yang ditentukan. Aplikasi ini juga menggunakan seeder dan factory untuk migrate database lebih mudah, serta menggunakan blade, alpinejs, dan tailwinds untuk tampilan antarmuka pengguna.

## Instalasi

Untuk menjalankan aplikasi ini, anda memerlukan:

- PHP versi 8.0 atau lebih tinggi
- Composer
- MySQL
- Node.js dan NPM

Langkah-langkah instalasi adalah sebagai berikut:

1. Clone repositori ini ke direktori lokal anda dengan perintah `git clone https://github.com/riraonline/laravel-library-app.git`
2. Masuk ke direktori aplikasi dengan perintah `cd laravel-library-app`
3. Jalankan perintah `composer install` untuk menginstal dependensi PHP
4. Jalankan perintah `cp .env.example .env` untuk membuat file konfigurasi
5. Edit file .env sesuai dengan konfigurasi database anda
6. Jalankan perintah `php artisan key:generate` untuk membuat kunci aplikasi
7. Jalankan perintah `php artisan migrate --seed` untuk membuat tabel database dan mengisi data awal
8. Jalankan perintah `npm install` untuk menginstal dependensi JavaScript
9. Jalankan perintah `npm run dev` untuk mengkompilasi aset
10. Jalankan perintah `php artisan serve` untuk menjalankan server lokal

## Penggunaan

Setelah menjalankan server lokal, anda dapat mengakses aplikasi di http://localhost:8000

## Preview

1. Halaman Home
![Halaman Depan](assets/images/tampilan_depan.png)

2. Halaman Register
![Halaman Formulir Register](assets/images/halaman_register.png)

3. Halaman Login
![Halaman Formulir Login](assets/images/halaman_login.png)

4. Halaman Setelah Register/Login
![Halaman Depan Setelah Register/Login](assets/images/tampilan_depan_setelah_register.png)

5. Halaman Formulir Meminjam Buku
![Halaman Formulir untuk Meminjam Buku yang dipilih](assets/images/formulir_pinjam_buku.png)

6. Halaman Informasi Buku yang Sedang atau Berhasil di pinjam
![Halaman Informasi Buku yang sedang atau berhasil di pinjam](assets/images/informasi_buku_yang_dipinjam.png)

7. Halaman Setting Update dan Delete Akun Pengguna
![Halaman CRUD User](assets/images/setting_update_delete_user.png)

## Lisensi

Aplikasi ini dilisensikan di bawah [MIT License].

## Reference

[Sumber Rujukan](https://github.com/agisx/laravel-library-app)