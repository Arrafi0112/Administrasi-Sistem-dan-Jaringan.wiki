[[https://1.bp.blogspot.com/-tDJJCSPk3QU/YS5Sb7ZdYhI/AAAAAAAANuQ/XNf0JEBXLlsjvEizs42VZQneEqOkcjvuwCLcBGAsYHQ/w640-h240/proxmox-logo-png-2.png]]

# Langkah - Langkah Konfigurasi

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

9. Buat terlebih dahulu container yang nantinya akan di konfigurasi DNS, Samba Server dan Ajenti di proxmox.

[[https://1.bp.blogspot.com/-NVXLyVsnv8I/YTJC9q0yIQI/AAAAAAAAN0I/mD5hkURi58kkYtWZZY9ESrr_Cc8Wh6A9QCLcBGAsYHQ/w640-h346/Screenshot_88.png]]

10. Kemudian masukan hostname dan password.

**Samba Server**

[[https://1.bp.blogspot.com/-mYSecaudYA0/YTJCo-q0duI/AAAAAAAANvE/5vwfPXJRJWQr6kh-r_qxU6OTxHvUQEYJgCLcBGAsYHQ/w640-h462/Screenshot_110.png]]

**Ajenti**

[[https://1.bp.blogspot.com/-49crGto4SFM/YTJCrsATwsI/AAAAAAAANvw/Nm0VNlhmhscw1E-KxM_kh1Tk9s3rqcvjgCLcBGAsYHQ/w640-h468/Screenshot_121.png]]

**DNS**

[[https://1.bp.blogspot.com/-nJ3elZ7Jkog/YTJCuYq0Z1I/AAAAAAAANwc/i5GPaNJYYsoFVN2EHX2LdGkHwn6HOVm2ACLcBGAsYHQ/w640-h466/Screenshot_131.png]]

11. Kemudian gunakan Template yang tadi sudah di download.

[[https://1.bp.blogspot.com/-JyyzKcXWm2M/YTJCuLzt2ZI/AAAAAAAANwY/p2d6dndW_j4Mmwa9QHPw-O0WYFWaih3_gCLcBGAsYHQ/w640-h468/Screenshot_132.png]]

12. Kemudian ubah ukuran `root disk` sesuai dengan yang dibutuhkan.

[[https://1.bp.blogspot.com/-fEfBVf3Ej1U/YTJC-SpY0SI/AAAAAAAAN0Y/QqnjwPbSmc4cH36Quk-O2EA_CVXE5y2ngCLcBGAsYHQ/w640-h468/Screenshot_91.png]]

13. gunakan corenya hanya 1 saja.

[[https://1.bp.blogspot.com/-FmPhYON09I4/YTJC-42GGQI/AAAAAAAAN0g/G3Wk6IQ64vwY5pL9n8rkQiH8lRT66D9MwCLcBGAsYHQ/w640-h464/Screenshot_93.png]]

14. gunakan spek dari memory dan swab sebesar 512 MB saja karena Proxmoxnya berbasis CLI.

[[https://1.bp.blogspot.com/-V5lmFZExxZc/YTJC_JeasuI/AAAAAAAAN0k/-H6GnBK-fIw7rjJ-wUiagMtBS-YXYp8YwCLcBGAsYHQ/w640-h464/Screenshot_94.png]]

15. Kemudian masukan IP Address untuk masing masing Container, harus berbeda IP Addressnya agar tidak nabrak.

**Samba Server**

[[https://1.bp.blogspot.com/-Z80Ve204eWk/YTJCqKR1vvI/AAAAAAAANvY/FhaXJF3KU6EOFBgC0xGYxOwWHFcNLB2GACLcBGAsYHQ/w640-h466/Screenshot_115.png]]

**Ajenti**

[[https://1.bp.blogspot.com/-CCQ48JhajEA/YTJCs_FsV_I/AAAAAAAANwE/xsXgfzkUbjgzMm7tNh5yjPUYptgFNQ6vACLcBGAsYHQ/w640-h470/Screenshot_126.png]]

**DNS**

[[https://1.bp.blogspot.com/-a_d_RFVklMs/YTJCvUom8HI/AAAAAAAANws/Yn3sc_LPcf4HYrREtTQgB8QlS3G0O4sHQCLcBGAsYHQ/w640-h470/Screenshot_136.png]]

16. Selanjutnya masukan DNS Domain dan DNS Server disetip Container yang sudah dibuat.

**Samba Server**

[[https://1.bp.blogspot.com/-t2nY9k5C44s/YTJCqo5bqYI/AAAAAAAANvg/ak3RSUVLKJIvSWPVcQnMSOi0aXohUAnCgCLcBGAsYHQ/w640-h462/Screenshot_117.png]]

**Ajenti**

[[https://1.bp.blogspot.com/-AWyoB74gCJA/YTJCtAe4udI/AAAAAAAANwI/DTbwztLiEtQKAgunwfxeOgEXBjPPai9SgCLcBGAsYHQ/w640-h468/Screenshot_127.png]]

**DNS**

[[https://1.bp.blogspot.com/-nYDz9xt94Uw/YTJCvyMsDHI/AAAAAAAANw0/E9yenCI3wXcYrg8QN4Q6uKHIy9AdBlOBACLcBGAsYHQ/w640-h466/Screenshot_137.png]]

17. Jika sudah dikonfigurasi klik finish untuk membuat CT.

**Samba Server**

[[https://1.bp.blogspot.com/-uiALv1kBMSI/YTJCq6r-wBI/AAAAAAAANvk/PrD_Sw8rvBcUfRHAoQCa1Wkj7bE3MTfaACLcBGAsYHQ/w640-h468/Screenshot_118.png]]

**Ajenti**

[[https://1.bp.blogspot.com/-Tw9N0lau374/YTJCtnSxfJI/AAAAAAAANwM/msTCzxKz6pUtVSBIFGXA6McDD6BWq1HgQCLcBGAsYHQ/w640-h462/Screenshot_128.png]]

**DNS**

[[https://1.bp.blogspot.com/-uJJwRJpyVVY/YTJCv9tpr5I/AAAAAAAANww/7JdMM40AelkEmpkaqUcyFrUrIMcytpxcwCLcBGAsYHQ/w640-h466/Screenshot_138.png]]

18 Tunggu proses selesai hingga ada tulisan `TASK OK`.

[[https://1.bp.blogspot.com/-XSXFGpjtI_8/YTJDAWxfgiI/AAAAAAAAN04/C2f6-ngINHQhtP5tPLkS6dhhVtZLYTEPQCLcBGAsYHQ/w640-h398/Screenshot_99.png]]

# Konfigurasi Samba Server

1. Start dan masuk ke console pada CT yang akan dikonfigurasi samba server.

[[https://1.bp.blogspot.com/-AMkwLdfYvXs/YTJCyEEs3cI/AAAAAAAANxY/HsfDXoFgsjE5Js7yGAizzTxcavc52dksQCLcBGAsYHQ/w640-h240/Screenshot_147.png]]

2. Masuk menggunakan User root.

[[https://1.bp.blogspot.com/-W_LOqdv221E/YTJCygh9O_I/AAAAAAAANxc/ZbOc9OrerUA5DL92XmetNKhlZ7lh4tBBwCLcBGAsYHQ/w640-h162/Screenshot_148.png]]

3. Lakukan update pada repositorynya.

> apt update

[[https://1.bp.blogspot.com/-U1MqF7aYXGM/YTJCy7p32BI/AAAAAAAANxg/9LQLyzv1VtMI4ZqrtrZcHgMGYfL8jBCwgCLcBGAsYHQ/w640-h62/Screenshot_149.png]]

4. Selanjutnya lakukan penginstallan samba server.

> apt-get install samba -y

[[https://1.bp.blogspot.com/-pUvc3OkXf78/YTJCy1jF59I/AAAAAAAANxk/lcm6cEVacWExIPSu2kEM8PPALg5-tgk3wCLcBGAsYHQ/w640-h216/Screenshot_150.png]]

5. Karena samba server memerlukan DHCP Server maka jika belum mengkonfigurasi DHCP Server maka klik `yes`.

[[https://1.bp.blogspot.com/-VL4O3J8wRW0/YTJCzbPgT1I/AAAAAAAANxo/NJ_dJGJUJ_QTnPhncpCG49CNB7G9ntEbgCLcBGAsYHQ/w640-h354/Screenshot_151.png]]

6. Buat directory untuk samba servernya pada `/home` kemudian jangan lupa konfigurasi permission `777`.

> cd /home

> mkdir sambaserver

> chmod 777 sambaserver

[[https://1.bp.blogspot.com/-8SQLPmIu56E/YTJCzQdAISI/AAAAAAAANxs/ozh5_EXe09ENIliDmUb0CkFbjCSq9pvIACLcBGAsYHQ/w640-h86/Screenshot_152.png]]

7. Lalu masuk ke konfigurasi samba di `/etc/samba/smb.conf`.

[[https://1.bp.blogspot.com/-L3CamCnO_0U/YTJCzpDvDNI/AAAAAAAANxw/rwJ1-0sdl4gp0nVSjWluFaQRa_OAhUTxgCLcBGAsYHQ/w640-h46/Screenshot_153.png]]

8. Kemudian tambahkan konfigurasi berikut.

> [sambaserver]
<br> path = /home/sambaserver
<br> security = user
<br> validuser = humsnenek
<br> browseable = yes
<br> writeable = yes
<br> guest ok = no
<br> read only = no

[[https://1.bp.blogspot.com/-1v74buWr4BQ/YTJCz07JhNI/AAAAAAAANx0/7tL75qeDSlc_vo8NogiR-NKxBf_zof6OQCLcBGAsYHQ/w640-h282/Screenshot_154.png]]

9. Kemudian tambahkan user menggunaka `useradd` dan juga password untuk user tersebut dengan `passwd`

[[https://1.bp.blogspot.com/-IxR5spTZmT0/YTJC0PaoNWI/AAAAAAAANx4/GvHP4AdDpC0syS3cBHRVFeqmAWB-u8KxQCLcBGAsYHQ/w640-h266/Screenshot_155.png]]

10. Kemudian uji coba dengan memasukan `wins+r` kemudian masukan `\\(ip address)`

[[https://1.bp.blogspot.com/-MqH1EXIIoiA/YTJC0dlkLVI/AAAAAAAANx8/fgg8FmjYlfwldB5olJj9ODbUyiRqPANzgCLcBGAsYHQ/w640-h482/Screenshot_156.png]]

# Konfigurasi Ajenti

1. Start dan masuk ke console pada CT yang akan dikonfigurasi ajenti.

[[https://1.bp.blogspot.com/-kU4gEujKZAA/YTJC07c02II/AAAAAAAANyA/7q_wTqWkPlsz6h1M0KKBLiXOW-412GIOACLcBGAsYHQ/w640-h348/Screenshot_157.png]]

2. Masuk menggunakan user root.

[[https://1.bp.blogspot.com/-A2UY7EXGRJU/YTJC098nkOI/AAAAAAAANyE/zgXNVT12NbQasqXtBXZqptM4aifshrH4wCLcBGAsYHQ/w640-h224/Screenshot_158.png]]

3. Kemudian lakukan update pada repositorynya.

> apt update

[[https://1.bp.blogspot.com/-1lgsRnU4_iA/YTJC1POM18I/AAAAAAAANyI/kpYtaGyroAwOqClspIzJaMpYCDmK9mswgCLcBGAsYHQ/w640-h66/Screenshot_159.png]]

4. sebelum menginstall ajenti install terlebih dahulu `apt-transport-https`.

[[https://1.bp.blogspot.com/-uVhKGV-1ohY/YTJC1vRgucI/AAAAAAAANyQ/yJ4QvTmcbXMauqJgHKkyH3b9J4VUUwq7QCLcBGAsYHQ/w640-h134/Screenshot_161.png]]

5. Install juga `GNUPG`.

[[https://1.bp.blogspot.com/-U5Syth5HUMg/YTJC2NZzQiI/AAAAAAAANyU/pNZuYkbGGgc9EahGxvWYbqf75-Jt_fezgCLcBGAsYHQ/w640-h172/Screenshot_162.png]]

6. Kemudian ambil kunci untuk repo ajentinya dengan perintah `wget`.

> wget http://repo.ajenti.org/debian/key -O- | apt-key add -

[[https://1.bp.blogspot.com/-oNJTSodOGPI/YTJC2LkLLEI/AAAAAAAANyY/Nfd0M6prd50280KnE37sYXjCzzFL3JpHQCLcBGAsYHQ/w640-h154/Screenshot_163.png]]

7. Masukan repo ajentinya ke `/etc/sources.list`.

> echo "deb http://repo.ajenti.org/debian main main debian"| tee -a /etc/apt/sources.list

[[https://1.bp.blogspot.com/-F3ZXcEAKAaY/YTJC2COvO3I/AAAAAAAANyc/ymf7KdvDM7ssvLMx95uz8o8BqYjvjSZ5gCLcBGAsYHQ/w640-h22/Screenshot_164.png]]

8. Lakukan update lagi pada reponya kemudian install ajentinya.

> apt update

[[https://1.bp.blogspot.com/-zjvfBZ5xjIA/YTJC29S7S7I/AAAAAAAANyg/yvrykyjxuycavXM5fIxbTwjZIXB6oioNwCLcBGAsYHQ/w640-h114/Screenshot_165.png]]

9. Jika tidak dapat menginstall ajentinya, maka terlebih dahulu menginstall tools `pyhton-pill`.

> apt-get install python python-support python-lxml python-gevent openssl python-gevent-socketio python-psutil python-reconfigure python-daemon python-passlib python-requests python-dbus apt-show-versions python-catcher python-exconsole python-ldap python-pil

[[https://1.bp.blogspot.com/-OSkmaUKeuUI/YTJC3M60okI/AAAAAAAANyk/oPDxwDP-GusqMY_cS3eChonyAiStzmEggCLcBGAsYHQ/w640-h156/Screenshot_166.png]]

10. Kemudian `wget` lagi dengan versi ajenti yang lain.

> http://realrepo.ajenti.org:8888/ng/debian/pool/main/a/ajenti/ajenti_1.2.23.13_all.deb

[[https://1.bp.blogspot.com/-pzSziZSXru8/YTJC3KFtXUI/AAAAAAAANyo/44BcoRprRYAO7vwNzASD4binbLnxXQPrgCLcBGAsYHQ/w640-h86/Screenshot_167.png]]

11. Lakukan konfigurasi `dpkg` pada `pyhton-imaging`, selanjutnya ada info kalau ajenti bisa diakses. 

> dpkg --ignore-depends=python-imaging -i ajenti_1.2.23.13_all.deb

[[https://1.bp.blogspot.com/-XqjbBQ9O3eA/YTJC3kDMm-I/AAAAAAAANys/9qwxGwwAo0c7mqyCB4OxrrqIsBiuzKtmgCLcBGAsYHQ/w640-h478/Screenshot_168.png]]

12. Buka browser pada OS client kemudian masukan IP dari Debiannya kemudian ada peringatan tentang resiko terhadap keamanan, ini klik advanced.

[[https://1.bp.blogspot.com/-4EjkJ284rVw/YTJC34C-PII/AAAAAAAANy0/qZaO4YKffik-pwZeF_LPeioX0Pyem5EFwCLcBGAsYHQ/w640-h382/Screenshot_169.png]]

13. Kemudian klik `processed to (ip address) (unsafe)`.

[[https://1.bp.blogspot.com/-9rdSomk7WWc/YTJC39_bd2I/AAAAAAAANyw/MBZttpAKnbwXRP1ekQf6suxc-TQmPIK7gCLcBGAsYHQ/w640-h218/Screenshot_170.png]] 

14. Lalu login menggunakan username `root` dan password `admin`. bisa dilihat jika ajenti berhasil di install.

[[https://1.bp.blogspot.com/-vLy-NOseqLc/YTJC4VQwdDI/AAAAAAAANy4/r4u-hjTqk1MnIwSoAF62JtqWHtMn_ufTACLcBGAsYHQ/w640-h554/Screenshot_171.png]]

* Konfiguras DNS 

1. Start dan masuk ke console pada CT yang akan dikonfigurasi DNS Sever.

[[https://1.bp.blogspot.com/-FQlja1SzjHw/YTJC4_qr9JI/AAAAAAAANzA/SMzBYEFpsCkEkWd1LhJfsTs-Pw9m3-UJwCLcBGAsYHQ/w640-h312/Screenshot_172.png]]

2. Masuk menggunakan user root.

[[https://1.bp.blogspot.com/-A2UY7EXGRJU/YTJC098nkOI/AAAAAAAANyE/zgXNVT12NbQasqXtBXZqptM4aifshrH4wCLcBGAsYHQ/w640-h224/Screenshot_158.png]]

3. Kemudian lakukan update pada repositorynya.

> apt update

[[https://1.bp.blogspot.com/-1lgsRnU4_iA/YTJC1POM18I/AAAAAAAANyI/kpYtaGyroAwOqClspIzJaMpYCDmK9mswgCLcBGAsYHQ/w640-h66/Screenshot_159.png]]

4. Lakukan penginstallan pada `bind9` `dnsutils` dan juga `net-tools`.

> apt-get install bind9 net-tools dnsutils

[[https://1.bp.blogspot.com/-l8QhIy5bJgA/YTJC5pQdtUI/AAAAAAAANzI/8XVEff02d0Y0oIci1Li-SpMKxgYIwaq5QCLcBGAsYHQ/w640-h242/Screenshot_175.png]]

5. Masuk ke directory `/etc/bind` lalu konfigurasi pada `named.conf.local`.

[[https://1.bp.blogspot.com/-5RGIwHh-WEM/YTJC5rN_0TI/AAAAAAAANzM/ZUQXrvAX96wIXctqDTr_VVcS9qnPd5uVACLcBGAsYHQ/w640-h68/Screenshot_176.png]]

6. Kemudian tambahkan DNS dan IP Address untuk dnsnya.

> zone "humsnenek.com"
<br>type master;
<br>file "/etc/bind/humsnenek";
<br>};
<br>zone "43.168.192.in-addr.arpa"{
<br>type master;
<br>file "/etc/bind/ip";
<br>};

[[https://1.bp.blogspot.com/-uJ_uB6sQdOQ/YTJC5-iuJ_I/AAAAAAAANzQ/m2aMdc1gMbkzmm7NwtAI1E7o66pG1oufgCLcBGAsYHQ/w640-h294/Screenshot_177.png]]

7. Copy file dari bind untuk dijadikan konfigurasi DNSnya.

> cp db.local humsnenek

> cp db.127 ip

[[https://1.bp.blogspot.com/-HBuHiaGLM6M/YTJC6WlClbI/AAAAAAAANzU/lKLH9CXTXrgc8jv44eTfM5QkCZ8bnTQ4QCLcBGAsYHQ/w640-h54/Screenshot_178.png]]

8. Lakukan konfigurasi seperti pada gambar dibawah pada kedua file yang sudah di copy tadi.

[[https://1.bp.blogspot.com/-9D4xA9m02vI/YTJC6cjTG3I/AAAAAAAANzY/TE5h-IHjQgAKMxQkVhsUp-SEJB6qn1_HgCLcBGAsYHQ/w640-h288/Screenshot_179.png]]

[[https://1.bp.blogspot.com/-f17bnHh2Y-A/YTJC6lgbTGI/AAAAAAAANzc/KlMHkwFllogxzOp0qf72TPlejoksLAc_QCLcBGAsYHQ/w640-h312/Screenshot_180.png]]

9. Masuk ke konfigurasi `named.conf.options` dan hapus `\` pada forwarder dan gunakan ip address `google.com` untuk forwardernya.

[[https://1.bp.blogspot.com/-4i1Wo0FzZoE/YTJC7KNhWuI/AAAAAAAANzg/fe_0AkLddGcgyu_4KjrWvlB-Uxv2kMKxACLcBGAsYHQ/w640-h266/Screenshot_181.png]]

10. Pada `/etc/`resolv.conf` tambahkan ip address untuk dnsnya.

[[https://1.bp.blogspot.com/-CDMl2Rpg17o/YTJC7RnoPxI/AAAAAAAANzk/WUnwc9lp7KsurvCxxhFituJR_UrsscKRACLcBGAsYHQ/w640-h148/Screenshot_182.png]]

11. Uji coba dns tadi yang sudah dibuat dengan perintah `nslookup`

[[https://1.bp.blogspot.com/-STxovLRDt5o/YTJC7SvCOUI/AAAAAAAANzo/64jkIgu1nO8uTaStdY2tQSrw1pM0AcLdACLcBGAsYHQ/w640-h164/Screenshot_183.png]]

12. Lalu ping pada ip address dnsnya.

[[https://1.bp.blogspot.com/-D42X7CUE_MY/YTJC7hm29PI/AAAAAAAANzs/JQ5m0PWXrMsnfJeXfkzQbh5hqZ5AXIqyQCLcBGAsYHQ/w640-h260/Screenshot_184.png]]

13. Selanjutnya uji lagi dengan perintah `dig` pada dnsnya

[[https://1.bp.blogspot.com/-LtzshXb9SiA/YTJC8GpXatI/AAAAAAAANzw/BQ0Xi0KIDHY4x3oJ3fwnyYSohQS5F64IACLcBGAsYHQ/w640-h216/Screenshot_185.png]]

14. Pada OS Client lakukan ping terhadap IP DNS dan pastikan jika Client sudah satu network dengan DNS.

[[https://1.bp.blogspot.com/-Dld4U1m5_dY/YTJC8B0OHgI/AAAAAAAANz0/t1EO3ObFss0m-66Kz_sYEyg9zLC3HMUAwCLcBGAsYHQ/w640-h190/Screenshot_186.png]]

Sekian Terimakasih