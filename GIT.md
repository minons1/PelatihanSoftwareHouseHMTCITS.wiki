## GIT
### Git itu apa?
Git adalah sebuah perangkat lunak yang sering digunakan oleh programmer sebagai sistem pengontrol versi(Version Control System) yang bertugas untuk mencatat setiap perubahan pada file proyek yang dikerjakan ileh banyak orang maupun sendiri. Git digunakan untuk memudahkan programmer untuk melakukan kolaborasi dan meminimalisir hilangnya kontrol atas kode proyek yang sedang dikerjakan.
### Mulai menggunakan Git
Sebelum kita bisa bekerja menggunakan Git kita harus menginstall Git pada komputer kita.
1. **Instalasi pada linux(debian)** Jalankan perintah dibawah.
```
sudo apt-get install git
```
2. **Instalasi pada windows** Download installer git dari website resminya [git-scm.com](https://git-scm.com/) kemudian unduh sesuai arsitektur komputer kita. Instalasinya tinggal melakukan next-next saja. Perhatikan saat bagian ini agar git dapat dikenali oleh CMD.<br>&nbsp;&nbsp;&nbsp;&nbsp;a. Pilih Use git from th windows command prompt<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/git1.png"><br>&nbsp;&nbsp;&nbsp;&nbsp;b. pilih Checkout windows-style, commit unix-style line endings<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/git2.png"><br>&nbsp;&nbsp;&nbsp;&nbsp;c. Pilih use windows default console window<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/git3.png">

Setelah itu, coba periksa versi yang terinstall dengan perintah
```
git --version
```
Jika menampilkan versi git maka instalasi berhasil<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/git4.png">

Setelah melakukan instalasi selanjutnya kita harusmelakukan konfigurasi username dan email. Jalankan perintah berikut
```
git config --global user.name "username"
git config --global user.email email@email.com
```
Jika kalian memiliki akun Github, Gitlab atau yang lainnya maka username dan email harus mengikuti akun tersebut agar mudah diintegrasikan. Untuk mengecek hasil konfigurasi jalankan perintah
```
git config --list
```
Jika berhasil maka username dan email akan tampil saat kalian menjalankan perintah diatas.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/git5.png">

### Membuat repositori
Repositori adalah sebuah direktori(folder) yang menggunakan Git. Jika kita memiliki direktori bernama proyek-web dan didalamnya sudah menggunakan git maka kita sudah memiliki repositori bernama proyek-web. Untuk membuat repositori menggunakan perintah `git init`.
```
git init proyek-web    # Membuat direktori bernama proyek-web dan menginisiaisasi git didalamnya
```
