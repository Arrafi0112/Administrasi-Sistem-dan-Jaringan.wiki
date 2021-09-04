# Apa itu VPS

Virtual Private Server (VPS) adalah server pribadi yang keseluruhan resource-nya hanya digunakan oleh satu pengguna saja dan tidak dipengaruhi oleh pengguna lain. Pengguna dapat mengelola secara penuh semua konfigurasi dan resource yang ada pada VPS dan melakukan apa pun yang diinginkan.

## FUNGSI VPS
Setelah menjelaskan mengenai apa itu VPS, saya akan sedikit membahas tentang fungsi dari VPS itu sendiri. Berikut beberapa fungsi VPS yang paling banyak diterapkan oleh pengguna:

* Server Website (Web Hosting)
Apa itu VPS sebagai server website?. Sebagian besar VPS digunakan untuk mengeksekusi halaman website atau disebut juga sebagai layanan web hosting. Pengguna akan menggunakan VPS di saat layanan mereka membutuhkan resource yang lebih tinggi. Biasanya sampai melewati batas penggunaan resource sehingga layanan hosting tidak dapat memenuhi permintaan. Sebagian besar pengguna yang menggunakan VPS adalah para developer yang memiliki klien atau perusahaan dengan load tinggi. Meskipun ada juga pribadi yang menggunakan layanan VPS karena traffic website yang dikelolanya sudah sangat padat.

* Sebagai File Hosting
Apa itu VPS hosting?. Selain file halaman website, VPS juga menyimpan file-file pribadi agar dapat diakses menggunakan jaringan internet di mana saja. Sebagian besar file hosting diperbolehkan pada layanan VPS saja dan tidak diizinkan pada layanan hosting karena hanya akan membebani server dan tentu saja mengganggu pengguna lain. Besarnya kapasitas penyimpanan pada VPS tergantung pada paket yang digunakan pengguna. Semakin besar disk space, semakin mahal pula biaya berlangganan per bulannya.

* Server Remote Desktop
Sebagian pengguna memanfaatkan VPS sebagai mesin yang menjalankan bisnis mereka. Pengguna yang menerapkan ini akan menaruh bot di dalam server. Bot akan menjalankan perintah yang sudah ditanamkan secara otomatis dalam rentang waktu tertentu. Ketika Bitcoin masih menjadi pembicaraan yang hangat , banyak pengguna mencoba menggunakan VPS untuk menambang BitCoin. Namun, hampir semua penyedia layanan VPS melarang penggunaan untuk tujuan seperti itu karena akan membuat server berada pada posisi load yang tinggi dalam waktu lama..

* Layanan VPN
Beberapa pengguna memanfaatkan layanan VPS untuk dijadikan server Virtual Private Network (VPN). VPN adalah sambungan koneksi pribadi dan hanya bisa digunakan oleh pengguna terdaftar yang memiliki username dan password untuk melakukan sambungan. VPN membutuhkan sebuah server yang berfungsi sebagai penghubung antarperangkat. Server VPN ini dapat berupa komputer atau VPS yang sudah terinstall VPN server di dalamnya.

* Hosting Aplikasi
Terkadang developer melakukan pengembangan dan pengetesan aplikasi yang sedang dikembangkannya menggunakan VPS yang dimanfaatkan sebagai hosting aplikasi. VPS juga dapat digunakan untuk membangun custom mission critical software tanpa harus mengeluarkan biaya yang tinggi.

* Mesin Percobaan
Pada proses pengembangan website, terkadang Anda harus melakukan pengetesan yang mencakup kebutuhan sistem yang akan dijalankan. Dengan adanya VPS, segala bentuk kekurangan dapat diubah secepat mungkin. Selain itu, spesifikasi ini akan memudahkan pengembang untuk menggunakan hosting yang sesuai dengan kebutuhan website dan sistem.

* Backup Server Utama
Semua server rentan terhadap kehilangan data. Hal itu bisa terjadi karena adanya kesalahan konfigurasi bahkan pembobolan oleh orang yang tidak bertanggung jawab. Tujuan ditambahkannya backup server adalah untuk menyimpan data terakhir server secara up-to-date Sehingga ketika terjadi masalah yang tidak diinginkan pada server utama, akan ada backup server yang bisa di-restore sewaktu-waktu.

# Konfigurasi

1.Jalankan VM Ware Workstation kemudian jalankan virtual machine Proxmoxnya.

