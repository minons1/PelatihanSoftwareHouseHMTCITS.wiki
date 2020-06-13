## Menggunakan JavaScript
### JavaScript
**JavaScript** adalah sebuah bahasa pemrograman yang bisa digunakan untuk membuat website. Bedanya dengan HTML adalah JavaScript lebih diunggulkan karena bisa dengan dinamis mengubah konten atau elemen dari halaman website yang kita punya. Selain itu JavaScript bisa digunakan bersama dengan HTML untuk membuat halaman website yang dinamis.
### Bagaimana JavaScript Bekerja
**JavaScript** bekerja dengan cara hampir sama dengan HTML yaitu file JavaScript akan dibaca oleh web browser. JavaScript ketika berjalan akan menggunakan DOM API agar bisa berkomunikasi dengan elemen HTML agar halaman website bisa menjadi dinamis, hal ini akan dibahas lebih lanjut pada bagian selanjutnya.
<img src="img/js1.png">

### Implementasi JavaScript
Terdapat dua cara yang bisa kita gunakan untuk mengimplementasikan JavaScript pada file html, keduanya sama sama menggunakan tag `script`.Tag ini bisa kita tuliskan di head maupun di body.
1. **Internal** Cara ini mirip dengan implementasi CSS secara internal yaitu dengan menuliskan kode JavaScript pada file HTML secara langsung.
```
    <script>
        alert("Halo Dunia!");
    </script>
```
2. **External** Cara ini juga mirip dengan implementasi CSS secara external yaitu dengan menuliskan kode JavaScript pada file terpisah dengan ekstensi `.js`. Kemudian mengimport file tersebut dengan menambahkan atribut `src` pada tag `<script>`
```
    <script src="script.js"></script>
```

### JavaScript Fundamental
* **Variables**
Deklarasi variabel pada JavaScript menggunakan `var` diikuti nama variabel.
```
var nama;
var usia;
```
Inisialisasi variabel pada JavaScript dilakukan dengan menuliskan deklarasi lalu menggunakan operator `=` diikuti value yang mengisinya.
```
var nama = "Aldo";
var usia = 18;
```
Assignment variabel pada JavaScript menggunakan operator `=` diikuti value yang mengisinya.
```
nama = "budi;
usia = 17;
```
* **Equality Operators**
Terdapat sebuah operator komparasi pada JavaScript yang mungkin kalian belum familiar melihatnya yaitu operator `===` dan `!==`. Kedua operator ini digunakan untuk membandingkan nilai serta tipe data dari variabel yang kita punya,contoh
```
12 === 12      // True
12 !== "12"    // True
13 === "13"    // False
```
* **Functions**
**Fungsi **pada JavaScript bisa dibuat dengan dua cara.
1. Deklarasi, cara ini merupakan cara yang umum digunakan pada beberapa bahasa pemrograman.
```
function tambah(a, b){
    return a+b;
}
tambah(2,3);
``` 
2. Ekspresi, cara ini menyimpan fungsi yang didefinisikan pada sebuah variabel.
```
var tambah = function(a, b) {
    return a+b;
}
tammbah(2,3);
```
* **Objects**
* **Arrays**
### Document Object Model (DOM)
### Events dan Callbacks
