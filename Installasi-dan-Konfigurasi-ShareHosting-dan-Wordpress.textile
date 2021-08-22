# Share Hosting

Shared hosting adalah layanan hosting dimana sebuah account hosting diletakan bersama-sama beberapa account hosting lain dalam satu server yang sama, dan memakai services bersama-sama. Keuntungan shared hosting adalah harganya yang murah, namun kerugiannya adalah tingkat privasi, apabila servernya terkena hacking maka semua account hosting akan terkena dampak juga.

# Wordpress

WordPress adalah platform pembuatan website yang diciptakan oleh Matt Mullenweg dan Mike Little pada tahun 2003. Sejarah WordPress berawal dari ditutupnya software blogging bernama b2/cafeblog, Matt dan Mike sebagai pengguna b2/cafeblog, menginisiasi pembuatan software serupa. 

Di tahun 2004, kedua progammer itu berhasil merilis WordPress 1.0 dengan fungsi-fungsi dasar seperti yang dimiliki b2/cafeblog yang dimodifikasi. Sejak saat itulah perjalanan WordPress dimulai hingga saat ini menjadi CMS paling populer di seluruh dunia.

# Langkah-langkah

1. Sebelum melakukan memulai penginstallan dan konfigurasi pastikan, jika network yang digunakan adalah bridge adapter pada adapter 1 dan pada bagian adapter 2 gunakan host only.

[[https://1.bp.blogspot.com/-0TNA7yVcvIg/YSE7dusnI2I/AAAAAAAANn0/xCmZhDSwjpg21O58FqASSfRrZFF6RPgRgCLcBGAsYHQ/w640-h74/Screenshot_110.png]]

2. Jalankan VMnya kemudian pada bagian networknya jangan lupa konfigurasi sub-interface pada `enp0s8` yang ipnya nanti digunakan untuk DNS Server. Jangan lupa untuk merestart network dengan command `/etc/init.d/networking restart`
> allow-hotplug enp0s3
iface enp0s3 inet dhcp
auto enp0s8:1
iface enp0s8:1 inet static
        address 20.20.20.1/24
auto enp0s8:2
iface enp0s8:2 inet static
        address 20.20.20.2/24
auto enp0s*:3
iface enp0s8:3 inet static
        address 20.20.20.3/24

[[https://1.bp.blogspot.com/-8laTqHudtq4/YSDKKh9O4NI/AAAAAAAANgM/9CSKY7EYyPM2JmCnk8beBtk-aq7YNdy3wCLcBGAsYHQ/w640-h314/Screenshot_1.png]]

3. Kemudian konfigurasi repositori debiannya di `/etc/apt/sources.list` lalu masukan reponya dan lakukan 'apt-get update'.

> deb http://repo.ugm.ac.id/debian/ stretch main contrib non-free
deb http://repo.ugm.ac.id/debian/ stretch-updates main contrib non-free
deb http://repo.ugm.ac.id/debian-security/ stretch/updates main contrib non-free

4. Jika sudah melakukan update kemudian lakukan penginstallan terhadap dnsutils, bind9, apache2.

> apt-get install dnsutils bind9 apache2 -y

5. Setelah melakukan penginstallan maka langkah selanjutnya masuk ke konfigurasi `/etc/bind/named.conf.local` selanjutnya lakukan konfigurasi untuk DNS Servernya.

> zone "internetpongo.net"{
type master;
file "/etc/bind/db.internetpongo";
};
zone "contektugasrafi.com"{
type master;
file "/etc/bind/db.contetugasrafi";
};
zone "dewapongo.ok"
type master;
file "/etc/bind/db.dewapongo";
};
zone "20.20.20.in-addr.arpa"{
type master;
file "/etc/bind/ip";
};

[[https://1.bp.blogspot.com/-SsXGZeFl0Gw/YSDKQMZLoaI/AAAAAAAANhg/0qNt2wzbcK8aor98bncCR2s0Hp8lAVJFQCLcBGAsYHQ/w640-h230/Screenshot_2.png]]

6.Selanjutnya copy file db dari bind9nya disini yang digunakan adalah `db.local` dan `db.127`.

> cp db.local db.internetpongo
cp db.local db.contektugasrafi
cp db.local db.dewapongo
cp db.127 db.ip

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