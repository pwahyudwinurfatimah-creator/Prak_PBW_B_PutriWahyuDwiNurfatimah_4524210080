**Tugas 07 - Prak. Pemrograman Berbasis Web - B**




Pada tugas Pertemuan 07 ini, dilakukan pengembangan aplikasi web CRUD berbasis PHP dan MySQL menggunakan database "penjualan" dengan menerapkan arsitektur **MVC (Model-View-Controller)**. Aplikasi ini memisahkan pengelolaan data, logika penghubung, dan tampilan antarmuka ke dalam komponen yang terstruktur, yaitu **Model** (ProdukModel.php), **View** (views/produk/), dan **Controller** (ProdukController.php). Melalui praktik ini, saya mempelajari cara mengorganisasikan kode aplikasi agar lebih rapi, aman, dan mudah dipelihara, sekaligus mendokumentasikan hasil pengujian antarmuka melalui tangkapan layar.





**Konsep Arsitektur MVC**



Pada bagian ini, aplikasi dibagi menjadi tiga komponen utama agar tanggung jawab tiap file tidak saling tumpang tindih. Komponen **Model** (ProdukModel.php) menangani seluruh interaksi langsung dengan database "penjualan", seperti pengambilan dan manipulasi data produk. Komponen **View** (views/produk/) berperan sebagai antarmuka pengguna untuk menampilkan daftar produk serta form tambah dan edit, sedangkan **Controller** (ProdukController.php) bertindak sebagai jembatan yang menerima permintaan dari pengguna, memanggil Model, lalu meneruskan hasilnya ke View.





**Penjelasan Bagian Kode Terpenting**



Pada implementasi kode, terdapat lima bagian utama yang menopang alur kerja dan keamanan aplikasi. Kelas "ProdukController" mengatur komunikasi antara Model dan View, sementara kelas "ProdukModel" mengisolasi query database agar tidak tercampur di file tampilan. Untuk keamanan dan keterbacaan data, fungsi mysqli_real_escape_string() digunakan untuk mengamankan input teks dari karakter khusus, number_format($harga, 0, ',', '.') memformat harga menjadi tampilan rupiah yang rapi, dan include "../../koneksi.php"; menghubungkan file di dalam sub-folder views ke konfigurasi database utama.





**Halaman Utama (Daftar Produk)**



Pada langkah ini, halaman utama menampilkan tabel daftar produk dari database "penjualan" lengkap dengan tombol aksi serta informasi harga yang sudah diformat secara rapi. Tampilan ini digunakan untuk memastikan bahwa alur pengambilan data dari Model melalui Controller ke View berjalan sesuai harapan.

*Screenshot Halaman Utama (Daftar Produk):*

![Screenshot Halaman Utama](images/halaman-utama.png)





**Form Tambah Produk**



Pada langkah ini, antarmuka form tambah produk digunakan untuk memasukkan data produk baru ke dalam sistem sebelum diproses dan disimpan ke database "penjualan". Pengujian tampilan dilakukan melalui dua tangkapan layar untuk memeriksa kelengkapan kolom input serta respons antarmuka saat pengisian data.

*Screenshot Form Tambah Produk:*

![Screenshot Form Tambah Produk](images/form-tambah1.png)

![Screenshot Form Tambah Produk](images/form-tambah2.png)





**Form Edit Produk**



Pada langkah ini, antarmuka form edit produk digunakan untuk memperbarui data produk yang sudah tersimpan di database "penjualan". Dua tangkapan layar disertakan untuk memperlihatkan alur pengisian ulang data lama serta perubahan nilai sebelum proses pembaruan dijalankan.

*Screenshot Form Edit Produk:*

![Screenshot Form Edit Produk](images/form-edit1.png)

![Screenshot Form Edit Produk](images/form-edit2.png)





**Kesimpulan**



Berdasarkan praktik Pertemuan 07 ini, saya mempelajari penerapan arsitektur MVC pada aplikasi web CRUD berbasis PHP dan MySQL dengan database "penjualan". Pemisahan antara ProdukModel.php, ProdukController.php, dan views/produk/ membuat alur kerja lebih terstruktur, sementara penggunaan fungsi pengamanan input, pemformatan harga, serta impor koneksi yang tepat membantu menjaga stabilitas dan keterbacaan aplikasi.