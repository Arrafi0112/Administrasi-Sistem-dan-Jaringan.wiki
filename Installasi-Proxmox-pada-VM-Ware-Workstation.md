[[https://1.bp.blogspot.com/-tDJJCSPk3QU/YS5Sb7ZdYhI/AAAAAAAANuQ/XNf0JEBXLlsjvEizs42VZQneEqOkcjvuwCLcBGAsYHQ/w640-h240/proxmox-logo-png-2.png]]

# Proxmox

Proxmox VE adalah distribusi sistem operasi Linux dari Debian yang memfokuskan penggunaannya sebagai server platform virtualisasidengan antarmuka manajemen melalui web. Proxmox mendukung virtualisasi dengan Qemu-kvm yang berperan sebagai proses dari modul kernel Linux dan OpenVZ sebagai container. Sehingga memungkinkan beberapa instansi komputer logikal berada di satu komputer fisik.

## Kelebihan Proxmox

Proxmox ini memiliki banyak kelebihan, antara lain :
* Open source, sehingga free untuk digunakan oleh siapapun.
* Mudah dalam instalasi dan konfigurasi.
* Mendukung platform virtualisasi berbasis KVM dan OpenVZ.
* Mendukung berbagai format hardisk virtual.
* Minimalis dan power full dalam pemakaian memory karena hanya butuh sedikit memory untuk menjalankan virtual server.
* Mendukung auto backup sesuai schedule yang ditentukan baik ke internal storage maupun external storage.
* Dapat digunakan untuk Cluster dan High Avaliablity Server.
* Mendukung banyak model storage : LVM, iSCSI, Local Directory maupun NFS.
* Sudah mendukung Live Migration.

# Proses installasi

1. Masuk ke aplikasi VM Ware Workstationnya kemudian pilih `Create a New Virtual Machine` untuk membuat VM baru.

[[https://1.bp.blogspot.com/-rXjIonMEwU8/YSy5UZMOH9I/AAAAAAAANok/PlfDupgRRHws1U1CvImWMeOqniZOVc73QCLcBGAsYHQ/w640-h380/Screenshot_1.png]]

2. Pilih konfigurasi `Custom (Advanced)` karena menginstall Proxmox harus ada beberapa konfigurasi sebelum menginstall.

[[https://1.bp.blogspot.com/-ZMcAFHqmJgo/YSy5XR0LotI/AAAAAAAANpM/5VNab7lANDMalA6QtAF44ION_HhLsV3kgCLcBGAsYHQ/w636-h640/Screenshot_2.png]]

3. Untuk Hardwarenya gunakan Versi VM Ware yang terbarunya.

[[https://1.bp.blogspot.com/-n2v-6yCIL40/YSy5aGzDtlI/AAAAAAAANp4/nCVuQ4MmxJotlLiwTbMJbb7olx5ZOlfpgCLcBGAsYHQ/w640-h640/Screenshot_3.png]]

4. Di step ini pilih `installer Disk Image File (iso)` kemudian klik browse untuk mencari file iso dari Proxmox

[[https://1.bp.blogspot.com/-vNlDnEjVr6A/YSy5c_qJDyI/AAAAAAAANqk/-hBkx-PFCvE_49naP0KPXVk0juVTTTCDACLcBGAsYHQ/w636-h640/Screenshot_4.png]]

5. Kemudian cari file isonya lalu klik dan open.

[[https://1.bp.blogspot.com/-T506-wRU0cg/YSzYDYAvpDI/AAAAAAAANuI/i_PC4NXy7lAx2WoBrUs3DmC-2xQ8-wG1QCLcBGAsYHQ/w640-h482/Screenshot_5.png]]

6. Jika sudah masuk klik next.

[[https://1.bp.blogspot.com/-RsLi5icJUy4/YSy5ixPO-fI/AAAAAAAANr8/adoSQkFndYoyHVl7EokKfKpSmz1uk02kACLcBGAsYHQ/w630-h640/Screenshot_6.png]]

7. Proxmox merupakan distribusi dari Linux maka dari itu Sistem Operasinya pilih `linux` dan gunakan vesi `debian 10` karena reponya akan menggunakan `debian bullseye`.

[[https://1.bp.blogspot.com/-AZuDe_Y6IRs/YSy5llCIwLI/AAAAAAAANso/sa9bzlE6YJorlQJTAVmnA1ruDQfyOFZEQCLcBGAsYHQ/w638-h640/Screenshot_7.png]]

8. Beri nama untuk VM Proxmoxnya lalu jangan lupa masukan location dari VM Proxmox.

[[https://1.bp.blogspot.com/-7H31vS2UfHY/YSy5ofri8dI/AAAAAAAANtU/bJq65agcQ9YjnilPRbS_NG-rKvKTRDxTgCLcBGAsYHQ/w632-h640/Screenshot_8.png]]

9. Di langkah gunakan processor dan core processornya 1 saja.

[[https://1.bp.blogspot.com/-CUG_8HOtlNA/YSy5UfEomCI/AAAAAAAANoo/OgmXv49gh_ATAzn4g5141qhtxSKkbZRYACLcBGAsYHQ/w638-h640/Screenshot_10.png]]

10. Masukan Jumlah Memory `RAM` yang ingin digunakan.

[[https://1.bp.blogspot.com/-xcYRLhKlJIE/YSy5URjf3EI/AAAAAAAANog/GnzOoDTlBnEXGipsUMc04uQPweK8L4FzgCLcBGAsYHQ/w634-h640/Screenshot_11.png]]

11. Kemudian gunakan adapter `bridge networking`.

[[https://1.bp.blogspot.com/-Z04oMhTyXbk/YSy5VYQp4QI/AAAAAAAANos/vZ4rG2kuUvAViYXi6q1RF8RPCJwkZJqLgCLcBGAsYHQ/w638-h640/Screenshot_12.png]]

12. Pilih `LSI Logic` sebagai I/O Tipe controller.

[[https://1.bp.blogspot.com/-lOHsf1KGF8k/YSy5VzxATlI/AAAAAAAANow/wrBNUbuwBdw7KthNe1n_Rbciw3JKUx5hACLcBGAsYHQ/w640-h638/Screenshot_13.png]]

13. Kemudian untuk Virtual Disknya adalah `SCSI`.

[[https://1.bp.blogspot.com/-A2KFYq5-Tqg/YSy5V2ecJXI/AAAAAAAANo0/73vdr7jM2DoPNF36M8gDwj7NNXKoXOHNwCLcBGAsYHQ/w634-h640/Screenshot_14.png]]

14. Pilih untuk membuat virtual disk baru.

[[https://1.bp.blogspot.com/-NnJ3Ab5pfYw/YSy5WFPO-fI/AAAAAAAANo4/NrGA3igJ0Zw4ZMOdmqJ9UHe1Rm-SjdbbwCLcBGAsYHQ/w632-h640/Screenshot_15.png]]

15. Pilih `split virtual disk into multiple files` dan masukan maximum ukuran dari file.

[[https://1.bp.blogspot.com/-t54Q0kjKEeQ/YSy5Wl0TOFI/AAAAAAAANo8/94CNFEZl5Iog-wqC14j4an0dZCxdtnGxACLcBGAsYHQ/w640-h636/Screenshot_16.png]]

16. Beri nama untuk Virtual Disknya.

[[https://1.bp.blogspot.com/-qhzV6o2xSCg/YSy5WrrZRjI/AAAAAAAANpA/ksCY21ewqiQatcXYgsEIfOWakLoFUufsgCLcBGAsYHQ/w636-h640/Screenshot_17.png]]

17. Pada bagian ini klik `Finish`.

[[https://1.bp.blogspot.com/-ozOgAydbL54/YSy5W0mAqVI/AAAAAAAANpE/Xl2pPflZwdEue0xejbit437FHs12ruXIACLcBGAsYHQ/w640-h640/Screenshot_18.png]]

18. Jika sudah disetting, klik processor untuk mengatur lagi settingan dari virtualization engine.

[[https://1.bp.blogspot.com/-A1qB46a70n8/YSy5XMdL4aI/AAAAAAAANpI/E9pq-2pTXuk9Mg21hzUjK6QHLzc4QSHIwCLcBGAsYHQ/w478-h640/Screenshot_19.png]]

19. Lalu aktikan fitur `Virtualize Intel VT-x/EPT or AMD-V/RVI`.

[[https://1.bp.blogspot.com/-r5839x_0Fc8/YSy5XnmeE3I/AAAAAAAANpQ/sFqAfw66ILEeBqPj1VmuSQszhKWbq08-gCLcBGAsYHQ/w640-h236/Screenshot_20.png]]

20. Kemudian start VM yang sudah dibuat.

[[https://1.bp.blogspot.com/-CwJYOkpuqUA/YSy5X4WsO1I/AAAAAAAANpU/rCF_-lKbatwxzg5D3_CS1hMppW1mCEwvwCLcBGAsYHQ/w640-h400/Screenshot_21.png]]

21. Jika sudah masuk ke tampilan awal ketika penginstallan pilih `Install Proxmox VE`.

[[https://1.bp.blogspot.com/-mtqq-bQR6ZI/YSy5YOIvABI/AAAAAAAANpY/4S4dOW0lVWgYc4_xPZcDBBC7d626tN0xwCLcBGAsYHQ/w640-h400/Screenshot_22.png]]

22. Pada `EULA` scroll terlebih dahulu hingga bagian paling bawah kemudian klik agree.

[[https://1.bp.blogspot.com/-qoN5F7VO4n4/YSy5YSw074I/AAAAAAAANpc/15l3vRBB1HAsX_evQYYOtee7oD1gmWB9wCLcBGAsYHQ/w640-h376/Screenshot_23.png]]

23. Kemudian gunakan harddisk yang sudah dikonfigurasi sebelum melakukan penginstallan lalu klik ok.

[[https://1.bp.blogspot.com/-YY_GLY_QftI/YSy5YmuSzLI/AAAAAAAANpg/xd6OnruVXdgougHJgslwbZJcDVAw07G7ACLcBGAsYHQ/w640-h378/Screenshot_24.png]]

24. Untuk Country pilih indonesia dan pada Time Zone sesuai kan lokasi anda berada.

[[https://1.bp.blogspot.com/-veBexzlFWIk/YSy5YzZ8MfI/AAAAAAAANpk/R2lTHSIQEGkVegZb3pvw2RperdHr69MqwCLcBGAsYHQ/w640-h378/Screenshot_25.png]]

25. Masukan password dan email yang nantinya password ini digunakan untuk login pada user root.

[[https://1.bp.blogspot.com/-qdWHRU3BlGg/YSy5ZKh40CI/AAAAAAAANpo/HsMqRBrNoAs8C9lOeWmqrIGH3SBV1SaUQCLcBGAsYHQ/w640-h380/Screenshot_26.png]]

26. Masukan Hostname untuk Proxmoxnya dan pada IP Address harus sesuai kan dengan jaringan yang digunakan apabila tidak sama maka tidak dapat melakukan login pada browser proxmoxnya.

[[https://1.bp.blogspot.com/-cUc0gQQUV9Q/YSy5ZT-OwCI/AAAAAAAANps/R3TEhJTsxWMyqQXcSJdeioLzEkK04yNrwCLcBGAsYHQ/w640-h378/Screenshot_27.png]]

27. Cek lagi pada konfigurasinya sebelum penginstallan apabila ada yang berbeda maka lakukan perubahan sebelum penginstallan.

[[https://1.bp.blogspot.com/-USBXh4aBd7I/YSy5ZoHDSxI/AAAAAAAANpw/jmngSalh9NsL_5XOrgMcCytz46jhGCA_ACLcBGAsYHQ/w640-h378/Screenshot_28.png]]

28. Tunggu proses installasi hingga selesai dan jika sudah selesai vmnya akan secara otomatis melakukan reboot.

[[https://1.bp.blogspot.com/-jZKyijSNm_o/YSy5Z1fKTNI/AAAAAAAANp0/QQt5qr1lgOg1XeNYfkYjO3pVBNKjELwagCLcBGAsYHQ/w640-h376/Screenshot_29.png]]

29. Ini lah tampilan dari proxmox yang sudah diinstall.

[[https://1.bp.blogspot.com/-UuBfKU2inLY/YSy5bQwyG_I/AAAAAAAANqM/kszmRVA5MaQkHs-JTJUMfPIgzee8Jn0EACLcBGAsYHQ/w640-h378/Screenshot_34.png]]

Sekian terima kasih.