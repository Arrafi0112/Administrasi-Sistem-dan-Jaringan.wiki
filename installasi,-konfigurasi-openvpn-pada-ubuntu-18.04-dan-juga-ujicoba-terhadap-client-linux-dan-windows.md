# Apa itu OpenVpn

OpenVPN adalah sistem jaringan pribadi virtual (VPN) yang menerapkan teknik untuk membuat koneksi point-to-point atau situs-ke-situs yang aman dalam konfigurasi yang dirutekan atau dijembatani dan fasilitas akses jarak jauh. Ini mengimplementasikan aplikasi klien dan server .

OpenVPN memungkinkan rekan - rekan untuk mengotentikasi satu sama lain menggunakan kunci rahasia , sertifikat , atau nama pengguna / kata sandi yang dibagikan sebelumnya . Ketika digunakan dalam konfigurasi multiclient-server, memungkinkan server untuk merilis sertifikat otentikasi untuk setiap klien, menggunakan tanda tangan dan otoritas sertifikat .

Ini menggunakan perpustakaan enkripsi OpenSSL secara ekstensif, serta protokol TLS , dan berisi banyak fitur keamanan dan kontrol. Ini menggunakan protokol keamanan khusus [11] yang menggunakan SSL/TLS untuk pertukaran kunci. Ia mampu melintasi penerjemah alamat jaringan (NAT) dan firewall.

# Konfigurasi 

1. jalankan virtual machine ubuntunya kemudian login menggunakan super user 'sudo su'.

