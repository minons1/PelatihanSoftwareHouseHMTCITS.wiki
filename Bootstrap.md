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

* **Grid**<br>Pada Bootstrap kita bisa menggunakan grid system yang dibuat dari flexbox. Grid pada Bootstrap support hingga 12 kolom. Jumlah pada grid yang didefinisikan harus berjumlah 12 jika kurang maka tidak akan memenuhi layar dari halaman website. 
```
<div class="row">
    <div class="col-sm-4 text-center bg-success">GRID</div>
    <div class="col-sm-2 text-center">GRID</div>
    <div class="col-sm-6 text-center bg-danger">GRID</div>
</div>
```
Pada contoh diatas kita membuat 3 grid dengan ukuran 4,2 dan 6 bisa dilihat perbedaan ukuran pada gambar dibawah<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/boot3.png">

* **Colors**<br>Bootstrap memiliki pendefinisian warna berdasar makna. Seperti merah untuk gagal, hijau untuk berhasil, kuning untuk peringatan dan lain sebagainya. Colors bisa digunakan untuk berbagai macam kebutuhan seperti text ,background, table, button dan lain lain.
```
<p class="text-muted">muted.</p>
<p class="text-primary">important</p>
<p class="text-success">success</p>
<p class="text-info">information</p>
<p class="text-warning">warning</p>
<p class="text-danger">danger</p>
<p class="text-secondary">secondary</p>
<p class="text-dark">dark</p>
<p class="text-body">body</p>
<p class="text-light bg-warning">light (background warning)</p>
<p class="text-white bg-dark">white (background dark)</p>
```
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/boot4.png">

* **Table**<br>Bootstrap mempermudah kita untuk membuat tabel yang responsif dan design yang bagus. Untuk menggunakan tabel yang disediakan oleh Bootstrap maka kita harus menggunakan class `table` pada tabel yang kita buat. Ada beberapa opsi yang bisa dipilih seperti `table-hover` untuk memberi efek hover, `table-striped` untuk memberi efek strip, `table-dark` untuk memberikan warna dark dan banyak lagi yang bisa kalian eksplor lebih lanjut. Penggunaan class untuk tabel bisa digabung untuk membuat gabungan beberapa efek berbeda.
```
<table class="table table-striped">
    <thead>
        <tr class="table-danger">
            <th>Nomor</th>
            <th>Nama</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>Ani</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Budi</td>
        </tr>
    </tbody>
</table>
```
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/boot5.png">

* **Navbar**<br>Dengan Bootstrap kita bisa membuat navbar yang responsif. Navbar pada Bootstrap digunakan dengan menambahkan `navbar` dan agar bisa responsif ditambahkan `navbar-expand-sm|md|lg|xl`. Pada navbar bootstrap elemen lain yang ingin ditambahkan juga memungkinkan dimasukkan dalam navbar seperti form link dan lain sebagainya. Beikut contoh navbar sederhana menggunakan Bootstrap.
```
<nav class="navbar navbar-expand-sm bg-light">
    <ul class="navbar-nav">
        <li class="nav-item">
        <a class="nav-link" href="#">Home</a>
        </li>
        <li class="nav-item">
        <a class="nav-link" href="#">Away</a>
        </li>
    </ul>
</nav>
```
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/boot6.png">

* **Jumbotron**<br>Jumbotron digunakan untuk menarik perhatian pengunjung website kita. Bootstrap mendukung pembuatan jumotron pada halaman website kita. Cara menggunakannya yaitu dengan menambahkan class `jumbotron`. Didalam jumbotron kita bisa memasukkan hampir semua elemen HTML dan Bootstrap yang kita inginkan. Untuk membuat isi jumbotron memiliki lebar yang sama dengan lebar device kita bisa menambahkan `jumbotron-fluid`.
```
<div class="jumbotron jumbotron-fluid">
    <div class="container">
        <h1>Contoh Jumbotron</h1>      
        <p>Jumbotron adalah yang sedang kalian lihat</p>
    </div>
</div>
```
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/boot7.png">

* **Cards**<br>Pada Bootstrap Card adalah sebuah kotak dengan padding disekitarnya. Biasa digunakan untuk membuat paket informasi yang bisa berisi gambar tulisan button dan lain sebagainya. Elemen HTML bisa digunakan didalam cards. 
```
<div class="container">
    <div class="card" style="width: 400px; margin-top: 20px;">
        <div class="card-body">
            <h4 class="card-title">JUDUL KARTU</h4>
            <p class="card-text">INI TULISAN</p>
            <a href="#" class="card-link">INI LINK</a>
            <a href="#" class="card-link">INI LINK JUGA</a>
        </div>
    </div>
</div>
```
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/boot8.png">


Selain yang telah dijelaskan pada modul kali ini masih banyak lagi yang bisa dilakukan oleh bootstrap seperti membuat form, Carousel dan banyak lagi yang bisa kalian eksplor di [W3school](https://www.w3schools.com/bootstrap4/default.asp) atau [Docs](https://getbootstrap.com/docs/4.5/getting-started/introduction/) pada halaman resmi Bootstrap.
