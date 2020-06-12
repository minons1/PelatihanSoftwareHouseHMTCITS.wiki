## Berkenalan Dengan HTML
### Apa itu HTML ?
HTML atau Hypertext Markup Language adalah bahasa markup standar yang digunakan untuk membuat halaman website. HTML mendefinisikan struktur dari halaman web yang akan dibaca dan ditampilkan oleh web browser seperti Chrome, Edge, Safari dll.

**Contoh dokumen HTML sederhana** :
```
<!DOCTYPE html>
<html>
<head>
    <title>Website Pertamaku</title>
</head>
<body>
    <h1>Website Pertamaku</h1>
    <p>Halo Dunia, aku akan belajar HTML hari ini</p>
</body>
</html>
```
### Struktur Halaman HTML
* **HTML**
```
<html>
   <!-- Akar elemen pada halaman HTML -->
</html>
```
* **Head**
```
<head>
   <!-- Tempat meletakkan informasi meta tentang halaman HMTL seperti judul dll -->
</head>
```
* **Body**
```
<body>
   <!-- Tempat meletakkan konten yang akan diperlihatkan pada halaman HTML seperti teks, gambar dll -->
</body>
```
### Format File HTML
Untuk menulis sebuah halaman HTML maka kita perlu menyimpan kode HTML yang kita tulis dengan ekstensi `.html` atau `.htm` .

**Contoh** : `index.html` atau `index.htm`

### Tag, Atribut dan Elemen
* **Tag** digunakan untuk mendeskripsikan struktur dari halaman HTML. **Tag** juga memberikan arti struktural kepada konten dari tag tersebut. **Tag** terdiri dari `opening tag` dan `closing tag`, tetapi ada juga yang hanya memiliki opening tag atau biasa disebut `self closing tag` . Struktur tag adalah `<Opening tag> Contents </Closing tag>.<br><br>**Contoh penggunaan Tag**
```
1. <title>Website Pertamaku</title>
2. <p>Halo Dunia, aku akan belajar HTMl hari ini</p>
3. <img src="img.jpg" width="104" height="142">
```
* **Atribut** adalah informasi tambahan yang melekat pada tag. Penggunaan atribut `<tag attribute="value">Contents</tag>`.<br><br> **Contoh penggunaan atribut**
```
1. <img src="img.jpg" width="104" height="142">
2. <p id="p1">Paragrafku</p>
```
* **Elemen** adalah bagian pada HTML yang terdiri dari opening tag - konten - closing tag. Misal elemen title `<title>Halaman Websiteku</title>`.

### Struktur HTML
* **Page Titles**<br>Pemberian judul pada halaman web diperlukan agar pengguna bisa melihat judul web dari browser.
```
<!DOCTYPE html>
<html>
<head>
    <title>Website Pertamaku</title>
</head>
<body>
    Ini adalah bagian body
</body>
</html>
```
* **Paragraph**<br>Paragraf digunakan untuk menulis teks biasa. Sebuah paragraf selalu dimulai pada baris baru dan browser secara otomatis menambahkan margin pada sebelum dan setelah paragraf.
```
<!DOCTYPE html>
<html>
<head>
    <title>Website Pertamaku</title>
</head>
<body>
    <p>Paragraf pertama</p>
    <p>Paragraf kedua</p>
</body>
</html>
```
**Tampilan**
    <p>Paragraf pertama</p>
    <p>Paragraf kedua</p>

* **Headings**<br>Heading digunakan untuk menuliskan judul pada halaman website. Terdapat enam jenis Heading yang bisa digunakan mulai `<h1>` hingga `<h6>`. Semakin kecil angka pada tag `<hX>` ukuran teks semakin besar.
```
<!DOCTYPE html>
<html>
<body>
    <h1>Heading 1</h1> 
    <h2>Heading 2</h2>
    <h3>Heading 3</h3>
    <h4>Heading 4</h4>
    <h5>Heading 5</h5>
    <h6>Heading 6</h6>