![openvpn1](https://blogger.googleusercontent.com/img/a/AVvXsEhnA242kl0y5szNHu_lA1qdrOwJKy0djqTSraEfRC-g4rcaNIkWwFFa48jrRsGdDB7l5jefrDc2xbGpQWsuTyZheLL2iKM2pM1_apdc4pCymj9ioL7H-SNntOzEngqqAypa9zNqlqH5YxFtihf9qjhu0HmemT0fDAW6ABUuu16A3MVtzusiKCZK9s5dFw=w640-h458)

2. Chek ip address dari ubuntunya dengan 'ip a', catat ip pada enp0s3 karena ip tersebut yang akan digunakan untuk meremote dan juga sebagai konfigurasi dari VPN.

![openvpn2](https://blogger.googleusercontent.com/img/a/AVvXsEgoskbRjJ60cGWnDzbKS5JayykUNtMViC6yqgQOi_QfqCS39tqDlSRVEJevKI1xzYZ5eJs5OJTo9Ofd0KkMwq9t28ezSw2CgLXXe7nfyXCO_zuzTVVEF23Kpd2WBqm5Qo1chp2IDZ8EM79HJaQ-FJV9ceOBd4Dh2BZZvpcetxET9ak8fh3YXFzq-QO68Q=w640-h226)

3. Kemudian login lagi menggunakan super user 'sudo su'

![openvpn3](https://blogger.googleusercontent.com/img/a/AVvXsEg0CZsda_ytLWcame4BTaLkoRfShi_q7_PpugS5pQd7nrlzQlT0w5mKZFG8FoIhE8CG98ZBOzxHfG6zbK2ekfKo7r8_jTAeOO47KfFJxlexoSS_erzSEDp129q3VSZLsh-PxFxvn1I2C78n7NLUNK5tp72WMqZi4Gp061uj2KiYfpvjcycw0hrPH35aTQ=w640-h518)

4. Masuk ke dalam direktori repo: 'nano /etc/apt/sources.list', lalu tambahkan repo untuk ubuntu 18.04.

![openvpn4](https://blogger.googleusercontent.com/img/a/AVvXsEhTLjYB7nwmxU7-3g9z8VrXWaXoDZY4Q3t1ea1UfHj7zuPRnGawzPOUv6p5TFUGvTKnAuf9XPdhf3Pb8I1x1_tvWrwEgq6ceYXhrXg1LlxbKu2GR9kr_eV0SUmVNtJ_JWmoWxxq5r7JfhValMii7H4z_3QGoLypbYXet2xJPbkh4c9otUP9uKpKVCqviQ=w640-h360)

5. Setelah memasukan repo, lakukan update: 'apt-get update'.

![openvpn5](https://blogger.googleusercontent.com/img/a/AVvXsEj_j7IZQjAzdAUf_l2yommms7ic4SmK0DW2i_EF7miV40hdnrWKcmMWvju1dwwzwCpq02m8myBvd-D6ldcXkyn8MaUZRXp0oUHVXPfdgK6wpYT21JifBWFLpSfZAwZftHfcX2T9_iUYkY-l8DYCk-c6OsHgJs0GI_FrzCoa_7gGxvj3VjvksM9QcWwLKg=w640-h132)

6. Karena file openvpnnya berada di platform github maka install terlebih dahulu gitnya: apt-get install git.

![openvpn6](https://blogger.googleusercontent.com/img/a/AVvXsEjQ7i0kP8vU9_IsH2hmcuWGMKdqcbAQEEA81dGuznmbtqJiPxH-xmHfSlKkCHXFGzAiOPgTjIgQM7Uv2Tg8Pu8JBj5Ly9DyK-Q0CYE4E9x1tCNwlFvfmn4Pgf5uoqClR5ZhM2RUWsDrdKvJRVGe4VM35FuCeZua9RjI26fftCYsr5o9iqZ3e7Tj4RerKg=w640-h210)

7. Kemudian download file openvpnnya:'git clone https://github.com/Nyr/openvpn-install.git'

![openvpn7](https://blogger.googleusercontent.com/img/a/AVvXsEiry47gqPeTKfuAwWZtLFOdUXGfFxPcCEMlWQbddJp0goV2wWzCYYLZut0GbkUjpPAE9W1HJ-lwaV5FLyQ6cOz3HiS18aXX1z5QXQ0aQ79x0VfsIhYbO5GZ-XUav4mOmQ9WB01aBXAa25WdYGAi1ibm68b11I0JQZm1_ogXk3iI0K2Cv_W6pf36L9rXVQ=w640-h146)

8. Masuk ke direktori openvpn:'cd openvpn-install' lalu tambahkan permission execute pada file openvpn-install.sh; chmod +x openvpn-install.sh.

![openvpn8](https://blogger.googleusercontent.com/img/a/AVvXsEhgsCN56sYOancdXgARiUW7sPENdIJAitUc_UjxgoR3seq0L3ji29GHAPuP28thLCnJkotCwYJvCEsSuxfg9oFEBjqTNgBlc2G7ZJ049Z4nJ0GC9dVyZDKd2m7_3iHJkQ3gey2Bf2iqZcYntkzaLxoMkrNUxSTt2Ip4bhORvCp9HTj_knzGGylt0D2AAQ=w640-h74)

9. Lakukan penginstallan openvpn menggunakan bash:./openvpn-install.sh'.

![openvpn9](https://blogger.googleusercontent.com/img/a/AVvXsEjkDygPlcgo5nZcYlBriuIoMcFupJEmzW9L5IyjldXnNCnnS2y-NCGs3sYbL2ya3L6IDq2UN_bBqM4ZHuYAXx2_eAAstqrZvQmXOE8FrM5dyTM2ntle_sm78ND5m5Wra8d-trG4RiufgKEZ7cja-CfBUNzkKrF07mn2gIJyDBM0bDQzOJiE6ELHYRTwVQ=w640-h32)

10. Masukan IP Address dari enp0s3 pada Public IPv4 address / hostname, selanjutnya gunakan protokol udp dan port yang digunakan adalah 1194 atau bisa di enter saja untuk menggunakan konfigurasi default. Lalu pada DNS gunakan DNS Google dan tambahkan nama untuk client openvpnnya.

![openvpn10](https://blogger.googleusercontent.com/img/a/AVvXsEiqWDRMywkJlYzhwbO0pTdwEoSVyO7h-Y5J2e_Mr6kmk1SLmjX7zUXYEuGhLzuNFwKWAdy4ZwNzAJndwwFM1Kt7UDhaM5jD459jN2v-zrWlm4mqYsJtM1Cg84gE6y4Xyp39jf5MvmqGkzybOleeAv6owuksNsLUIzLUEQ3D-tSl--3I3x18QxTxKNeytw=w640-h392)

11. Nanti akan muncul pilihan Restart service during package upgrades without asking, pada bagian ini pilih yes saja.

![openvpn11](https://blogger.googleusercontent.com/img/a/AVvXsEjAXc39sXneHk1no4t3U5Q74MmETYf56eBwfIZmxorMO3xRNz9F7MqrP1-pO5qpoZsTMARtJl5sGPPWNnoEnIKSD4Ctd4XMHT-duhEQVG7vI7B8WkSQtUXPcUK21kKbBdnH0_VzARdgfyl9gQSAX8T6Oo79SETe_TrsvC0kbqscCj4aw9XMRpXHnvs1CA=w640-h172)

12. Masuk ke direktori root karena konfigurasi openvpn clientnya disimpan di direktori tersebut:'cd /root' kemudian copy konfigurasi client openvpnnya ke direktori /home/(user): 'cp pongo-clientvpn.ovpn /home/pongo'.

![openvpn12](https://blogger.googleusercontent.com/img/a/AVvXsEjqT1L58yrJ-bDoMvaWs1uQJmzNXFM34TWQA6vRkqz-jYuNXHIlsQUuMXBsMvIIwg7AY_-ayc4adVU54XzpWeF2pZq6Dm_xVUAnW1bhzhdMfwrDt0aLv66FGicEpSUQAhw6hMAtETpDUch2U2h54KWrsDo7xTzYxgG1k9otu_3YZHs0-EJQ6PZzreuhBA=w640-h58)

13. Buka aplikasi winscp kemudian gunakan protokol file SFTP lalu masukan ip address pada hostname dan jangan lupa masukan username dan password dari ubuntunya kemudian login.

![openvpn13](https://blogger.googleusercontent.com/img/a/AVvXsEijYWRNzZw5p63vr--aDFKmg9ZjC7Wi08eSX-sQn2cMuk1RL2K9MIjgnEYVxV3VZQs2UtuainVvMUfIl2ak9I58cqAhaNkj8L4bSVKdcx7usaJh1JmcIdaUN0fJqLvUoFpGBwjIVo6I81HOUympzOE4x4HEae9ghS10AwBzo8HGzeIl2mQfI3EqZtg6uQ=w640-h430)

14. Jika muncul peringatan dari winscpnya, klik yes saja.

![openvpn14](https://blogger.googleusercontent.com/img/a/AVvXsEjoBp23Q9FloLMQat3azuSp-waZj3pX6CdR9fVdGNbmUwSMAs8MY6Y_RIRnTk9dm8sLQq66q5CRuy4hm8Vr7WOlXRmq6mubya2K_zW7IpBlooKDd5LC-u-UY7fY4e7O8wz7O0wgSRPixFnrooFHRl4GFcufG1JvDzFEudiwJVTX4O_5dWIZKQ1EjDcbFQ=w640-h472)

15. setelah sudah terhubung kemudian cari file konfigurasi openvpn lalu drag menuju penyimpanan komputer fisik.

![openvpn15](https://blogger.googleusercontent.com/img/a/AVvXsEiADwZlyG4Li3sdpEMYZRCxp59hcu_wrjWKv_WU5NvgGcrmQZwaWmNlYEyuMs5w14DVemRDj4l76Ux9_fQAH-vm8I2FZXVoJUcykehzcwxIS7xubIomoKrXcqKe_88nYdMYQNKKZaMhbtveYz00lpAutMSEjK0tKR8a1ppj0ORqXytdk-zKMqzlH3zvgw=w640-h368)

16. Jalankan Virtual machine Linux Gui kemudian buka terminal dan login menggunakan super user.

![openvpn16](https://blogger.googleusercontent.com/img/a/AVvXsEgDjndHhmm6NM61KBzUb9EvwZrnyJgm6kKRA92nWRa8XSp1NlsNNmwmUDG3J7TxL58MibhyWjCUgpq8gPLkVs7ODQTCl9C_GfBDR_yOlmlcN3ypBLpylmTjJjRutVPiHnhw2ABJoQl_GVEft3FiHDqYhambBYpLWI7pWV3PzhAqRuo7abT413UUsITzSw=w640-h135)

17. Check terlebih dahulu enp0s3 atau bridge adapternya:'ip a'.

![openvpn17](https://blogger.googleusercontent.com/img/a/AVvXsEhqmM1xz6CiRjA6KrfctiVrhQQquKR3vKprBjwc48f58ixPPCm3FeBaeV9TWdIAQmc5js32LhgzSI4CdQNuhBxoebdQ7AfcbD67GCPuXxyCOsbYztgGhPelmP5Q_icuM0FNHDlGJ3biPXP-d_T7-0zw6AKq8PWk4fUvVRkxA4Ty6r3eAH_VT0pDQCwrHg=w640-h308)

18. Selanjutnya masuk ke direktori repositori di '/etc/apt/sources.list' lalu tambahkan repositori debian sesuai versinya.

![openvpn18](https://blogger.googleusercontent.com/img/a/AVvXsEhAYvRhp_KEZpAVmc5bmOqjr5k6r3BJ1bT2I42Lfe-2UxBWqbBtQxMYG26N_4AIhS2J3k8nFSg4TwyhSyiDoMF5oG-ykuGEh2R4d4vofHYObPB9_Oq6UH4e9-dXgDHu0mqhRGUg59ZHUn0GpfvS92pQAK3hh8-D6ZJ3vr8bVGJYfav2bWUklBAQfKLxsQ=w640-h192)

19. Lakukan update pada repositorinya:'apt-get update'

![openvpn19](https://blogger.googleusercontent.com/img/a/AVvXsEjYXOZRbk4NHOTmEWCBE9qXIv0P0F5AEL58jnRv8yobNPV6US7AMR-rMd5mh029i8enKTL5Swq-WnTPQT1Swk1u3e_9h2PbVXvsMF8TTICfJ7ZTuErnc2v17GPPd3V5_JpLw90azM_CCGzJGhKe7mLynNZRhSwbj2n8ZotzPn_0FRdrfOy_gEJSQOZd4w=w640-h98)

20. Setelah di update reponya lalu install openvpn melalui terminal:'apt-get install openvpn'

![openvpn20](https://blogger.googleusercontent.com/img/a/AVvXsEjIy5jAxDRzumrEXx8S43NAPpdKjwK09cZi_E6NDIwBpdO-P_p0dvamOoY5I5j_T0DwFq4w8TsXYcKmY5ziPFJndtoyWCcWm5nZmOw-wC4Fkgm7aFvHenR4St9hl8nYloNTmzk434NneWdm8auULiDU-VjIA94mPyRoRgqBSFP_wVwOarz-6teChV7hGg=w640-h250)

21. Jika dimintai untuk memasukan dvd debiannya, masukan terlebih dahulu lalu tekan enter.

![openvpn21](https://blogger.googleusercontent.com/img/a/AVvXsEjagW4jvOMBNV0z3BNfC5rP--lbah4iWwKeFdAQ11ufcHk8eGCDtrZTBm924ALmzMlJ4f3C4cM_YkLo8Y1ZtrsAKe1Bv7cz4gDF_O7XkxTJmR7_usDeCP35UdGje7QyIQBy9eJWDb3SUK0gLP1SOSHaoVRwXntzozxhAvtQiz3y-6vA39Zrdvj2Knh1aQ=w640-h44)

22. Buka lagi aplikasi winscpnya dan buat new session atau new site, kemudian masukan IP Address dari debian gui dan juga usernya.

![openvpn22](https://blogger.googleusercontent.com/img/a/AVvXsEg7l2nnW_gptFAZAJQ7brd036CHtxR51HP5RQCAAS80FJtoNk7BFBf8r0X5IDI0XPvAgmsKLyirKAFHWEnIFVxuUcYjHnKjiPjCLT9GJ7K9ZC6GoiuDw4P6ZVuvKYBTOvxNyMaW5jfymjn6ufNni_HIBzCxZhH9tAndFNkNTP1sEvVYda6PRqEER3cpsA=w640-h432)

23. Kemudian drag konfigurasi openvpn ke session debian gui.

![openvpn23](https://blogger.googleusercontent.com/img/a/AVvXsEg68_DV1hHDwXjPGuptJ62r-f6fJCqOW0bjqdMglUur40TVYz9YG5PcQQr8nSspXpX8IEXtHsm2d8tKT4jhxqVCjwmaj-ofzu0Ll9phi8FHN3Ie-hLVAZGSzjB5ig1qM6O_eYjgDSyATSqud2GP_NoDUSXl2fyzltNhkWHu7-2saQSPzFFUl0MFtgY2PQ=w640-h380)

24. Masuk ke File dari Debiannya kemudian cari konfigurasi openvpn yang sudah dipindahkan lalu copy file tersebut.

![openvpn24](https://blogger.googleusercontent.com/img/a/AVvXsEh2Z5JJx2vVQHYuHE9l9S1M6KqmkAV_G90uj816JwD00oPSrKn9WOftaXRkyUUpVR9qIIzC9uT4y1RrcWhbDTTziltofkmP5Ijou8wBaf6BcsOMTTSPX05jr2zxV2riVQDk6U6u34MWjMdaGr1TZGhQcqCf8D-xtrxPndD21cbYzAgOiAkv2a5sQ6SBEA=w640-h476)

25. Kemudian import konfigurasi openvpnnya dengan perintah:'openvpn --config '(copy filenames konfigurasi openvpnnya)'

![openvpn25](https://blogger.googleusercontent.com/img/a/AVvXsEgR45SIN9U2L-eyht0YpgbrcYgdeOOX9hGyYbv7drPP3aZilhj3YYAyGVamCDGXKrtfnq1dkWkPD93kzm-5HAGaRk_qJYhvgj0yQvBW47CJIQbpQ0QtBTZxsuA4_I5dGpDXi5C2ymxqZNHQ2d3dQxhW0Px0BvLEjBxd1CEK3zTFmEjtxojg_kL89GQGLQ=w640-h20)

26. Jika openvpn berhasil terkoneksi maka IP Address dari ubuntu berhasil didapatkan dan terdapat tulisan 'Initialization sequence completed'.

![openvpn26](https://blogger.googleusercontent.com/img/a/AVvXsEi1624Ux0FccswMVOljLNHncMqbz1aAbgCC5yV_WqGD8yTyclWclauJdEkqD-lTR3U0cZcRh6mIgv5pywZM0wzhXoUMBQWDcP7cJIYeT6pln81bMjinqoaxmL6fwaF0R9xPmPLfdeLfYKZBU4pKQDmxIjy2FDxEw4myqEqGNOn40pp5SFZERbnzmk9vrA=w640-h194)

27. Masuk ke windows client dan pastikan jika windows client sudah menginstall aplikasi openvpn, jika sudah klik tombol show hidden icons lalu pilih gambar monitor.

![openvpn27](https://blogger.googleusercontent.com/img/a/AVvXsEgRY20XAfXRpb-hGCQhEQKW1Tw8W1sY56Z0yxmcEwugyPN7GUj3-rm6gX-AoV6ygIqM8tshCyY-rBP63BeR1MdmmEJTHVD1ZscyKIhsFRMlPU7G8_c9YKiSNbwhxxdhngGD8N1KXGmchBQ5lzmNiBzwlAUW86h9T9WcdwMcwfBGidcpftN35YZtRthNCQ=w640-h364)

28. Klik kanan pada logo tersebut kemudian pilih import file.

![openvpn28](https://blogger.googleusercontent.com/img/a/AVvXsEiyCFyaaQpVHdRC5FFlr5FRsMRsdaJmxQeCQhgwKFbPxAs_g0PvMKNcJYPYn6LW_nLgSEmaVYs66ppL0Leuqmbc_uv9_8HnPPQUCHDkE4Unkye0xBILpWTqrUeG0L5OXO4XojqdonV7-oqq0cxDtkuy3CN-O-eDXQDbBKREe_mAMQbxcKgte6aL36z-TQ=w640-h502)

29. Selanjutnya cari konfigurasi openvpn lalu import konfigurasi tersebut.

![openvpn29](https://blogger.googleusercontent.com/img/a/AVvXsEhSXKkonW2deKOcZ1MLV47KCW8qwPUvkC8MUeMHVw8t0QJ84OlYX3TVdRngpQ8wk5OWv6kTL6m9PzETKov3PY04dBp92mvClb24ng3j7EP-1mbnqAKB8Hi4GoabAwGMwUT6mGscC0CR8htQ0G6hGafxE6gaEw1-jOqrC_aIXatsl3_OfeBH5HIrlrQAWA=w640-h478)

30. Buka lagi logo tadi kemudian pilih nama konfigurasi dari openvpnnya lalu klik connect.

![openvpn30](https://blogger.googleusercontent.com/img/a/AVvXsEjBfEDZfF8QXXQ8QwsBAamy15QMoXgxpvASyOZNUDkamBBe8Dd2DuIdJdkXT2yi98JX7dFZoQbuGxz2aJIUosCYVJG_la3MYyPOLWdMA6DuDIorVY8W6VJVDdXFAPo1myPVsgqBECftzIDjC3eBqiE0Vvy-gAUejsqwA-rXiisPPSM5_-cc4x9ANV0B3g=w640-h238)

31. Jika berhasil terkoneksi maka akan muncul pop out seperti gambar dibawah.

![openvpn31](https://blogger.googleusercontent.com/img/a/AVvXsEg1pvi5n2h3W5oPMVGmxNCLqxyOl2D8ANMlfOx-9n56BneUMnuAek4o4skyZbGHastC1XAHrmHKib_W6PqGExFI4LyVCNQRhePKrFDsj6esJFQw_e4RiJeudHmcNMmBDW3i-VUqSicYcgpfQD3JGzhs3ZBq_j1-bMQPDkThQj7eK_sArukMe2KrKuLkCQ=w640-h218)