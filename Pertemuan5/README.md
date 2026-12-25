**Tugas 05 - Prak. Pemrograman Berbasis Web - B**



Pada tugas Pertemuan 05 ini, dilakukan praktik pengembangan aplikasi web pengelolaan data mahasiswa berbasis PHP dan MySQL dengan mengacu pada struktur file di dalam folder Pertemuan5[cite: 6]. Aplikasi ini mencakup koneksi ke server MySQL, inisialisasi awal database atau tabel, form input data mahasiswa, penyimpanan data, serta pembacaan data beserta predikat akademik[cite: 6, 7, 8, 9, 10, 11, 12]. Kegiatan yang dilakukan meliputi pengisian data melalui form, pengujian proses simpan data, pengecekan daftar mahasiswa, serta pengujian validasi rentang nilai IPK[cite: 7, 8, 9, 10, 11, 12]. Melalui latihan ini, saya mempelajari cara memisahkan tanggung jawab file PHP serta melakukan verifikasi alur input, validasi, dan keluaran data secara bertahap[cite: 6, 7, 8, 9, 10, 11, 12].


**Form Input Data Mahasiswa (Tahap Awal)**


Pada langkah pertama, form input (form.php) digunakan untuk memasukkan data mahasiswa ke dalam sistem, meliputi NIM, Nama, Email, Prodi, Angkatan, dan IPK[cite: 6, 8]. Data yang diisikan pada pengujian awal adalah NIM "5822823831", Nama "Annisa Maharani", Email "nisaa22@email.com", Prodi "Hukum", Angkatan "2023", dan IPK "3.93"[cite: 8]. Setelah seluruh kolom terisi, tombol **Simpan** ditekan untuk mengirimkan data ke proses penyimpanan[cite: 6, 8].   

*Screenshot Form Input Data Mahasiswa (Tahap Awal)*

![Form Input Data Mahasiswa Awal](asset/sebelum1.png)





**Konfirmasi Penyimpanan Data (Tahap Awal)**



Pada langkah kedua, data yang dikirimkan dari form diproses oleh skrip penyimpanan (simpan.php) setelah terhubung ke server MySQL melalui "koneksi.php"[cite: 6, 9]. Hasilnya menampilkan konfirmasi bahwa koneksi ke server MySQL berhasil dan data mahasiswa berhasil disimpan[cite: 9]. Langkah ini memastikan bahwa alur pengiriman data dari form ke penyimpanan berjalan tanpa kendala[cite: 8, 9].

*Screenshot Konfirmasi Penyimpanan Data:*

![Konfirmasi Penyimpanan Data](asset/sebelum2.png)





**Menampilkan Daftar Data Mahasiswa (Tahap Awal)**



Pada langkah ketiga, data mahasiswa yang tersimpan ditampilkan melalui skrip pembacaan data (data.php)[cite: 6, 10]. Hasilnya menampilkan konfirmasi koneksi berhasil diikuti daftar NIM dan nama mahasiswa, yaitu "5822824442 - Silvia Arneta", "5822823831 - Annisa Maharani", dan "5822829529 - Raihan Ramadhan"[cite: 10]. Pada tahap awal ini, daftar belum menyertakan keterangan predikat akademik di samping nama mahasiswa[cite: 10].

*Screenshot Daftar Data Mahasiswa (Tahap Awal):*

![Daftar Data Mahasiswa Awal](asset/sebelum3.png)  





**Form Input Pengujian Batas IPK (Tahap Pengembangan)**



Pada langkah keempat, dilakukan pengujian lanjutan pada form input menggunakan data baru, yaitu NIM "5822825282", Nama "Jendra Kartok", Email "ofjendd@email.com", Prodi "Sipil", Angkatan "2023", dan IPK "4.22"[cite: 11]. Nilai IPK di atas "4.00" dimasukkan secara sengaja untuk menguji apakah validasi batas nilai bekerja pada proses penyimpanan[cite: 11, 12].

*Screenshot Form Input Pengujian Batas IPK:*

![Form Input Pengujian Batas IPK](asset/sesudah1.png)





**Validasi Gagal Simpan IPK di Luar Rentang**

Pada langkah kelima, sistem memproses data hasil pengujian batas IPK dan menolak penyimpanan karena nilai melebihi batas maksimal[cite: 11, 12]. Pesan yang muncul menyatakan bahwa koneksi ke server MySQL berhasil, namun data gagal disimpan karena nilai IPK harus berada di rentang "0.00" hingga "4.00"[cite: 12]. Langkah ini membuktikan bahwa aturan validasi pada sisi server berfungsi untuk menjaga konsistensi data[cite: 12].

*Screenshot Validasi Gagal Simpan IPK:*

![Validasi Gagal Simpan IPK](asset/sesudah2.png)





**Menampilkan Daftar Data Mahasiswa dengan Predikat**



Pada langkah keenam, tampilan keluaran data mahasiswa diperbarui sehingga menyertakan predikat akademik di samping NIM dan nama mahasiswa[cite: 7]. Berdasarkan tangkapan layar, data yang tampil adalah "5822824442 - Silvia Arneta (Cumlaude)", "5822823831 - Annisa Maharani (Cumlaude)", dan "5822829529 - Raihan Ramadhan (Cumlaude)"[cite: 7]. Perubahan ini membuat informasi pada halaman keluaran lebih informatif dibandingkan tampilan awal[cite: 7, 10].

*Screenshot Daftar Data Mahasiswa dengan Predikat:*

![Daftar Data Mahasiswa dengan Predikat](asset/sesudah3.png)





**Kesimpulan**

Berdasarkan praktik Pertemuan 05 ini, saya mempelajari cara menghubungkan PHP dengan MySQL (koneksi.php), menyiapkan struktur awal (setup.php), serta memisahkan alur form (form.php), penyimpanan (simpan.php), dan pembacaan data (data.php)[cite: 6]. Pengujian sebelum dan sesudah pengembangan menunjukkan bahwa validasi rentang nilai IPK (0.00 – 4.00) berhasil mencegah data tidak valid masuk ke sistem, sementara penambahan predikat akademik meningkatkan kejelasan informasi pada daftar mahasiswa[cite: 7, 8, 9, 10, 11, 12].