</body>
</html>
```
**Tampilan**
    <h1>Heading 1</h1> 
    <h2>Heading 2</h2>
    <h3>Heading 3</h3>
    <h4>Heading 4</h4>
    <h5>Heading 5</h5>
    <h6>Heading 6</h6>
* **List**<br>List digunakan ketika ingin mengelompokkan data yang sejenis dalam bentuk daftar. Ada tiga macam list yang bisa digunakan pada HTML<br>1. **U**nordered **L**ist adalah daftar yang tidak terurut.<br>2. **O**rdered **L**ist adalah daftar yang terurut dengan angka.<br>3. **D**escription **L**ist adalah daftar yang digunakan jika ingin menambahkan deskripsi untuk tiap daftar
```
<!DOCTYPE html>
<html>
<body>
    <p>Daftar Belanja</p>
    <ul>
        <li>Gula</li>
        <li>Abon</li>
        <li>Daging</li>
    </ul>
    <p>Daftar Nama</p>
    <ol>
        <li>Abel</li>
        <li>Bima</li>
        <li>Cindy</li>
    </ol>
    <dl>
        <dt>Kopi</dt>
        <dd>- Espresso</dd>
        <dd>- Chocolatte</dd>
        <dt>Susu</dt>
        <dd>- Unta</dd>
    </dl>
</body>
</html>
```
**Tampilan**
    <p>Daftar Belanja</p>
    <ul>
        <li>Gula</li>
        <li>Abon</li>
        <li>Daging</li>
    </ul>
    <p>Daftar Nama</p>
    <ol>
        <li>Abel</li>
        <li>Bima</li>
        <li>Cindy</li>
    </ol>
    <dl>
        <dt>Kopi</dt>
        <dd>- Espresso</dd>
        <dd>- Chocolatte</dd>
        <dt>Susu</dt>
        <dd>- Unta</dd>
    </dl>
* **Images**<br>Image digunakan ketika ingin menambahkan gambar pada halaman website.
```
<!DOCTYPE html>
<html>
<body>
    <img src="https://source.unsplash.com/random/400x400" alt="gambar">
</body>
</html>
```
**Tampilan**<br>
    <img src="https://source.unsplash.com/random/400x400" alt="gambar">
* **Tables**<br>Table digunakan ketika ingin membuat tabel pada halaman website.
```
<!DOCTYPE html>
<html>
<body>
    <table>
        <tr>
            <th>No</th>
            <th>Nama</th>
        </tr>
        <tr>
            <td>1</td>
            <td>Ani</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Boge</td>
        </tr>
    </table>
</body>
</html>
```
**Tampilan**
    <table>
        <tr>
            <th>No</th>
            <th>Nama</th>
        </tr>
        <tr>
            <td>1</td>
            <td>Ani</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Boge</td>
        </tr>
    </table>
* **Forms dan Inputs**<br>Forms dan Inputs digunakan ketika kita ingin menambahkan form pada halaman website yang bisa diisi oleh pengguna.
```
<!DOCTYPE html>
<html>
<body>
    <form action="#" method="post">
        <input type="text">
        <input type="password">
        <input type="radio">mahasiswa
        <input type="submit">
    </form>
</body>
</html>
```
* **Span dan Div**<br>Span dan Div merupakan elemen pada HTML yang dibedakan menjadi dua yaitu span sebagai inline element dan div sebagai block element.<br>
**Span** adalah elemen yang tidak harus dimulai dari baris baru dan hanya menggunakan lebar sesuai kebutuhan saja. Sedangkan **Div** adalah elemen yang selalu dimulai pada baris baru dan menggunakan lebar secara penuh yang tersedia.
```
<!DOCTYPE html>
<html>
<body>
    <div id="Div1">
        <p>Ini adalah <span style="color:red">divisi pertama</span></p>
    </div>
</body>
</html>
```
* **Links**<br>Link digunakan ketika kita ingin menutkan situs atau halaman lain pada halaman website kita.
```
<!DOCTYPE html>
<html>
<body>
    <a href="youtube.com">Klik untuk membuka Youtube</a><br>
    <a href="google.com">Ini Google</a>
</body>
</html>
```
**Tampilan**<br>
    <a href="https://www.youtube.com">Klik untuk membuka Youtube</a><br>
    <a href="https://www.google.com">Ini Google</a>