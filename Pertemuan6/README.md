**Tugas 06 - Prak. Pemrograman Berbasis Web - B**



Pada tugas Pertemuan 06 ini, dilakukan pengembangan aplikasi web Data Mahasiswa berbasis PHP dan MySQL dengan mengacu pada struktur file di dalam folder Pertemuan6. Aplikasi ini mengelola data mahasiswa secara lengkap (CRUD), mulai dari menampilkan daftar, menambahkan data baru, mengubah data, hingga menghapus data. Selain fungsi dasar tersebut, dilakukan pengembangan lanjutan berupa penambahan fitur pencarian data beserta tombol reset serta penambahan kolom predikat berdasarkan nilai IPK mahasiswa. Melalui praktik ini, saya mempelajari cara mengorganisasikan file kode PHP secara terpisah sesuai fungsinya serta mengembangkan antarmuka dan fitur aplikasi secara bertahap agar lebih mudah digunakan.   


**Tampilan Awal Data Mahasiswa (Sebelum Pengembangan)**


Pada tahap awal, halaman utama aplikasi (index.php) menampilkan judul Data Mahasiswa, satu tombol biru + Tambah Mahasiswa, serta tabel berisi tujuh baris data mahasiswa. Kolom yang ditampilkan meliputi NIM, Nama, Email, Prodi, Angkatan, IPK, dan Aksi (Edit | Hapus). Dari sisi alur kode, koneksi database diatur melalui koneksi.php dan persiapan awal melalui setup.php, sedangkan proses tambah, ubah, dan hapus data dipisahkan ke dalam file create.php, store.php, simpan.php, edit.php, update.php, dan delete.php. Pada kondisi ini, aplikasi sudah dapat menjalankan fungsi CRUD dasar, namun pengguna masih harus mencari data secara manual karena belum tersedia kolom pencarian.   

*Screenshot Tampilan Awal Data Mahasiswa:*

![Tampilan Awal Data Mahasiswa](asset/ss-sebelum.png)



Pada pengembangan pertama, ditambahkan kotak pencarian (Cari NIM, nama, prodi...) beserta tombol Cari di bagian kanan atas tabel. Penambahan fitur ini memudahkan pengguna dalam mencari data mahasiswa tertentu tanpa harus melihat seluruh baris satu per satu. Tata letak tabel dan tombol + Tambah Mahasiswa tetap dipertahankan agar tampilan halaman tetap rapi dan mudah dipahami.

*Screenshot Penambahan Fitur Pencarian*

![Hasil Pencarian dan Tombol Reset](asset/ss-sesudah2.png)



Menguji Hasil Pencarian dan Tombol ResetPada tahap berikutnya, dilakukan pengujian fitur pencarian dengan memasukkan kata kunci Hukum pada kolom pencarian lalu menekan tombol Cari. Hasilnya, tabel hanya menampilkan satu baris data mahasiswa yang sesuai, yaitu Rihanna Putri dengan NIM 841002948 dan program studi Hukum. Selain itu, tombol Reset muncul di sebelah kanan tombol Cari untuk memudahkan pengguna mengembalikan tampilan ke seluruh data mahasiswa tanpa harus menghapus kata kunci secara manual.   





**Menambahkan Kolom IPK & Predikat**



Pada tahap pengembangan terakhir, kolom IPK pada tabel diperbarui menjadi IPK & Predikat sehingga setiap nilai IPK langsung dilengkapi keterangan predikat di bawahnya. Berdasarkan hasil tampilan pada halaman utama, mahasiswa dengan IPK 3.92, 3.82, 3.70, dan 3.83 mendapatkan predikat Cumlaude, mahasiswa dengan IPK 3.46 mendapatkan predikat Sangat Memuaskan, serta mahasiswa dengan IPK 2.94 dan 2.70 mendapatkan predikat Baik. Perubahan ini membuat informasi akademik pada tabel menjadi lebih informatif dan mudah dibaca.

*Screenshot Kolom IPK dan Predikat*

![Kolom IPK dan Predikat](asset/ss-sesudah3.png)



**Kesimpulan**




Berdasarkan praktik Pertemuan 06 ini, saya mempelajari cara membangun dan mengembangkan aplikasi web manajemen data mahasiswa menggunakan PHP dan MySQL dengan struktur file yang terpisah sesuai tugasnya masing-masing. Pengembangan dilakukan secara bertahap, mulai dari tampilan tabel CRUD dasar, penambahan kolom pencarian beserta tombol reset, hingga penyajian predikat berdasarkan nilai IPK. Melalui latihan ini, saya dapat memahami alur kerja halaman utama dan file pendukungnya secara lebih jelas serta melihat langsung bagaimana setiap penambahan fitur meningkatkan kemudahan penggunaan aplikasi.   