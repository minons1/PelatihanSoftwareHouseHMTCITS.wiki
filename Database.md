## Konsep Database
### Apa itu Database
**_Database_** adalah kumpulan informasi yang disimpan di dalam komputer secara sistematik sehingga dapat diperiksa menggunakan suatu program komputer untuk memperoleh informasi dari basis data tersebut. Perangkat lunak yang digunakan untuk mengelola dan memanggil kueri (_query_) basis data disebut sistem manajemen basis data (_database management system_, DBMS).

### Istilah pada Database
* **Entitas**<br>Sekumpulan obyek yang memiliki karakteristik yang sama dan bisa dibedakan dari yang lainnya. Obyek dapat berupa barang, orang, tempat atau suatu kejadian. Misal mahasiswa, dosen, mobil dan sebagainya.
* **Atribut**<br>Deskripsi data yang bisa mengidentifikasikan entitas. Misal atribut dari entitas mahasiswa adalah nama, NRP, alamat, e-mail dan sebagainya.
* **Field**<br>Lokasi penyimpanan untuk salah satu elemen data atribut.
* **Record**<br>Kumpulan dari field yang berhubungan satu sama lain.

Gambar yang membantu pemahaman istilah pada database<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/db1.png">

### File pada database
**File** adalah kumpulan record yang menggambarkan himpunan entitas. Sehingga database bisa didefinisikan sebagai kumpulan file yang memiliki hubungan tertentu diantara record pada file tersebut. 

### Konsep key pada Database
**Key** pada database adalah elemen record yang dipakai untuk menemukan record tersebut pada waktu akses. Konsep key merupakan konsep yang penting untuk dipahami agar bisa merancang database yang baik. Terdapat beberapa jenis key
* **Primary key**<br>Field yang mengidentifikasi sebuah record dan bersifat unik.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/db2.png">

* **Secondary key**<br>Field yang mengidentifikasikan sebuah record dan tidak bersifat unik.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/db3.png">

* **Candidate key**<br>Field yang bisa dipilih untuk dijadikan primary key.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/db4.png">

* **Composite key**<br>Primary key yang dibentuk dari beberapa field<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/db5.png">

* **Foreign key**<br>Field yang bukan key, tetapi adalah key pada file lain<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/db6.png">


### Database Management System (DBMS)
**Database Management System** atau yang biasa disebut sebagai **DBMS** adalah suatu sistem atau perangkat lunak yang dirancang untuk mengelola suatu basis data dan menjalankan operasi terhadap data yang diminta banyak pengguna. Contoh dari DBMS yang sering kita dengar adalah MySQL, Oracle, MsAccess dan sebagainya.<br>Pada pelatihan kali ini kita akan menggunakan DBMS MySQL dengan menggunakan aplikasi XAMPP. Cara Instalasi :
* [Windows](https://www.youtube.com/watch?v=N43oVPkrTg8)
* [Mac](https://www.youtube.com/watch?v=EK_AUTzV7OI)

Selain pada Windows dan Mac, XAMPP juga tersedia untuk linux yang tutorial instalasinya bisa kalian cari sendiri di internet.

 