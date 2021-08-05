# Pengertian Control Panel Hosting
Control panel hosting adalah program software yang disediakan oleh penyedia web hosting yang berfungsi untuk mengoperasikan, mengatur, menjalankan, dan mengelola segala fasilitas yang ada di web hosting. Maka, dengan adanya control panel hosting ini, pemilik website dan penyedia web hosting dapat melakukan pengaturan untuk segala aktivitas yang terkait dengan domain, website, dan web hosting.

# Fungsi Control Panel Hosting
Berikut penjelasan lengkap mengenai beberapa fungsi control panel hosting:

1. Manajemen Domain
Hampir semua hal yang berkaitan dengan domain bisa Anda lakukan melalui control panel hosting. Beberapa di antaranya adalah:

Pembaruan domain
Edit DNS
Domain forwarding
Pengaturan subdomain
Mendaftarkan domain baru
Pengaturan IP address
2. Menginstall Aplikasi dengan Mudah
Ada cukup banyak aplikasi atau layanan yang bisa Anda install melalui control panel hosting. Mulai dari WordPress, Drupal, atau Joomla. 

Dengan begitu, Anda tidak perlu ribet berurusan dengan hal-hal teknis saat memasangnya. Cukup sekali klik dan aplikasi/layanan pilihan Anda bisa langsung terinstall.

3. Melakukan FTP
FTP adalah proses transfer file dari komputer ke server website Anda. FTP juga bisa membantu Anda melihat dan mengatur file/folder pada website Anda. Akan tetapi, sebelum bisa melakukan FTP, Anda harus mengaturnya dahulu di control panel hosting.

4. Manajemen File
Selain melihat file/folder melalui FTP, Anda juga bisa melakukannya langsung melalui control panel. Sebab, ada beberapa hosting yang juga menyediakan fitur ini. Walaupun tidak selengkap FTP, tapi fitur ini tentu saja membantu jika Anda hanya ingin melakukan pengecekan.

5. Manajemen Email
Yup, Anda juga bisa melakukan manajemen email melalui control panel hosting. Apa saja?

Mengatur akun email baru
Mengatur forward email
Mengatur filter spam
Manajemen akun-akun email Anda
Menghapus akun email

6. Manajemen Database
Ternyata, Anda juga bisa melakukan manajemen database langsung dari control panel, lho. Banyak control panel hosting yang sudah mengintegrasikan MySQL ke dalamnya, sehingga Anda tinggal pakai saja. Hal ini tentu saja sangat membantu karena Anda tak perlu menggunakan aplikasi atau layanan dari luar.

7. Backup Data
Tak perlu takut data di website Anda raib karena control panel hosting juga menyediakan fitur backup. Bahkan, tak jarang fitur tersebut bisa melakukan backup otomatis dalam jangka waktu tertentu, lho. Praktis sekali, bukan?

# Apa itu Ajenti Admin Panel

Ajenti Admin Panel sendiri adalah open source tools yang berfungsi sebagai sistem manajemen control panel berbasis web untuk mengelola dan monitoring  server berbasis Linux yang berlisensi open source. 

Tools ini bisa digunakan untuk konfigurasi sekaligus monitoring software dan service pada server berbasis linux seperti Apache, Cron, File System Management, Firewall, FTP, Squid Proxy dan lainnya yang bisa di gunakan dan di manfaatkan.

# Konfigurasi

1. Aktifkan debiannya terlebih dahulu kemudian loginnya menggunakan aplikasi Putty.

