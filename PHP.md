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

# Variabel
Untuk mendeklarasikan variabel di PHP, kita bisa menuliskan `$` di depan nama variabel, tanpa harus mendeklarsikan tipe datanya. Contoh
```
<?php
$nama = "Kekeyi";
```
Contoh di atas merupakan cara mendeklarasikan variabel string pada PHP.
# Tipe Data
PHP mendukung beberapa tipe data, antara lain sebagai berikut:
* String<br>
  Untuk mendeklarasikan tipe data string, dapat menggunakan tanda single quotes (`'`) atau double quotes (`"`). Contoh:
  ```
  <?php
  $x = "Hello world!";
  $y = 'Hello world!';

  echo $x;
  echo "<br>";
  echo $y;
  ```
* Integer<br>
  Pada contoh berikut, fungsi output menggunakan `var_dump()` yang mengembalikan tipe data serta nilai dari variabel.
  ```
  <?php
  $x = 5985;
  var_dump($x);
  ```
* Float<br>
  Langsung ke contoh aja ya kita bre.
  ```
  <?php
  $x = 10.365;
  var_dump($x);
  ```
* Boolean<br>
  Contoh lagi bre.
  ```
  <?php
  $x = true;
  $y = false;

  var_dump($x);
  echo "<br>";
  var_dump($y);
  ```
* Array<br>
  Tipe data array bisa menyimpan banyak nilai dan tipe data sekaligus. Contohnya:
  ```
  <?php
  $x = array("Kekeyi", 2020, 20.20, true);
  var_dump($x);
  ```
* Object<br>
  Untuk yang ini, kita gunakan dalam `Object Oriented Programming`. Kita dapat menggunakan class, bisa berisi berbagai macam variabel, fungsi, dll. Contoh:
  ```
  <?php
  class Car {
    public $model;
    function Brand() {
      $this->model = "VW";
    }
  }
  // create an object
  $herbie = new Car();
  $herbie->Brand();

  // show object properties
  var_dump($herbie->model);
  ```
* NULL<br>
  Seperti namanya, NULL, tipe data berisikan data yang kosong. Contoh:
  ```
  <?php
  $x = "Hello world!";
  $x = null;
  var_dump($x);
  ```
* Resource<br>
  Tipe data ini bukanlah tipe data yang sebenarnya. Tipe data ini menyimpan referensi fungsi dan resource eksternal PHP.
# Membuat Koneksi ke MySql
Sebelum kita bisa menggunakan database, kita perlu mengkoneksikannya terlebih dahulu. Caranya adalah dengan menjalankan kode sebagai berikut.
```
<?php
$servername = "localhost";
$username = "username";
$password = "password";

// Create connection
$conn = new mysqli($servername, $username, $password);

// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}
echo "Connected successfully";
```

# Menjalankan SQL Query
Setelah sudah terknoksi kan dengan database, maka kita bisa menggunakan query yang sudah kita pelajari pada materi minggu sebelumnya. Salah satu contohnya adalah sebagai berikut.
```
<?php
$servername = "localhost";
$username = "username";
$password = "password";
$dbname = "myDB";

// Create connection
$conn = new mysqli($servername, $username, $password, $dbname);
// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

$sql = "INSERT INTO MyGuests (firstname, lastname, email)
VALUES ('John', 'Doe', 'john@example.com')";

if ($conn->query($sql) === TRUE) {
  echo "New record created successfully";
} else {
  echo "Error: " . $sql . "<br>" . $conn->error;
}

$conn->close();
```
# Tutorial Contoh Kasus
Agar kalian dapat lebih paham dalam penggunaannya kalian bisa melihat dan mencoba tutorial CRUD (Create, Read, Update, Delete) dari situs [Petani Kode](https://www.petanikode.com/tutorial-php-mysql/).

# Referensi Lebih Lengkap
[w3school](https://www.w3schools.com/php/default.asp)