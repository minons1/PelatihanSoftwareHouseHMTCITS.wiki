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
6. Setelah semua sudah siap, di CMD ketikkan "`php artisan serve`" untuk menjalankan project laravel di localhost. Jika berhasil maka muncul tampilan seperti di bawah ini.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/laravel1.PNG"><br><br>
Terlihat bahwa project laravel terlah berhasil di deploy ke localhost dengan menggunakan port 8000.
7. Lihat project laravel kalian yang sudah di deploy dengan browser, dengan link `localhost:8000` atau `127.0.0.1:8000`. Maka tampilan yang terlihat akan terlihat seperti berikut.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/laravel2.PNG"><br><br>

# Konfigurasi Laravel
Pada konfigurasi laravel, pengaturan app kalian berada pada file `.env`. Pada file ini kalian bisa langsung mengkoneksikan aplikasi laravel kalian ke database, mengatur url, mengatur smtp yang digunakan untuk mengirim email secara otomatis, dan lainnya.

Pada kali ini kalian akan diajarkan bagaimana cara untuk menyambungkan aplikasi laravel kalian ke database.
1. Buka file `.env` kalian, makan akan muncul seperti gambar di bawah ini.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/laravel3.PNG"><br><br>
2. Sesuaikan `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, serta `DB_PASSWORD` sesuai dengan konfigurasi server kalian. Karena kali ini kita masih menggunakan localhost, maka yang diganti cukup `DB_DATABASE`, diubah sesuai dengan nama database yang kalian gunakan. Contohnya di sini nama database saya adalah belajar_laravel. Nama database bisa kalian dapatkan dengan membukan `localhost/phpmyadmin`, seperti gambar berikut.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/laravel4.PNG"><br><br>

# Struktur File Laravel
1. <b>Controller</b><br>
Controller adalah class di laravel yang berisi logic dari aplikasi. Memiliki beragam fungsi di dalam yang bisa digunakan. Penulisan filename Controller selalu dimulai dengan huruf kapital. File-file controller diletakkan di `app/Http/Controllers`. Untuk menambahkan file Controller, kalian bisa mengetikkan perintah di CMD atau terminal dengan mengetikkan `php artisan make:controller <nama controller>`
2. <b>Model</b><br>
Model adalah class di laravel yang terhubung ke database. Model juga membentuk struktur data yang di passing pada aplikasi. Penulisan filename Model juga selalu dimulai dengan huruf kapital. File-file controller diletakkan di `app/Http`. Untuk menambahkan file Model, kalian bisa mengetikkan perintah di CMD atau terminal dengan mengetikkan `php artisan make:model <nama model>`. Jika kalian ingin langsung membuat file migration, maka kalian bisa menambahkan perintah `--migration` setelah nama model.
3. <b>Migration</b><br>
Migration adalah class yang menyimpan struktur database dari aplikasi kalian. File-file migration diletakkan di `database/migrations`. Untuk membuat file migration, kalian dapat mengetikkan perintah di CMD atau terminal dengan mengetikkan `php artisan make:migration <keterangan>`. Keterangan di sini misalnya seperti `create_users_table`. Untuk menerapkan file migration pada databse, kalian bisa mengetikkan di CMD atau terminal `php artisan migrate`.
4. <b>View</b><br>
Sesuai namanya, view adalah file yang nantinya menjadi tampilan pada aplikasi. File view pada laravel berformat `.blade.php`. Kenapa kok bentuknya blade.php? Karena file blade.php berbeda dengan file php pada umumnya. File blade nantinya memudahkan kalian untuk membuat template view, sehingga kalian tidak perlu menulis kodingan yang sama berulang-ulang untuk view. Penulisan filename View selalu dengan huruf non-kapital. File-file view diletakkan di `resources/views`.
5. <b>Middleware</b><br>
Middleware merupakan class di laravel yang sering dipanggil untuk melakukan check rutin. Biasanya saat berpindah url, middleware dipakai misalnya untuk melihat session yang aktif agar aplikasi lebih aman. Penulisan filename Middleware selalu dimula dengan huruf kapital. File-file middleware diletakkan di `app/Http/Middleware`.
6. <b>Route</b><br>
Route adalah yang mengatur link pada aplikasi. Route bisa terhubung langsung dengan view atau melewati controller terlebih dahulu. Untuk mengatur route, kalian bisa mengubah file pada `routes/web,php`.
7. <b>Public</b><br>
Folder public berisi file-file yang tidak dirahasikan dan bisa diakses sesuka hati. Contohnya file css, banner image, dll. folder public bisa langsung kalian lihat di folder project kalian `public`.

# Routing
1. Route to View
   ```
   Route::get('/cobareturnview', function () {
       return view('welcome');
   });
   ```
   Saat kalian mengakses `localhost/cobareturnview` maka akan mengembalikan halaman `welcome.blade.php` yang sudah kalian buat.

2. Route to Controller
   ```
   Route::get('/cobakecontroller', 'CobaController@index');
   ```
   Saat kalian mengakses `localhost/cobakecontroller` maka akan menjalankan fungsi `index` pada class CobaController.

3. Route use Middleware
   ```
   Route::group(['middleware' => 'auth'], function() {
       Route::get('/cobareturnview', function () {
           return view('welcome');
       });
       Route::get('/cobakecontroller', 'CobaController@index');
   }
   ```
   Saat kalian mengakses kedua link yang ada dalam group tersebut, maka akan melewati Middleware `Auth` terlebih dahulu.

Saat kalian melakukan route, pastikan methodnya sesuai apakah itu `get`, `post`, `put`, atau `delete`.

# Blade View
Blade pada view di PHP memudahkan kita untuk membuat template tampilan yang dapat memudahkan kita untuk melakukan perubahan pada view dan mempersingkat kodingan kita. Contoh kita memiliki file `master.blade.php` dengan isi sebagai berikut.
```
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">

        <title>Laravel</title>

        <!-- Fonts -->
        <link href="https://fonts.googleapis.com/css?family=Nunito:200,600" rel="stylesheet">

        <!-- Styles -->
        <style>
            html, body {
                background-color: #fff;
                color: #636b6f;
                font-family: 'Nunito', sans-serif;
                font-weight: 200;
                height: 100vh;
                margin: 0;
            }

            .full-height {
                height: 100vh;
            }

            .flex-center {
                align-items: center;
                display: flex;
                justify-content: center;
            }

            .position-ref {
                position: relative;
            }

            .top-right {
                position: absolute;
                right: 10px;
                top: 18px;
            }

            .content {
                text-align: center;
            }

            .title {
                font-size: 84px;
            }

            .links > a {
                color: #636b6f;
                padding: 0 25px;
                font-size: 13px;
                font-weight: 600;
                letter-spacing: .1rem;
                text-decoration: none;
                text-transform: uppercase;
            }

            .m-b-md {
                margin-bottom: 30px;
            }
        </style>
    </head>
    <body>
        <div class="flex-center position-ref full-height">
            <div class="content">
                <div class="title m-b-md">
                <!-- PERHATIKAN ########################################### -->
                    @yield('page_title')
                <!-- PERHATIKAN ########################################### -->
                </div>

                <div class="links">
                    <a href="https://laravel.com/docs">Docs</a>
                    <a href="https://laracasts.com">Laracasts</a>
                    <a href="https://laravel-news.com">News</a>
                    <a href="https://blog.laravel.com">Blog</a>
                    <a href="https://nova.laravel.com">Nova</a>
                    <a href="https://forge.laravel.com">Forge</a>
                    <a href="https://vapor.laravel.com">Vapor</a>
                    <a href="https://github.com/laravel/laravel">GitHub</a>
                </div>
            </div>
        </div>
    </body>
</html>
```
Perhatikan line yang berisi `@yield('page_title')`. Pada bagian tersebut kita dapat mengganti bagian tersebut dengan menggunakan `@section('page_title')` pada file blade yang lain. Contohnya kita memiliki halaman `coba.blade.php` dengan isi sebagai berikut.
```
@extends('master')

@section('page_title')
    COBA EXTEND DAN SECTION
@endsection
```
Jangan lupa menambahkan `@extends('master')` yang berarti kita memakai template dari view `master.blade.php`. Maka halamannya akan muncul seperti berikut saat kita mengakses view `coba.blade.php`.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/laravel5.PNG"><br><br>

Untuk lebih detail tentang laravel, kalian bisa melihat dokumentasinya di<br>
https://laravel.com/docs/7.x<br><br>

Lihat video tutorial di sini:<br>
https://www.youtube.com/watch?v=XavqEPwVGw4<br>
https://www.youtube.com/watch?v=PNDzYRjx4aI