[[https://1.bp.blogspot.com/-g-g_Xp1Vu7o/YSy5ah1oA7I/AAAAAAAANp8/f1qas97CnNU01-tPzCDV52xBNuXDgl8VgCLcBGAsYHQ/w640-h380/Screenshot_30.png]]

2. Kemudian buka browser pada device client kemudian masukan`https://` diikuti dengan ip address dari Proxmoxnya dan juga port defaultnya yaitu `8006`. Jika sudah muncul tampilan `your connection is not private` maka pilih advanced.

[[https://1.bp.blogspot.com/-ABrm2hss1l8/YSy5axlJegI/AAAAAAAANqE/wtsk8c96agQzQGItC8mrNFRXa8REIOFkwCLcBGAsYHQ/w640-h378/Screenshot_32.png]]

3. Klik `Processed to 192.168.43.140 (unsafe)` untuk masuk ke web proxmox.

[[https://1.bp.blogspot.com/-r_voiFhJdQA/YSy5bPdAgQI/AAAAAAAANqI/kaPK4tN8eJQsyWnps96v06MUgRtGlvWZwCLcBGAsYHQ/w640-h378/Screenshot_33.png]]

4. Login menggunakan user root beserta password yang sudah dikonfigurasi.

[[https://1.bp.blogspot.com/-GIkpZH1cWaU/YSy5bljiszI/AAAAAAAANqQ/xHMp2eZmzeIidza_fFWczowghCiXXyhfACLcBGAsYHQ/w640-h314/Screenshot_35.png]]

5. Klik `ok` saja pada bagian ini.

[[https://1.bp.blogspot.com/-He6o-d7QlEQ/YSy5b_9ttpI/AAAAAAAANqU/GJ29tCae8J0hYvZ36Sn3CV2HVPgeK0_NACLcBGAsYHQ/w640-h134/Screenshot_36.png]]

6. Masuk ke menu pve > local > CT template kemudian klik templates.

[[https://1.bp.blogspot.com/-NCHpXpGeJC0/YTJC8WJQTGI/AAAAAAAANz4/eMrQAhF-5QYQYpwDEUp5t2iOxewa3YV3gCLcBGAsYHQ/w640-h364/Screenshot_83.png]]

7. Cari Debian10 standard, jika sudah download terlebih dahulu templatenya.

[[https://1.bp.blogspot.com/-jA11fIE2LbM/YTJC81l4jkI/AAAAAAAAN0A/YogmMkpKDdAqKpZgm-cV0NBxCMXzzLIzQCLcBGAsYHQ/w640-h430/Screenshot_84.png]]

8. Tunggu proses download template hingga muncul tulisan `TASK OK` yang artinya template sudah berhasil di download.

[[https://1.bp.blogspot.com/-m50Tgl5vNCY/YTJC9CDtsbI/AAAAAAAAN0E/JZEf1HOSAB4zuXwKPqDMfQ1lCvYvORcEQCLcBGAsYHQ/w640-h398/Screenshot_86.png]]

9. Kemudian buat Container baru dengan mengklik `create CT`.

[[https://1.bp.blogspot.com/-NVXLyVsnv8I/YTJC9q0yIQI/AAAAAAAAN0I/mD5hkURi58kkYtWZZY9ESrr_Cc8Wh6A9QCLcBGAsYHQ/w640-h346/Screenshot_88.png]]

10. Masukan hostname untuk container barunya dan jangan lupa untuk membuat passwordnya juga.

[[https://1.bp.blogspot.com/-42rWq6DmtIg/YTJC935xzKI/AAAAAAAAN0Q/TsqqHHPzR9IuKf8dog0ikRKml3S0aC15QCLcBGAsYHQ/w640-h462/Screenshot_89.png]]

11. Pada bagian template gunakan template yang tadi sudah di download yaitu `debian 10`.

[[https://1.bp.blogspot.com/-CJY6pxmH4us/YTJC-CrhL8I/AAAAAAAAN0U/rTGY30drA6ErdDlIgWRCgAgI3N0t3I98gCLcBGAsYHQ/w640-h466/Screenshot_90.png]]

12. Kemudian ubah ukuran `root disk` sesuai dengan yang dibutuhkan.

[[https://1.bp.blogspot.com/-fEfBVf3Ej1U/YTJC-SpY0SI/AAAAAAAAN0Y/QqnjwPbSmc4cH36Quk-O2EA_CVXE5y2ngCLcBGAsYHQ/w640-h468/Screenshot_91.png]]

13. gunakan corenya hanya 1 saja.

[[https://1.bp.blogspot.com/-FmPhYON09I4/YTJC-42GGQI/AAAAAAAAN0g/G3Wk6IQ64vwY5pL9n8rkQiH8lRT66D9MwCLcBGAsYHQ/w640-h464/Screenshot_93.png]]

14. 