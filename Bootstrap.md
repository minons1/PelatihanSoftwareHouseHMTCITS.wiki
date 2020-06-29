## Belajar Menggunakan Bootstrap
### Perkenalan Bootstrap
Bootstrap adalah framework(kerangka kerja) front-end yang digunakan untuk memudahkan proses pembangunan web yang bertujuan untuk membuat halaman web yang responsive. Website yang responsif adalah website yang bisa menyesuaikan tampilannya agar terlihat bagus untuk berbagai ukuran device mulai tampilan kecil di smartphone hingga tampilan besar di desktop.
### Cara menggunakan Bootstrap
Ada dua cara untuk dapat menggunakan bootstrap pada website yang kita buat
1. **Menggunakan CDN**<br>Cara pertama ini memungkinkan kita untuk menggunakan bootstrap tanpa mengunduh file yang diperlukan untuk menggunakan bootstrap. CDN harus dituliskan pada halaman HTML agar dapat menggunakan Bootstrap.
```
<!-- CSS only -->
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

<!-- JS, Popper.js, and jQuery -->
<script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
```
2. **Mendowload file Bootstrap**<br>Cara ini mengharuskan kita untuk mendownload file bootstrap dari [getbootstrap.com](https://getbootstrap.com/). Setelah mendownload file bootstrap kita tetap harus mengincludekan file yang sudah didowload kedalam halaman HTML kita seperti mengincludekan file CSS dan JavaScript eksternal.
### Upgrade ke Bootstrap
Dulu sewaktu kita menggunakan CSS untuk membuat tampilan website kita lebih menarik, kita mendefinisikan sendiri masing masing style dari elemen pada halaman website kita. Sekaragn dengan menggunakan Bootstrap semua jadi lebih mudah karena kita dapat menggunakan langsung style yang sudah disediakan oleh Bootstrap dengan menginclude-kan style yang kita inginkan pada atribut class di tiap elemen. Contoh
```
<div class="container bg-dark text-white">INI CONTAINER</div>      // menggunakan container, background hitam dan text putih
```
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/boot1.png">

### Bekerja dengan Bootstrap
* **Container**<br>Container digunakan sebagai wadah untuk elemen yang ingin dimasukkan. Pada Bootstrap ada dua macam container yaitu `container` dan `container-fluid`. Perbedaannya hanya terletak pada lebar dari `container-fluid` selalu mengikuti lebar layar sedangkan `container` tidak.
```
<div class="container bg-dark text-white">INI CONTAINER</div>
<div class="container-fluid bg-primary">INI CONTAINER FLUID</div>
```
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/boot2.png">

* **Grid**
* **Colors**
* **Table**
* **Button**
* **Navbar**
* **Jumbotron**
* **Images**
* **Cards**

Selain yang telah dijelaskan pada modul kali ini masih banyak lagi yang bisa dilakukan oleh bootstrap seperti membuat form, Carousel dan banyak lagi yang bisa kalian eksplor di [W3school](https://www.w3schools.com/bootstrap4/default.asp) atau [Docs](https://getbootstrap.com/docs/4.5/getting-started/introduction/) pada halaman resmi Bootstrap.
