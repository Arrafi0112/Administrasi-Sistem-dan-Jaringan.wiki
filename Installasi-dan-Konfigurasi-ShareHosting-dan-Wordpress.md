
# Share Hosting

Shared hosting adalah layanan hosting dimana sebuah account hosting diletakan bersama-sama beberapa account hosting lain dalam satu server yang sama, dan memakai services bersama-sama. Keuntungan shared hosting adalah harganya yang murah, namun kerugiannya adalah tingkat privasi, apabila servernya terkena hacking maka semua account hosting akan terkena dampak juga.

# Wordpress

WordPress adalah platform pembuatan website yang diciptakan oleh Matt Mullenweg dan Mike Little pada tahun 2003. Sejarah WordPress berawal dari ditutupnya software blogging bernama b2/cafeblog, Matt dan Mike sebagai pengguna b2/cafeblog, menginisiasi pembuatan software serupa. 

Di tahun 2004, kedua progammer itu berhasil merilis WordPress 1.0 dengan fungsi-fungsi dasar seperti yang dimiliki b2/cafeblog yang dimodifikasi. Sejak saat itulah perjalanan WordPress dimulai hingga saat ini menjadi CMS paling populer di seluruh dunia.

# Langkah-langkah

1. Sebelum melakukan memulai penginstallan dan konfigurasi pastikan, jika network yang digunakan adalah bridge adapter pada adapter 1 dan pada bagian adapter 2 gunakan host only.

