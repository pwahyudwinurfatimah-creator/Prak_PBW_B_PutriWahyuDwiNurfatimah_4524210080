**Tugas 08 - Prak. Pemrograman Berbasis Web - B**





Pada tugas praktikum 08 ini, digunakan kerangka awal **CodeIgniter 4 Application Starter** sebagai fondasi pengembangan aplikasi web berbasis PHP yang ringan, cepat, fleksibel, dan aman. Dokumentasi bawaan proyek ini menguraikan pengenalan framework, tata cara instalasi serta pembaruan melalui Composer, konfigurasi awal lingkungan, perubahan struktur entry point di folder "public/", pengelolaan repositori, serta kebutuhan server minimum yang wajib dipenuhi sebelum aplikasi dijalankan.





**Pengenalan CodeIgniter 4**



Pada bagian awal, CodeIgniter diperkenalkan sebagai PHP full-stack web framework yang dibangun dari repositori pengembangan resmi CodeIgniter 4 dan dapat dipasang melalui Composer. Informasi tambahan, diskusi komunitas, serta dokumentasi teknis tersedia melalui situs resmi, forum CodeIgniter 4, dan panduan pengguna sesuai versi framework yang digunakan.





**Instalasi dan Pembaruan**



Pada tahap instalasi dan pembaruan, proyek dibuat dengan perintah "composer create-project codeigniter4/appstarter" dan diperbarui secara berkala menggunakan "composer update". Setiap kali rilis baru tersedia, catatan rilis perlu diperiksa untuk menyesuaikan perubahan pada folder "app" dengan membandingkan atau menggabungkan berkas dari "vendor/codeigniter4/framework/app".





**Setup dan Perubahan Penting pada "index.php"**



Pada tahap konfigurasi, berkas "env" disalin menjadi ".env" untuk menyesuaikan "baseURL" serta pengaturan database aplikasi. Perubahan penting pada CodeIgniter 4 adalah pemindahan "index.php" ke dalam folder "public/", sehingga web server wajib diarahkan langsung ke folder "public/" (misalnya menggunakan virtual host) agar logika aplikasi dan berkas framework tidak terekspos.





**Manajemen Repositori dan Kebutuhan Server**



Pada bagian pengelolaan repositori, pelacakan bug dan paket pengembangan dikelola melalui GitHub issues pada repositori utama, sedangkan dukungan teknis dan permintaan fitur diarahkan ke forum resmi. Dari sisi kebutuhan server, aplikasi mensyaratkan minimal **PHP 8.2+** dengan ekstensi "intl", "mbstring", "json", "mysqlnd" (untuk MySQL), dan "libcurl" (jika menggunakan "HTTP\CURLRequest"), sekaligus memperhatikan siklus dukungan versi PHP lama seperti PHP 8.1 (berakhir 31 Desember 2025) dan PHP 8.2 (berakhir 31 Desember 2026).





**Kesimpulan**



Berdasarkan dokumentasi CodeIgniter 4 Application Starter pada praktikum 08 ini, saya memahami alur dasar menyiapkan proyek framework modern mulai dari instalasi Composer, penyesuaian ".env", pengamanan struktur direktori "public/", hingga pengecekan ekstensi dan batas dukungan versi PHP sebelum tahap pengembangan lanjutan dimulai.