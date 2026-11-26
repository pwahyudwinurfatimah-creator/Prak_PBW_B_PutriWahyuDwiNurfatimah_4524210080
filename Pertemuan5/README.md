**Tugas 05 - Prak. Pemrograman Berbasis Web - B**


Pada tugas Pertemuan 05, dilakukan praktik pengolahan data menggunakan koneksi PHP ke MySQL pada database akademik. Tugas ini membahas perbandingan antara skrip dasar (versi original yang mengelola tabel mahasiswa) dan skrip yang telah dimodifikasi (versi modifikasi yang mengelola tabel buku).

Perubahan utama terletak pada entitas objek yang dikelola:

Sebelum Modifikasi (Versi Original): Mengolah data pada tabel mahasiswa dengan entitas seperti nim, nama, email, prodi, angkatan, dan ipk.

Sesudah Modifikasi (Versi Modifikasi): Mengolah data pada tabel buku dengan entitas seperti kode_buku, judul_buku, penulis, penerbit, tahun_terbit, dan stok.

1. Pengaturan Database dan Tabel (setup.php vs setup_modifikasi.php)

Pada langkah pertama, pemuatan skrip database dilakukan untuk membuat tabel secara otomatis di database akademik.

Versi Asli (setup.php): Membuat tabel mahasiswa dengan atribut id, nim, nama, email, prodi, angkatan, ipk, dan created_at.

Versi Modifikasi (setup_modifikasi.php): Dimodifikasi untuk membuat tabel buku dengan atribut id, kode_buku, judul_buku, penulis, penerbit, tahun_terbit, stok, dan created_at.

Screenshot Setup Database:

2. Form Input Data (form.php vs form_modifikasi.php)

Formulir HTML digunakan untuk menerima inputan dari pengguna sebelum dikirimkan ke server.

Versi Asli (form.php): Memiliki input elemen untuk biodata mahasiswa (nim, nama, email, prodi, angkatan, ipk).

Versi Modifikasi (form_modifikasi.php): Memiliki input elemen untuk data buku (kode_buku, judul_buku, penulis, penerbit, tahun_terbit, stok).

Screenshot Form Input:

3. Proses Simpan Data (simpan.php vs simpan_modifikasi.php)

Skrip PHP yang memproses data bertipe POST dari formulir untuk dimasukkan ke dalam database menggunakan perintah INSERT INTO.

Versi Asli (simpan.php): Menangkap data mahasiswa dari $_POST dan menjalankan query INSERT INTO mahasiswa (...) VALUES (...).

Versi Modifikasi (simpan_modifikasi.php): Menangkap data buku dari $_POST dan menjalankan query INSERT INTO buku (...) VALUES (...).

Screenshot Simpan Data:

4. Tampilan Data (data.php vs data_modifikasi.php)

Skrip PHP untuk menampilkan seluruh baris data dari database menggunakan perintah SQL SELECT * FROM.

Versi Asli (data.php): Melakukan SELECT * FROM mahasiswa dan menampilkan nim serta nama.

Versi Modifikasi (data_modifikasi.php): Melakukan SELECT * FROM buku dan menampilkan kode_buku serta judul_buku.

Screenshot Tampilan Data:

5. Koneksi Database (koneksi.php vs koneksi_modifikasi.php)

Kedua file (koneksi.php dan koneksi_modifikasi.php) menggunakan parameter konfigurasi koneksi yang sama ke MySQL 127.0.0.1:3306 dengan basis data akademik.

Screenshot Koneksi Database: