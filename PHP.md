# Requirement
* Windows : XAMPP  atau WAMP
* Mac OS : MAMP atau XAMPP
* Linux : LAMPP

# Menyalakan XAMPP
Nyalakan module Apache dan MySql dengan menekan tombol Start pada panel.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/php1.PNG"><br><br>
Jika sudah maka silahkan cek apakah Apache sudah berjalan dengan mengakses localhost pada browser. Jika sudah berhasil, maka akan muncul tampilan seperti berikut. <br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/php2.PNG"><br><br>

# Apa itu PHP?
PHP merupakan bahasa pemrograman yang berjalan di sisi server. Saat ini PHP masih populer dalam dunia pengembangan website karena komunitasnya yang sangat banyak di penjuru dunia. Penggunaan PHP dalam pengembangan web juga tergolong mudah karena sudah banyak tersedia hosting yang terjangkau dengan pengaturan yang familiar.

# Memulai PHP
Untuk belajar menggunakan PHP, kalian bisa mencoba untuk membuat folder baru pada di dalam folder `htdocs` yang bisa kalian temukan di dalam folder instalasi `xampp`, defaultnya berada di `C:/xampp/htdocs`. Contohnya kita bisa mulai dengan membuat folder `belajar-php`.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/php3.PNG"><br><br>
Di dalam folder `belajar-php` kalian bisa coba untuk membuat file `index.php` yang kalian isi dengan kode berikut.
```
<?php
echo "tes PHP";
```
Maka saat kalian mengakses `localhost/belajar-php/index.php`, akan muncul tampilan seperti ini.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/php4.PNG"><br><br>
Di dalam file php, kalian juga bisa menuliskan kode HTML, seperti berikut.
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Belajar PHP</title>
</head>
<body>
    <?php
        $hello = "hello guys";
        echo "<h1>$hello</h1>";
    ?>
</body>
</html>
```
Maka tampilannya akan menjadi seperti berikut ini.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/php5.PNG"><br><br>
