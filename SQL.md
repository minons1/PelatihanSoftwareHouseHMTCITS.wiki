## Berkenalan dengan SQL
### Apa itu SQL
**SQL** merupakan singkatan dari Structured Query Language dalam bahasa inggris dibaca SEQUEL. SQL adalah bahasa standar yang digunakan untuk mengakses basis data relasional. SQL dapat digunakan untuk mendefinisikan struktur data, pengubahan data, memanipulasi / memeroleh data, pengaturan sekuritas dan lain lain.
### Data Definition Language (DDL)
**Data Definition Language** atau **DDL** adalah bahasa DBMS yang digunakan untuk membuat atau mendefinisikan obyek-obyek dalam database. Dalam implementasinya DDL digunakan untuk membuat dan memanipulasi tabel maupun view. Terdapat dua macam DDL
* **DDL untuk Database**<br>
1. **Create Database** Digunakan untuk membuat basis data.
```
CREATE DATABASE mahasiswa;          // membuat database dengan nama `mahasiswa`
```
2. **Drop Database** Digunakan untuk menghapus basis data. Hati-hati dalam menggunakan syntax ini karena akan berakibat pada penghapusan seluruh tabel dan record yang ada pada basis data yang di drop.
```
DROP DATABASE mahasiswa;            // menghapus database dengan nama `mahasiswa`
```
* **DDL untuk Tabel**<br>
1. **Create Table** Digunakan untuk membuat tabel baru pada basis data.
```
CREATE TABLE Mahasiswa(            // membuat tabel mahasiswa dengan 4 atribut. NRP dan Nama tidak boleh NULL.
    NRP VARCHAR(13) NOT NULL,      // NRP adalah primary key
    Nama VARCHAR(30) NOT NULL,
    Usia INT,
    Semester INT,
    PRIMARY KEY(NRP)
);
```
2. **Alter Table** Digunakan untuk menambah, menghapus dan mengubah atribut pada tabel yang sudah ada.

**ADD**
```
ALTER TABLE Mahasiswa
ADD Tanggal_Lahir date;         // Menambah atribut baru
```
**DROP COLUMN**
```
ALTER TABLE Mahasiswa
DROP COLUMN Usia;               // Menghapus atribut Usia
```
**MODIFY COLUMN**
```
ALTER TABLE Mahasiswa
MODIFY COLUMN NRP VARCHAR(14);  // Mengubah atribut NRP menjadi bertipe data VARCHAR(14)
```
3. **Rename Table** Digunakan untuk mengganti nama tabel pada basis data.
```
RENAME TABLE Mahasiswa TO MHS;  // Mengganti nama tabel Mahasiswa menjadi MHS
```
4. **Drop Table** Digunakan untuk menghapus tabel pada basis data.
```
DROP Table MHS;                // Menghapus tabel MHS
```
### Data Manipulation Language (DML)