[[https://1.bp.blogspot.com/-0TNA7yVcvIg/YSE7dusnI2I/AAAAAAAANn0/xCmZhDSwjpg21O58FqASSfRrZFF6RPgRgCLcBGAsYHQ/w640-h74/Screenshot_110.png]]

2. Jalankan VMnya kemudian pada bagian networknya jangan lupa konfigurasi sub-interface pada `enp0s8` yang ipnya nanti digunakan untuk DNS Server. Jangan lupa untuk merestart network dengan command `/etc/init.d/networking restart`
> allow-hotplug enp0s3_
<br>iface enp0s3 inet dhcp
<br>auto enp0s8:1
<br>iface enp0s8:1 inet static
<br>        address 20.20.20.1/24
<br>auto enp0s8:2
<br>iface enp0s8:2 inet static
<br>        address 20.20.20.2/24
<br>auto enp0s*:3
<br>iface enp0s8:3 inet static
<br>        address 20.20.20.3/24

[[https://1.bp.blogspot.com/-8laTqHudtq4/YSDKKh9O4NI/AAAAAAAANgM/9CSKY7EYyPM2JmCnk8beBtk-aq7YNdy3wCLcBGAsYHQ/w640-h314/Screenshot_1.png]]

3. Kemudian konfigurasi repositori debiannya di `/etc/apt/sources.list` lalu masukan reponya dan lakukan 'apt-get update'.

> deb http://repo.ugm.ac.id/debian/ stretch main contrib non-free
<br>deb http://repo.ugm.ac.id/debian/ stretch-updates main contrib non-free
<br>deb http://repo.ugm.ac.id/debian-security/ stretch/updates main contrib non-free

4. Jika sudah melakukan update kemudian lakukan penginstallan terhadap dnsutils, bind9, apache2.

> apt-get install dnsutils bind9 apache2 -y

5. Setelah melakukan penginstallan maka langkah selanjutnya masuk ke konfigurasi `/etc/bind/named.conf.local` selanjutnya lakukan konfigurasi untuk DNS Servernya.

> zone "internetpongo.net"{
<br>type master;
<br>file "/etc/bind/db.internetpongo";
<br>};
<br>zone "contektugasrafi.com"{
<br>type master;
<br>file "/etc/bind/db.contetugasrafi";
<br>};
<br>zone "dewapongo.ok"
<br>type master;
<br>file "/etc/bind/db.dewapongo";
<br>};
<br>zone "20.20.20.in-addr.arpa"{
<br>type master;
<br>file "/etc/bind/ip";
<br>};

[[https://1.bp.blogspot.com/-SsXGZeFl0Gw/YSDKQMZLoaI/AAAAAAAANhg/0qNt2wzbcK8aor98bncCR2s0Hp8lAVJFQCLcBGAsYHQ/w640-h230/Screenshot_2.png]]

6.Selanjutnya copy file db dari bind9nya disini yang digunakan adalah `db.local` dan `db.127`.

> cp db.local db.internetpongo
<br>cp db.local db.contektugasrafi
<br>cp db.local db.dewapongo
<br>cp db.127 db.ip

[[https://1.bp.blogspot.com/-8rhh8ELhcdE/YSDKcP1YApI/AAAAAAAANkQ/KFqvt86Iv7ge2_D8rNTNbN4EtsDrN4tCQCLcBGAsYHQ/w640-h90/Screenshot_6.png]]

7. Lakukan konfigurasi pada setiap db dari dns yang sudah dibuat tadi.

[[https://1.bp.blogspot.com/-B_lPnh5wXB0/YSDKfuTo3cI/AAAAAAAANk8/uaQImps_u7QzeJ8veLPldfL_bBTB9W_jACLcBGAsYHQ/w640-h246/Screenshot_7.png]]

[[https://1.bp.blogspot.com/-n_G5hhu5C4M/YSDKiJY2tzI/AAAAAAAANlo/vViU83SF0JkwCwpt4Cph3woKQR6NTl-oACLcBGAsYHQ/w640-h214/Screenshot_8.png]]

[[https://1.bp.blogspot.com/-r3pESsGXgKA/YSDKk7dn4qI/AAAAAAAANmU/hRQ_omXPoVYbElwnMeAykNTieGaQgPsHQCLcBGAsYHQ/w640-h190/Screenshot_9.png]]

[[https://1.bp.blogspot.com/-5ALRHdROnCw/YSDKKvsufuI/AAAAAAAANgQ/rA51w2xiiyYQRY8O6PoXkmVlcNVhLcHMwCLcBGAsYHQ/w640-h214/Screenshot_10.png]]

9. Selanjutnya lakukan konfigurasi pada `named.conf.options` kemudian pada forwarders dan pada dnssec-validation no;

[[https://1.bp.blogspot.com/-NXCPXq0x2No/YSDKjcvByaI/AAAAAAAANl8/Ds8NYAuswPoC2VTfeUWX6YNyuCzqTEcKgCLcBGAsYHQ/w640-h360/Screenshot_84.png]]

10. Jika konfigurasi DNS pada `/etc/bind` sudah selesai maka lakukan restart pada bind9nya.

> /etc/init.d/bind9 restart

11. Sebelum melakukan pengetesan, masuk terlebih dahulu ke `/etc/resolv.conf` kemudian masukan nameserver atau ip address dari setiap masing masing debian dan juga wab google.

[[https://1.bp.blogspot.com/-81AUwjkmpW4/YSDKObpgQ9I/AAAAAAAANhE/l5DEO3srqbwAx3r7QI9jgOgjLKwDAALngCLcBGAsYHQ/w640-h312/Screenshot_13.png]]

12. Kemudian lakukan `ping` ke setiap DNS yang ada.

[[https://1.bp.blogspot.com/-aT7lT3Q4FdE/YSDKPL3i-pI/AAAAAAAANhM/IHzvQUFzoI8RjpNGB5uY0R_scVedmxpwQCLcBGAsYHQ/w640-h436/Screenshot_15.png]]

apabila terjadi trouble ketika melakukan ping maka pada adapter 1 atau bridge adapter, klik `adnvanced` kemudian unceklis pada `cable connected`.

13. Selanjutnya lakukan uji coba menggunakan perintah `nslookup` pada setiap DNSnya.

[[https://1.bp.blogspot.com/-3LRd2HYYlig/YSDKPJep5HI/AAAAAAAANhQ/boo8nDfP7LIXSRdbz8lUkOdLpq583OeXgCLcBGAsYHQ/w640-h454/Screenshot_16.png]]

14. Lalu lakukan juga uji coba dengan command `dig` pada DNS yang sudah dibuat.

[[https://1.bp.blogspot.com/-jYA2jhizfa8/YSDKP4lZxKI/AAAAAAAANhc/fCnnLtitF-kBynoZ78c8NW_MM_iB8vK7QCLcBGAsYHQ/w640-h380/Screenshot_19.png]]

[[https://1.bp.blogspot.com/-lTHa8atNHBA/YSDKQsVOQ5I/AAAAAAAANhk/zXLsEINyq8shOE3Xz0MGPCTOldxhAhxSwCLcBGAsYHQ/w640-h398/Screenshot_20.png]]

[[https://1.bp.blogspot.com/-PfURCBMx-0I/YSDKQvxnFHI/AAAAAAAANho/MdncCrXMqEg-V3UbEk2w3EAAzJ8Zn-U2gCLcBGAsYHQ/w640-h404/Screenshot_21.png]]

15. Lakukan konfigurasi pada `/etc/apache/apache2.conf` lalu pada `<Directory /var/www/>` ubah menjadi `<Directory /home/>`.

[[https://1.bp.blogspot.com/-BLfYkALXxVE/YSDKRvcoQpI/AAAAAAAANhw/pMWFUAoDC04OqI5ehRt2lS-n1YoItQq9QCLcBGAsYHQ/w640-h444/Screenshot_23.png]]

16. Pindah ke directori `/etc/apache/sites-available` kemudian copy file `000-default.conf` dan ganti namanya untuk konfigurasi dari masing masing DNS.

> cp 000-default.conf interenetpongo.conf
<br> cp 000-default.conf contektugasrafi.conf
<br> cp 000-default.conf dewapongo.conf

[[https://1.bp.blogspot.com/-ZSl3M_2gcoc/YSDKRxG5acI/AAAAAAAANh4/pOvchC-eZyIzWWD1g6Wc_BlnsMQ1PgjjQCLcBGAsYHQ/w640-h48/Screenshot_25.png]]

17. Kemudian masuk ke konfigurasi yang sudah dicopy, Hapus tanda `#` pada bagian `Servername` kemudian tambahkan nama DNS yang digunakan dan DocumentRoot masukan `/home/namauser untuk dns`. 

[[https://1.bp.blogspot.com/-5fGHyQnuTr8/YSDKSUMbf-I/AAAAAAAANh8/jTPc57Jabfg4ILs1fAIPh8w3s_4phjb6QCLcBGAsYHQ/w640-h378/Screenshot_26.png]]

[[https://1.bp.blogspot.com/-dg1bEZpnKrY/YSDKdciHM-I/AAAAAAAANkg/g0TgyBNxDu4eCq4CsAH31TmBNPUgrQW6ACLcBGAsYHQ/w640-h268/Screenshot_63.png]]

[[https://1.bp.blogspot.com/-6ocmbxURpl4/YSDKi70K5DI/AAAAAAAANl0/5iOKwzT86wQ_75omxOEHvUHK-7PhR8spACLcBGAsYHQ/w640-h330/Screenshot_82.png]]

18. Disable terlebih dahulu site apache yang sedang menyala.

> a2dissite 000-default.conf

[[https://1.bp.blogspot.com/-0PjkTtwbF7o/YSDKTHrCzYI/AAAAAAAANiI/B6EXpGFfTxsNRtecveBPEVOl_diChINowCLcBGAsYHQ/w640-h78/Screenshot_29.png]]

19. Setelah menonaktifkan site apache2 kemudian nyala site yang sudah dibuat untuk DNS.

> a2ensite internetpongo.conf

> a2ensite contektugasrafi.conf

> a2enstie dewapongo.conf

[[https://1.bp.blogspot.com/-C12rkRBecYY/YSDKTvP1PSI/AAAAAAAANiQ/s73Qx2Egz1YEaHsty0676gDkidv5b2n1gCLcBGAsYHQ/w640-h226/Screenshot_30.png]]

20. Buat user baru tetapi user yang akan dibuat harus sesuai dengan konfigurasi DocumentRoot sebelumnya.

> adduser internetpongo

> adduser contektugasrafi

> adduser dewapongo

[[https://1.bp.blogspot.com/-JGQF3Rri71c/YSDKT5RHaZI/AAAAAAAANiU/qouGFFIKNRc9ih-P6uQ3BCOjTmGa1BopQCLcBGAsYHQ/w640-h334/Screenshot_31.png]]

21. Masuk ke directory `/var/www/html` kemudian copy `index.html` ke Directory root yang dikonfigurasi di `internetpongo.conf` , `contektugasrafi.conf` dan `dewapongo.conf`

> cp index.html /home/interentpongo/

> cp index.html /home/contektugasrafi/

> cp index.html /home/dewapongo/

[[https://1.bp.blogspot.com/-ks4jcAwjtSM/YSDKUi8fAeI/AAAAAAAANig/Gx5wrB1XJj4l_FGlvyDBTki23403g-SQQCLcBGAsYHQ/w640-h88/Screenshot_34.png]]

22. Masuk ke `index.html` kemudian ganti pada bagian `<title> </title> dan juga `<span> </span>`

[[https://1.bp.blogspot.com/-2t6oNAp7nvo/YSDKVNTwmJI/AAAAAAAANik/B6TLze2NlyQLilIeVHHqHa3hxEiZlMYJQCLcBGAsYHQ/w640-h348/Screenshot_35.png]]

[[https://1.bp.blogspot.com/-io-jATz5OQc/YSDKVSLHQmI/AAAAAAAANio/c4OzzJ5T3MI3tIhkm6fC63UANOjruGl8wCLcBGAsYHQ/w640-h372/Screenshot_36.png]]

23. Lakukan restart pada layanan apache2

> /etc/init.d/apache2 restart

[[https://1.bp.blogspot.com/-2C4mnMK7TBY/YSDKW7jJANI/AAAAAAAANjA/13dH47C4CSwOTnPZtnP1fHOLNr2BCE_VwCLcBGAsYHQ/w640-h48/Screenshot_41.png]]

24. Kemudian masuk ke konfigurasi `/etc/sysctl.conf` kemudian hapus tanda pagar pada `net.ipc4.ip_forward-1`.

[[https://1.bp.blogspot.com/-QjLXdbMasAk/YSDKXmKEBqI/AAAAAAAANjI/PJ9ve7fKIBIqT8I1B4Wmsvei3n7AQx9WACLcBGAsYHQ/w640-h390/Screenshot_43.png]]

25. Setelah itu coba cek lagi apakah konfigurasi `sysctl.conf` berhasil terubah atau tidak. jika angkanya adalah 1 maka konfigurasi berhasil terubah.

[[https://1.bp.blogspot.com/-pNGBcswLZQo/YSDKXmVbixI/AAAAAAAANjM/TTvsi2LEVbs3NgU8fjL7lClakbCuY_o4gCLcBGAsYHQ/w640-h58/Screenshot_44.png]]

26. Lakukan penginstallan `iptables-persistent`.

> apt-get install iptables-persistent

[[https://1.bp.blogspot.com/-NEN1Y5ClPvQ/YSDKX-obaJI/AAAAAAAANjQ/yVaHNQAFDbgbZwD1tTcd3q7jCN68RApvQCLcBGAsYHQ/w640-h24/Screenshot_45.png]]

27. Pada rules IPV4 dan IPV6 pilih yes saja.

[[https://1.bp.blogspot.com/-K4E3xV13bBY/YSDKYVT39PI/AAAAAAAANjY/mvmFcB4qnlsXd7NvJk6n1YY1tr2hHP7AACLcBGAsYHQ/w640-h158/Screenshot_47.png]]

[[https://1.bp.blogspot.com/-sLilreAw_G8/YSDKYjti60I/AAAAAAAANjc/QSph2nEW5o0UQQYnZPGS2HyomBrqRxXNwCLcBGAsYHQ/w640-h158/Screenshot_48.png]]

28. Kemudian Buat rules iptables pada `enp0s3`.

> ipstable -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE

[[https://1.bp.blogspot.com/-k-Qwzhm8Rlc/YSDKY1q90OI/AAAAAAAANjg/Hx6vnXmGsZQavOZFxbjs7jBDecTbKgTYwCLcBGAsYHQ/w640-h20/Screenshot_49.png]]

29. Kemudian simpan rule iptables yang baru dibuat.

> iptables-save >/etc/iptables/rules.v4

[[https://1.bp.blogspot.com/-Wu1H-WbHVcg/YSDKZbNYwmI/AAAAAAAANjo/oaCVdcIXSOEqm5jFZ_eg_etiD6pPXNSRACLcBGAsYHQ/w640-h26/Screenshot_50.png]]

30. Kemudian periksa apakah rules iptablesnya sudah bener terubah atau tidak. dilihat pada gambar dibawah, rule iptablesnya sudah berubah.

> iptables -t nat -L

[[https://1.bp.blogspot.com/-mLQqBWZ1nD8/YSDKZ11V2HI/AAAAAAAANjs/HlNXOF7QTaED91pBPCPzW8vXEeqdBrDHgCLcBGAsYHQ/w640-h270/Screenshot_51.png]]

31. Pada interface `host only` client ubah ipv4 menjadi static kemudian masukan ip address yang masih satu segment atau satu jaringan dengan interface `hostpnly` server.

31. Lakukan `ping` ke masing masing DNS yang sudah dibuat.

[[https://1.bp.blogspot.com/-GzJineSB1NU/YSDKakZ0aFI/AAAAAAAANj4/838Tu_Hx7oMCpwKsf6RerniMGDdsOPHDgCLcBGAsYHQ/w640-h278/Screenshot_54.png]]

[[https://1.bp.blogspot.com/-kXGnsF0PU9U/YSDKasaoTmI/AAAAAAAANj8/-x-VFK7evaoSnICGrN2Ni5uPN27mH8ZTACLcBGAsYHQ/w640-h264/Screenshot_55.png]]

[[https://1.bp.blogspot.com/-La5S0an1fAE/YSDKaw_hD1I/AAAAAAAANkA/BU010YnkshMF-PYKIxOIpeh_vzc38Se9wCLcBGAsYHQ/w640-h264/Screenshot_56.png]]

32. Buka aplikasi browser diclient kemudain masukan DNS Servernya. Jika konfigurasi berhasil maka akan muncul tampilan web dari apache.

[[https://1.bp.blogspot.com/-GUIzjDlDBJg/YSDKd3LtBYI/AAAAAAAANkk/1ATH3cFkCY8IxNoJ8Eyl0FRrEm2g195VACLcBGAsYHQ/w640-h380/Screenshot_64.png]]

[[https://1.bp.blogspot.com/-yVkL-cXQeKw/YSDKeOXPyMI/AAAAAAAANko/dT1qeBz6PCYpFkP8E-P2mTCFLWPGUA6WQCLcBGAsYHQ/w640-h380/Screenshot_65.png]]

[[https://1.bp.blogspot.com/-apEQN-BeTls/YSDKeNvO3bI/AAAAAAAANks/jkCXcQ6Cng09Vag9DwK_n0VmkksDI2pWgCLcBGAsYHQ/w640-h378/Screenshot_66.png]]

33. Kemudian lakukan penginstallan `mariadb-server` dan `mariadb-client`.

> apt-get install mariadb-server mariadb-client

[[https://1.bp.blogspot.com/-10so-rL3Rlc/YSDKeuY_syI/AAAAAAAANkw/AicQb6HOmKoJBZjqh4XdRjymfKXCgG6lwCLcBGAsYHQ/w640-h298/Screenshot_67.png]]

34. Lakukan secure installation pada `mysql`. Jika belom ada password tekan enter saja.

[[https://1.bp.blogspot.com/-AlpVF-N4WEU/YSDKfEaJZGI/AAAAAAAANk4/79_p-R8nXjgmi39ewXK_yEMplHV3j44dQCLcBGAsYHQ/w640-h250/Screenshot_69.png]]

35. Ketik Y untuk membuat user root baru kemudian masukan password untuk user root.

[[https://1.bp.blogspot.com/-jJbBS4PsB2I/YSDKfm7CLPI/AAAAAAAANlA/HKED6zgXcRUIlu9kiy5HeQNszTcIUAUrwCLcBGAsYHQ/w640-h178/Screenshot_70.png]]

36. Pilih opsi Y atau Yes saja sampai proses installasi selesai.

[[https://1.bp.blogspot.com/-VUBSP8z7qZ0/YSDKf6AumOI/AAAAAAAANlE/V8Tbg89I9YYFL9vvfPuvd-ryEWtTON9jwCLcBGAsYHQ/w640-h108/Screenshot_71.png]]

[[https://1.bp.blogspot.com/-WbcBt8_vLsQ/YSDKgb205zI/AAAAAAAANlI/yBtUbFyYsdo0-UP795WPzziOdltZMLqXgCLcBGAsYHQ/w640-h134/Screenshot_72.png]]

[[https://1.bp.blogspot.com/-V3hUn_mQFyM/YSDKgeSh10I/AAAAAAAANlM/ovJTWxMSj44JAN9IodI4rOTuFIBVgmrwgCLcBGAsYHQ/w640-h156/Screenshot_73.png]]

[[https://1.bp.blogspot.com/-nrB6fVSaxEM/YSDKgkQKY2I/AAAAAAAANlQ/XYUYo6ttb0Qwxqz6KzpI7GrVPj5FoQA1QCLcBGAsYHQ/w640-h92/Screenshot_74.png]]

37. kemudian masuk Directory `/home/user` Kemudian buat file `info.php` dengan perintah `nano`.

> <?php
<br>phpinfo()
<br>?>

38. Cek versi php pada setiap DNS yang dibuat dengan menambahkan `/info.php` ketika mencari nama DNS di browser client.

[[https://1.bp.blogspot.com/-GD7H85eWFoY/YSDKhyAL7_I/AAAAAAAANlk/DNJBSZ-kFZ0q1NxBxftubNw24KeB16nFgCLcBGAsYHQ/w640-h380/Screenshot_79.png]]

[[https://1.bp.blogspot.com/-_TdyZLRVc-Y/YSDKjjQwV2I/AAAAAAAANmA/mwRlP3Ba3t4KmyCF7qJqEwfcnkkBK5mggCLcBGAsYHQ/w640-h378/Screenshot_85.png]]

[[https://1.bp.blogspot.com/-fMPWi7nlxCM/YSDKj9xyBZI/AAAAAAAANmE/yih7udMuXXcXub8HeXYA-hLb2x14Pt38gCLcBGAsYHQ/w640-h378/Screenshot_86.png]]

39. Login ke mysql menggunakan user root kemudian masukan password yang sudah dibuat.

> mysql -u root -p

[[https://1.bp.blogspot.com/-fjy3JgFuyyI/YSDKkIbngPI/AAAAAAAANmI/dExc3MWfBmAZX7WHMSc_a488PE02vU7VgCLcBGAsYHQ/w640-h46/Screenshot_87.png]]

40. Kemudian buat database untuk wordpress yang akan di masukan pada DNS yang sudah dibuat.

> create database internetpongo_db

> create database contektugasrafi_db

> create database dewapongo_db

[[https://1.bp.blogspot.com/-PUS75bbsTk4/YSDKkv5PtqI/AAAAAAAANmQ/LQTBhpNbQNskew0SbbIbS5TqpNxMfbMVACLcBGAsYHQ/w640-h214/Screenshot_89.png]]

41. Kemudian lihat apakah databasenya.

> show database

[[https://1.bp.blogspot.com/-9B6wEXvrprs/YSDKlAl_cvI/AAAAAAAANmY/4r5a6AZUPVI9YqnO1cFRTeF-v3IBRv80QCLcBGAsYHQ/w640-h420/Screenshot_90.png]]

42. Buat user baru selain root kemudian jangan lupa masukan passwordnya juga.

> create user 'humsnenek'@'localhost' identified by 'cucunenek123';

[[https://1.bp.blogspot.com/-M1WbZJuQQsE/YSDKlfuBcXI/AAAAAAAANmc/-MA6I6dY_2kSsVUPfGdG33jLmJeOTRZRwCLcBGAsYHQ/w640-h52/Screenshot_91.png]]

43. Berikan hak akses ke database DNSnya ke user yang baru dibuat tadi.

> grant all on internetpongo_db.* to 'humsnenek'@'localhost' identified by 'cucunenek123';

> grant all on contektugasrafi_db* to 'humsnenek'@'localhost' identified by 'cucunenek123';

> grant all on dewapongo_db* to 'humsnenek'@'localhost' identified by 'cucunenek123';

[[https://1.bp.blogspot.com/-Bc_Ede63MhU/YSDKl2pDEEI/AAAAAAAANmk/8-xFs8hWvVQ9CguQSS_k4kuk3-G5UUkogCLcBGAsYHQ/w640-h206/Screenshot_93.png]]

44. Kemudian jangan lupa konfigurasi flush privileges.

> flush privileges

[[https://1.bp.blogspot.com/-5QbSh2rj0D8/YSDKmJBy9oI/AAAAAAAANmo/ZNqLDm6KGhMX9x6DjOE6_W8219kz6Ga8gCLcBGAsYHQ/w640-h96/Screenshot_94.png]]

45. Download tar dari wordpress pada directory `/tmp`.

> cd /tmp && https://wordpress.org/latest.tar

[[https://1.bp.blogspot.com/-4U2UDBe0pQ8/YSDKmhmFacI/AAAAAAAANmw/V-MenXt5Q00fXaYu2MLxmXIAEXxgho0igCLcBGAsYHQ/w640-h144/Screenshot_96.png]]

46. Ekstrak tar wordpress yang sudah didownload.

> tar -xvf latest.tar.gz

[[https://1.bp.blogspot.com/-2eokcv8kF1U/YSDKm0yPUYI/AAAAAAAANm0/8yROoFj2tIAVYOf0oT8I5hgxGCCXFbU5gCLcBGAsYHQ/w640-h38/Screenshot_97.png]]

47. Kemudian copy file wordpress yang sudah diekstract ke setiap user DNS.

> cp -R wordpress /home/internetpongo

> cp -R wordpress /home/contektugasrafi

> cp -R wordpress /home/dewapongo

[[https://1.bp.blogspot.com/-BzPohDeQrrs/YSDKnAqOdXI/AAAAAAAANm4/BS2e22jbTTYMgAZOLRM0GSfyLCpSwo6qQCLcBGAsYHQ/w640-h76/Screenshot_98.png]]

48. Kemudian ubah kepemilikan pada `www-data:www-data` disetiap directory user DNS.

> chown -R www-data:www-data /home/internetpongo/wordpress/

> chown -R www-data:www-data /home/contektugasrafi/wordpress/

> chown -R www-data:www-data /home/dewapongo/wordpress/

[[https://1.bp.blogspot.com/-9mLPBGP_8Hs/YSDKnkA8kXI/AAAAAAAANm8/tzYRJfcNK18O7934skLWKkrWuvHeJohoQCLcBGAsYHQ/w640-h68/Screenshot_99.png]]

49. Masuk ke browser client kemudian masukan DNS Servernya beserta `/wordpress/wp-admin` lalu pilih bahasa `English (United States).

[[https://1.bp.blogspot.com/-SkeG8nlpuLc/YSDKK41it7I/AAAAAAAANgU/p7XN73P6teAR9xGul_cZ-q_UwUFeKom8wCLcBGAsYHQ/w640-h378/Screenshot_100.png]]

50. Klik ayo pada bagian ini.

[[https://1.bp.blogspot.com/-mm8WyvqxCr0/YSDKL9m_V5I/AAAAAAAANgc/IoOpRAqdiSQGysXSJJ7dNr_y8gNwOQ7zQCLcBGAsYHQ/w640-h384/Screenshot_102.png]]

51. Kemudian masukan nama database yang digunakan, lalu user dari mysql yang sudah dibuat dan juga passwordnya.

[[https://1.bp.blogspot.com/-OxanCUjAObQ/YSDKMtBQt2I/AAAAAAAANgo/R-8tEPXMwc02lQhNagAylvO-cyCeXeHHgCLcBGAsYHQ/w640-h456/Screenshot_105.png]]

52. Masuk kan judul situs dan nama pengguna, jangan lupa untuk mengganti password yang kuat dan masukan emailnya.

[[https://1.bp.blogspot.com/-HP3nnRHQcR4/YSDKNAOzMlI/AAAAAAAANgw/ejy0_jxR_Ts3pOvtr3d-xaVPJJFicv57wCLcBGAsYHQ/w640-h512/Screenshot_107.png]]

53. Masukan nama pengguna dan password tadi.

[[https://1.bp.blogspot.com/-3m49hK8MGN8/YSDKNngz4qI/AAAAAAAANg0/qH3nXSd8KygO2CRB5QGuSw2udM6HAlPpQCLcBGAsYHQ/w640-h500/Screenshot_108.png]]

54. Maka begini lah tampilan dashboard dari wordpress.

[[https://1.bp.blogspot.com/-_rYqhDd9wF0/YSDKNu-Bf9I/AAAAAAAANg4/KktzWqVB1iQmPHVbkgQ0KqUd5m7E15r1QCLcBGAsYHQ/w640-h358/Screenshot_109.png]]