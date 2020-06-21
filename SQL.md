## Berkenalan dengan SQL
### Apa itu SQL
**SQL** merupakan singkatan dari Structured Query Language dalam bahasa inggris dibaca SEQUEL. SQL adalah bahasa standar yang digunakan untuk mengakses basis data relasional. SQL dapat digunakan untuk mendefinisikan struktur data, pengubahan data, memanipulasi / memeroleh data, pengaturan sekuritas dan lain lain.
### Data Definition Language (DDL)
**Data Definition Language** atau **DDL** adalah bahasa DBMS yang digunakan untuk membuat atau mendefinisikan obyek-obyek dalam database. Dalam implementasinya DDL digunakan untuk membuat dan memanipulasi tabel maupun view. Terdapat dua macam DDL
* **DDL untuk Database**<br>
1. **Create Database** Digunakan untuk membuat basis data.
```
CREATE DATABASE <dbname>;          //digunakan untuk membuat database dengan nama <dbname>
```
2. **Drop Database** Digunakan untuk menghapus basis data. Hati-hati dalam menggunakan syntax ini karena akan berakibat pada penghapusan seluruh tabel dan record yang ada pada basis data yang di drop.
```
DROP DATABASE <dbname>;          //digunakan untuk menghapus database dengan nama <dbname>
```
* **DDL untuk Tabel**<br>
1. Create Table
2. Alter Table
3. Rename Table
4. Drop Table
### Data Manipulation Language (DML)