## Menggunakan JavaScript
### JavaScript
**JavaScript** adalah sebuah bahasa pemrograman yang bisa digunakan untuk membuat website. Bedanya dengan HTML adalah JavaScript lebih diunggulkan karena bisa dengan dinamis mengubah konten atau elemen dari halaman website yang kita punya. Selain itu JavaScript bisa digunakan bersama dengan HTML untuk membuat halaman website yang dinamis.
### Bagaimana JavaScript Bekerja
**JavaScript** bekerja dengan cara hampir sama dengan HTML yaitu file JavaScript akan dibaca oleh web browser. JavaScript ketika berjalan akan menggunakan DOM API agar bisa berkomunikasi dengan elemen HTML agar halaman website bisa menjadi dinamis, hal ini akan dibahas lebih lanjut pada bagian selanjutnya.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/js1.png">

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
Konsep **objek **pada JavaScript sama dengan kebanyakan konsep objek pada bahasa pemrograman lain, yaitu bisa memiliki atribut dan method didalamnya, cara mengakses atribut dan methodnya menggunakan operator `.`.Atribut dan method yang didefinisikan dengan pasangan `nama:nilai`.
```
    var mobil= {
        tipe: "MPV",
        brand: "Toyota",
        kecepatan: 0,
        gas: function (delta){this.speed = this.speed+delta;},
        rem: function() {this.speed = 0;}
    };
    alert(mobil.tipe);
    car.gas(10);
    alert(mobil.kecepatan);
    mobil.rem();
```
**Output**
```
MPV
10
```
* **Arrays**
Array pada JavaScript juga menggunakan konsep yang sama dengan dengan bahasa pemrograman lain. Array digunakan untuk menyimpan banyak nilai pada satu variabel. Array pada JavaScript memiliki beberapa method seperti `lenght` untuk menghitung jumlah nilai yang tersimpan di dalam array, `push` untuk menyimpan nilai baru di akhir array dan lain sebagainya yang bisa kalian eksplor lebih lanjut.
```
var buah = [ 'Apel', 'Durian', 'Kelapa' ];
alert(buah[0]);
buah.push('Kiwi');
alert(buah[3]);
```
**Output**
```
Apel
Kiwi
```
### Document Object Model (DOM)
**Document Object Model** atau biasa disebut DOM adalah sebuah API pada JavaScript yang mendefinisikan standar untuk pengaksesan dokumen, dalam hal ini kita akan lebih sering menggunakan DOM untuk mengakses dokumen HTML agar tampilan website bisa menjadi dinamis.<br>
<img src="https://www.w3schools.com/js/pic_htmltree.gif"><br>
**Cara mengakses dan memanipulasi DOM**<br>
Ada empat method yang bisa kita gunakan untuk mengakses elemen menggunakan DOM
* By Id <br>`document.getElementById("id");`
* By Tag <br>`document.getElementsByTagName("tagname");`
* By Class <br>`document.getElementsByClassName("classname");`
* By CSS Selector <br>`document.querySelector("selector);`  // untuk mengambil satu elemen<br>`document.querySelectorAll("selector);`  // untuk mengambil banyak elemen sekaligus

Kemudian setelah kita mendapatkan elemen yang akan kita manipulasi dengan DOM, kita bisa memanipulasi elemen tersebut dengan atribut `.innerHTML` diikuti dengan nilai yang kita hendaki.<br>
Contoh implementasi sederhana DOM
```
<!DOCTYPE html>
<html>
<body>
   <p id="tulisan"></p>
   <script>
    var  paragraf = document.getElementById("tulisan");
    paragraf.innerHTML = "Text ini dibuat dengan DOM";
</script>
</body>
</html>
```
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/js2.png">

### Events dan Callbacks
Pada JavaScript kita juga bisa menambahkan event handler pada website yang kita buat, setidaknya ada dua cara yang biasa digunakan untuk menambahkan event listener pada halaman website kita menggunakan JavaScript.
1. Menggunakan atribut dari elemen HTML yang diambil dari DOM seperti `onclick`, `onmousedown` dan masih banyak lagi.
```
var button = document.getElementById(“button”);
button.onclick = handleClick;

function handleClick() {
    //do something

}
```
2. Menggunakan method `addEventListener(event,action)`.
```
var button = document.getElementById(“button”);
button.addEventListener(‘click’, handleClick);
function handleClick() {
//do something

}
```

Kedua cara diatas sama sama menggunakan fungsi sebagai aksi dari event yang dilakukan oleh pengguna pada halaman website yang kita buat. <br><br>Terdapat banyak hal yang bisa kita eksplorasi lebih jauh menggunakan JavaScript untuk membuat halaman website kita menjadi lebih dinamis dan menarik.Harapannya teman teman bisa mencari dan menggali lebih dalam mengenai semua materi yang telah disampaikan hari ini.