## Bekerja Dengan CSS
### Cascading Style Sheet
Cascading Style Sheet atau biasa disingkat CSS adalah bahasa yang digunakan untuk mendeskripsikan gaya / tampilan dari halaman HTML. CSS digunakan agar tampilan website yang telah dibuat dengan HTML menjadi lebih bagus secara visual. Banyak hal yang bisa kita implementasikan dengan menggunakan CSS seperti warna ukuran gaya dan masih banyak lagi.<br>**Analogi**<br>Dengan HTML kita hanya membuat kerangka / outline dari website, CSS digunakan untuk memberikan design agar tampilan website menjadi lebih menarik<br>**Implementasi sederhana CSS**
```
<!DOCTYPE html>
<html>
<body>
    <p style="color:red">Warna teksnya merah</p>
</body>
</html>
```
<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/css1.png">

### Penggunaan CSS
Ada tiga cara yang bisa digunakan untuk menggunakan CSS pada halaman website.
1. **In-line** Kode CSS dituliskan didalam tag yang ingin diberi style dengan menambahkan atribut `style` pada file HTML.
```
<p style="color:red">Tulisan warna merah</p>
```
<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/css2.png">

2. **Internal** Kode CSS dituliskan didalam tag `<style></style>` pada tag head pada file HTML.
```
<!DOCTYPE html>
<html>
<head>
    <style>
    p {
      color : green;
    }
    </style>
</head>
<body>
    <p>Tulisan warna hijau</p>
</body>
</html>
```
<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/css3.png">

3. **Eksternal** Kode CSS dituliskan pada file terpisah dengan ekstensi `.css`, kemudian pada file html menambahkan tag `link` untuk mengimport file CSS yang telah dibuat.

**style.css**
```
p{
    color:blue;
}
```
<br>**index.html**
```
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" type="text/css" href="style.css">
</head>
<body>
   <p>Teks warna biru</p>
</body>
</html>
```
<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/css4.png">

### Selectors,Properties dan Values
Penulisan kode CSS mengikuti aturan Selectors, Properties dan Values. Aturan ini digunakan ketika kita menggunakan implementasi CSS secara internal dan external.Sedangkan jika kita menggunakan in-line maka kita mengikuti aturan properties values saja<br>**Contoh**
```
p{                     /* p adalah selector */
    color:blue;        /* color adalah property dan blue adalah value */
    font-weight: 100;  /* font-weight adalah property dan 100 adalah value */
}
```
**Selector** dapat berupa tag, id, class maupun pseudo-class.
### Colors
Properti **color** digunakan untuk memberi warna pada selector yang dipilih. Properti **background-color** digunakan untuk memberi warna pada latar belakang selector yang dipilih. Value dari colors bisa berupa
* nama warna(red, green, black, violet dll)
* rgb(255,0,0)
* rgb(100%,0%,0%)
* #ff0000
* #f00

Penggunaan value colors bisa menggunakan yang mana saja tidak ada perbedaan yang terjadi, selain properti diatas masih banyak properti lain yang berhubungan dengan warna yang bisa kalian eksplorasi lebih lanjut.
```
h1{
    color:#0f0;    /* Memberi warna hijau */
}
```
### Text
Terdapat banyak properti yang bisa digunakan untuk memanipulasi teks menggunakan CSS, beberapa contohnya adalah
* font-family : tipe font
* font-weight : ketebalan huruf
* font-style : format teks (italic, bold)
* text-decoration : (underline, overline, line-through)
* text-transform : (capitalize,uppercase,lowercase)

Selain properti yang disebutkan diatas masih banyak properti yang bisa digunakan untuk melakukan pemformatan teks yang bisa kalian eksplorasi lebih dalam.
```
p{
    color:blue;
    font-weight: 1000;
    font-family: fantasy;
}
```
<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/css5.png">

### Margins and Padding
`Margin` adalah properti yang digunakan untuk mendefinisikan ruangan disekeliling elemen, yang berada diluar border. Sedangkan `Padding` adalah properti yang digunakan untuk mendefinisikan ruangan disekeliling elemen, yang berada didalam border.<br>
Untuk lebih jelasnya perhatikan gambar berikut
<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/css6.png"><br>
contoh implementasi margin dan padding
```
p {
    margin: 25px 50px 75px 100px;  /* top right bottom left */
    padding : 20px;                /* Nilai dari semua sisi sama besar */
}
```
### Borders
`Border` adalah pembatas dari sebuah elemen HTML yang bisa kita manipulasi dengan menggunakan CSS. Berikut beberapa properti yang bisa kita manipulasi.
* border-style : tipe border yang ingin digunakan (dotted, dashed, solid dll)
* border-width : ketebalan border
* border color : warna border

Contoh implementasi border
```
p{
    border-style: dotted;
    border-width: 2px;
}
```
<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/css7.png">

### Grouping and Nesting
Implementasi CSS secara internal dan external memiliki keunggulan karena bisa menggunakan grouping dan nesting pada selector yang akan dikenai kode CSS. Hal ini akan sangat mempermudah karena kita bisa mengelompokkan selector dengan style yang sama menggunakan grouping dan selector yang spesifik menggunakan nesting
### Psdeudo Classes
### Background Images
### Specificity