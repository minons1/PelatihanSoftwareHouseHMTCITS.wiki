# Cara Install Laravel
## Menginstall Composer
1. Dapatkan file setup di https://getcomposer.org/download/
2. Jalankan file setup kemudian next
3. Jika ada perintah untuk "Choose the command-line PHP you want to use:", pilih `php.exe` di folder kalian menginstall xampp. Contohnya `C:\xampp\php\php.exe`.
4. Setelah itu tinggal tekan next hingga akhir.

## Menginstall Laravel
1. Jalankan CMD
2. Arahkan CMD ke folder tempat kalian menyimpan project. Contohnya kalian menyimpannya di `D:\Project\Laravel`, maka di CMD kalian ketikkan "`D:`" kemudian "`cd Project\Laravel`".
3. Kemudian di CMD ketikkan "`composer create-project --prefer-dist laravel/laravel <nama project>`". Saat sudah selesai, maka nanti akan terbuat folder sesuai dengan nama project kalian yang berisi template dari laravel.
4. Kemudian untuk menginstall library dari laravel, di CMD ketikkan "`composer install`".
5. Jalankan Apache dan MySQL kalian di XAMPP.
6. Setelah semua sudah siap, di CMD ketikkan "`php artisan server`" untuk menjalankan project laravel di localhost. Jika berhasil maka muncul tampilan seperti di bawah ini.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/laravel1.PNG"><br><br>
Terlihat bahwa project laravel terlah berhasil di deploy ke localhost dengan menggunakan port 8000.
7. Lihat project laravel kalian yang sudah di deploy dengan browser, dengan link `localhost:8000` atau `127.0.0.1:8000`. Maka tampilan yang terlihat akan terlihat seperti berikut.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/laravel2.PNG"><br><br>