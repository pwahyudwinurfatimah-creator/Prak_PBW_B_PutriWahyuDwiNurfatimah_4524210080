**Tugas 10 - Prak. Pemrograman Berbasis Web - B**





Pada tugas praktikum 10 ini, digunakan template **CodeIgniter 4 Application Starter** sebagai fondasi pengembangan aplikasi web berbasis PHP yang ringan, cepat, fleksibel, dan aman. Dokumentasi bawaan proyek ini menjelaskan pengenalan framework, tata cara instalasi serta pembaruan melalui Composer, konfigurasi awal lingkungan, pemindahan entry point ke direktori "public/", pengelolaan repositori, serta kebutuhan server minimum yang wajib dipenuhi sebelum menjalankan aplikasi.





**Pengenalan CodeIgniter 4**



Pada bagian awal, CodeIgniter diperkenalkan sebagai PHP full-stack web framework yang dibangun dari repositori pengembangan resmi CodeIgniter 4 dan dapat dipasang menggunakan Composer. Referensi lanjutan, diskusi komunitas, serta dokumentasi teknis tersedia melalui situs resmi, forum CodeIgniter 4, dan panduan pengguna sesuai versi framework yang digunakan.





**Instalasi dan Pembaruan**



Pada tahap instalasi dan pembaruan, proyek dibuat menggunakan perintah "composer create-project codeigniter4/appstarter" dan diperbarui secara berkala melalui "composer update". Setiap kali rilis baru tersedia, catatan rilis perlu diperiksa untuk menyesuaikan perubahan pada folder "app" dengan menyalin atau menggabungkan berkas dari "vendor/codeigniter4/framework/app".


**Setup dan Perubahan Penting pada "index.php"**


Pada tahap konfigurasi, berkas "env" disalin menjadi ".env" untuk menyesuaikan "baseURL" serta pengaturan database aplikasi. Perubahan penting pada CodeIgniter 4 adalah pemindahan `index.php` ke dalam folder "public/", sehingga web server harus diarahkan langsung ke folder "public/" (misalnya melalui virtual host) agar logika aplikasi dan berkas framework tidak terekspos.





**Manajemen Repositori dan Kebutuhan Server**



Pada bagian pengelolaan repositori, pelacakan bug dan paket pengembangan dikelola melalui GitHub issues pada repositori utama, sedangkan dukungan teknis dan permintaan fitur diarahkan ke forum resmi. Dari sisi kebutuhan server, aplikasi mensyaratkan minimal **PHP 8.2+** dengan ekstensi "intl", "mbstring", "json", "mysqlnd" (untuk MySQL), dan "libcurl" (jika menggunakan "HTTP\CURLRequest"), sekaligus memperhatikan berakhirnya masa dukungan versi PHP lama seperti PHP 8.1 (31 Desember 2025) dan PHP 8.2 (31 Desember 2026).





**Kesimpulan**



Berdasarkan dokumentasi CodeIgniter 4 Application Starter pada praktikum 10 ini, saya memahami alur dasar menyiapkan proyek framework modern mulai dari instalasi Composer, penyesuaian ".env", pengamanan struktur direktori "public/", hingga pengecekan ekstensi dan batas dukungan versi PHP sebelum melanjutkan ke pengembangan fitur aplikasi.