[[https://1.bp.blogspot.com/-jv-MCnRIkuA/YQwI4w3_BHI/AAAAAAAANfE/9QNWwn5wTJkhfFT_Th5p6hQ2t9w5FNK-QCLcBGAsYHQ/w640-h238/Screenshot_41.png]]

2. Periksan terlebih dahulu repo dari debiannya apakah sudah ada atau belum, jika belum ada bisa dilihat di link ini: [repo debian 9](https://www.linuxsec.org/2019/01/repo-lokal-debian-stretch.html)

> nano /etc/apt/sources.list

[[https://1.bp.blogspot.com/-z8Q4gOq5GbI/YQQCPM-0-dI/AAAAAAAANb0/FGeHT1N1qMAuQ4H7n4y8JSp4TlLF1wvzQCLcBGAsYHQ/w640-h316/Screenshot_1.png]]

3. Kemudian cek IP Address yang terkoneksi dengan internet.

> ip a

/

> ifconfig

[[https://1.bp.blogspot.com/-zXcYckOJceM/YQQCS4HwWmI/AAAAAAAANcc/636DR3JbKXcS_uVBQlwqe0FEsuXyV1CdQCLcBGAsYHQ/w640-h184/Screenshot_2.png]]

4. Lakukan update pada repositori yang telah dimasukan dan tunggu hingga proses update selesai.

> apt-get update

[[https://1.bp.blogspot.com/-NJIw56tdYVE/YQQCT2OP6TI/AAAAAAAANcs/yRCNg_kyQ-cihbqcVitjbOOZbLHqgYudwCLcBGAsYHQ/w640-h240/Screenshot_3.png]]

5. Kemudian tambahkan repo ajentinya.

> wget http://repo.ajenti.org/debian/key -O- | apt-key add -

[[https://1.bp.blogspot.com/-6RZQqR8-cuY/YQQCUDNi1ZI/AAAAAAAANcw/lwXQaWgPGTcF6z4q4OnsUi-Q8FAHiIFFgCLcBGAsYHQ/w640-h222/Screenshot_4.png]]

6. Masukan repository ajenti ke dalam source list menggunakan perintah echo

> echo "deb http://repo.ajenti.org/debian main main debian"| tee -a /etc/apt/sources.list

[[https://1.bp.blogspot.com/-jXaSPf0kPRw/YQQCUeMiekI/AAAAAAAANc0/x89Wp8tyeEk4xoGi_C2mET6qA1JwVW96gCLcBGAsYHQ/w640-h52/Screenshot_5.png]]

7. Lakukan update lagi terhadap repositorynya.

> apt-get update

[[https://1.bp.blogspot.com/-YnpH7b1Tr90/YQQCUjJabnI/AAAAAAAANc4/T2DiJQpg60Eim-8iE0HgEm1PgLGgpy_AgCLcBGAsYHQ/w640-h76/Screenshot_6.png]]

8. Kemudian lakukan penginstallan ajenti

> apt-get install ajenti

[[https://1.bp.blogspot.com/-s5QYv7iovow/YQQCVOq9yUI/AAAAAAAANc8/D1Gq1mptiokSAjCWfOjLXaGifhRUPO9KQCLcBGAsYHQ/w640-h452/Screenshot_7.png]]

9. Kemudian lihat pada sertifikat ajentinya pada bagian default root, default password dan port https.

[[https://1.bp.blogspot.com/-irt65C797Vs/YQQCVUwnG4I/AAAAAAAANdA/y3H80QlH1R0cNA97xV6H4bFQxfw3cavgACLcBGAsYHQ/w640-h524/Screenshot_8.png]]

10. Periksa status layanan ajenti, jika tidak terjadi masalah maka statusnya running.

> service ajenti status

[[https://1.bp.blogspot.com/-7GparZPJYOU/YQQCVf8kWpI/AAAAAAAANdE/NY7er92JTxQieZjn1xKWO9Ljk-1JctcDgCLcBGAsYHQ/w640-h222/Screenshot_9.png]]

11. Sebelum menyalakan OS client pastikan adapter yang digunakan memiliki ip yang satu segment dengan debian server.

[[https://1.bp.blogspot.com/-VpV6p4RUHHg/YQq5uTNB3MI/AAAAAAAANeU/Ihqsa8I-mtgCWFR3JbYytZtjuXEitVvoQCLcBGAsYHQ/w640-h70/Screenshot_40.png]]

12. Buka browser pada OS client kemudian masukan IP dari Debiannya kemudian ada peringatan tentang resiko terhadap keamanan, ini klik advanced.

> https://12.12.12.76:8000

[[https://1.bp.blogspot.com/-bqVDlfBnbfo/YQQCO5nZ-8I/AAAAAAAANb4/6CqFXXwyKeoi5Z9C2V9mgE8R4Mmyxo-pwCLcBGAsYHQ/w640-h306/Screenshot_10.png]]

13. Kemudian ada peringatan lagi lalu klik saja `accept risk and continue`

[[https://1.bp.blogspot.com/-gCFFahhF3a8/YQQCO74joCI/AAAAAAAANbw/HFguXRnf_Z8AW6zmcpuqmzHIXfoAoJGuwCLcBGAsYHQ/w640-h208/Screenshot_11.png]]

14. Masukan default root dan default password sesuai certifikat ketika install ajenti

[[https://1.bp.blogspot.com/-DhTFbDsDSk8/YQQCPsLKOCI/AAAAAAAANb8/O7cod6VWGhY3EUCrRuLUPJFSP0NNTGY_ACLcBGAsYHQ/w640-h627/Screenshot_12.png]]

15. Maka tampilan dashboardnya akan seperti pada gambar dibawah, terlihat nama user dari debian servernya. Kemudian klik add widget pada bagian kanan atas.

[[https://1.bp.blogspot.com/-NSdxYsb2T0I/YQQCP9EcGHI/AAAAAAAANcA/IgxfKEHA4Wwz_8wrVA3BfsUy0OqLp8FjQCLcBGAsYHQ/w640-h378/Screenshot_13.png]]

17. Selanjutnya pilih `immediate traffic` lalu pilih interface yang ingin ditampilkan.

[[https://1.bp.blogspot.com/-pDdqFs1SCCU/YQQtexCybVI/AAAAAAAANdk/Cr5ZUat887ABYC8uM4YywHOAVfHeTZgAACLcBGAsYHQ/w548-h640/Screenshot_2.png]]

18. Maka hasilnya pada bagian bawah kiri di dashboard, ada informasi tentang interface yang dipilih tadi tentang kecepatan trafficnya.

[[https://1.bp.blogspot.com/-ppU4o3H6DsI/YQQCTMegiYI/AAAAAAAANcg/NkjUuWXzZIoZz_BYrCBc2GN8IAnFwPqcACLcBGAsYHQ/w640-h308/Screenshot_20.png]]

19. Selanjutnya lakukan konfigurasi, klik menu `configure` dibawah `dashboard`. Kemudian Ubah bahasa menjadi `en_US`, IP dan Port ubah sesuai kebutuhan saja.

[[https://1.bp.blogspot.com/-Y8j9QbGNC80/YQQCQOFFyFI/AAAAAAAANcE/s8tw0ylOUxsuKhYEmssHZOLJwesB2JyGQCLcBGAsYHQ/w640-h370/Screenshot_14.png]]

20. Kemudian Scroll kebawah lalu klik add user untuk menambahkan user baru pada ajentinya, ketika membuat user baru jangan lupa untuk mengganti username dan passwordnya. Untuk menambahkan permissionnya double klik saja pada user yang ingin ditambah

[[https://1.bp.blogspot.com/-E1daZ_a07a8/YQQCQXrzrmI/AAAAAAAANcI/aNGUEUhuu6wgQr6_iuIqhboGBB2Hydk1gCLcBGAsYHQ/w640-h410/Screenshot_15.png]]

21. Jangan lupa disave dan direstart ketika sudah melakukan konfigurasi.

[[https://1.bp.blogspot.com/-jMDk_N6DEzo/YQQCQp4MOyI/AAAAAAAANcM/o2-dyxztgio96endt3tlU8E6b4H3c60rwCLcBGAsYHQ/w640-h122/Screenshot_16.png]]

22. Logout dari akun root kemudian masuk lagi ke login page ajenti, karena tadi sudah mengganti port maka masukan port yang telah dikonfigurasi kemudian login menggunakan akun baru.

[[https://1.bp.blogspot.com/-u5LoNtBwK7k/YQQCR6cbqoI/AAAAAAAANcU/5MwgMNjR4FQu7RK2FNiRxzHWGe-GzUPYgCLcBGAsYHQ/w640-h318/Screenshot_18.png]]

23. Maka tampilannya akan seperti pada gambar dibawah, permission yang dimasukan juga akan terlihat.

[[https://1.bp.blogspot.com/-eVuFh70m9LY/YQQCSfB_6gI/AAAAAAAANcY/pdA2rFLXCH0QgyhASE-ELyMdXKsMdpX6ACLcBGAsYHQ/w640-h290/Screenshot_19.png]]

24. Masuk ke menu `plugin` kemudian cari nginx dan samba kemudian download kedua hal tersebut.

[[https://1.bp.blogspot.com/-Lt-PGoY3WGk/YQvlnBqNTaI/AAAAAAAANeg/Im10b7ydwgcMQC90S_o0xuaWLzOsBVUagCLcBGAsYHQ/w640-h256/Screenshot_nginx.png]]

25. Jika sudah mengklik download maka akan masuk ke termmina lalu ketik y untuk melanjutkan penginstallan nginx.

[[https://1.bp.blogspot.com/-96_Uqk2ieE0/YQvlmy3EBKI/AAAAAAAANec/MO0tEUM0bdESOjcl2cuQ5US7Uy5DEugIgCLcBGAsYHQ/w640-h482/Download%2Bnginx.png]]

26. Kalo udah selesai maka ada label `installation complete!`.

[[https://1.bp.blogspot.com/-o7474qmQKpU/YQvlnAfKoNI/AAAAAAAANek/QQ1Bg6X2fXQnZCzp3q_dcPfS1WyHv0g1wCLcBGAsYHQ/w640-h104/installation%2Bcomplete.png]]

27. Kemudian lakukan penegetesan pada nginx dengan memasukan ip addressnya saja, jika tidak terjadi kesalahan dalam penginstalan maka tampilan akan seperti pada gambar dibawah.

[[https://1.bp.blogspot.com/-4TaApz-tt1E/YQvuMlw4PfI/AAAAAAAANe0/k-FdyZwZhsEXVKQDPDLpeh6Db8qwolHuQCLcBGAsYHQ/w640-h216/Screenshot_17.png]]

28. Lalu buat File samba baru pada service samba kemudian test menggunakan client windows dengan tekan `windows+r` kemudian masukan ipnya dengan format `\\.192.168.43.9`. jika konfigurasi benar maka tampilan akan seperti pada gambar dibawah.


[[https://1.bp.blogspot.com/-LUnYde1kYi8/YQvuMpPoQTI/AAAAAAAANe4/toSVv97r6NIh7dxeB9BtlpWg6PH3fhEpgCLcBGAsYHQ/w640-h198/Screenshot_30.png]]

*ip berubah karena mengganti jaringan internetnya.
