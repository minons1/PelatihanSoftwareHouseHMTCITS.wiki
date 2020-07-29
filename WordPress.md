## WordPress
### Mengenal Wordpress
Wordpress adalah salah satu platform yang biasa digunakan untuk membuat website. Wordpress termasuk daripada CMS(Content Management System). Membuat webiste dengan CMS sangat memudahkan kita karena tidak perlu memahami coding. Wordpress merupakan CMS yang bersifat open source yang berarti dapat digunakan secara gratis dan bebas untuk dimodifikasi. Wordpress juga menyediakan plugin yang memudahkan untuk menambahkan fitur pada website hanya dengan sekali klik. Terdapat dua jenis Wordpress yang tersedia yaitu `wordpress.com` dan `wordpress.org` perbedaannya terletak pada penggunaannya. wordpress.com dapat digunakan secara gratis dan terdapat keterbatasan seperti nama domain, plugin, tema dan beberapa hal lain. Dengan wordpress.org memungkinkan kita untuk bebas membuat apa yang kita inginkan, memang berbayar tapi yang kita bayarkan adalah untuk menyewa hosting dan domain. 

### Instalasi wordpress pada localhost
Untuk melakukan instalasi wordpress pada localhost kita perlu XAMPP terinstall pada perangkat kita, apabila XAMPP belum terinstall pada perangkat kalian silahkan baca materi sebelumnya pada [Modul 2](https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/wiki/Database).
1. Download file wordpress dari website [wordpress.org](https://wordpress.org/).<br><img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress1.png">
2. Exctract file wordpress yang sudah didownload pada folder htdocs XAMPP.<br><img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress2.png">
3. Buat database di PhpMyAdmin untuk dihubungkan.<br><img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress3.png">
4. Buka wordpress di browser dengan menuliskan alamatnya, kali ini `localhost/wordpress` kemudian pilih bahasa.<br><img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress4.png">
5. Isikan nama database, username dan password yang sudah anda buat, secara defaul isinya seperti ini, kemudian run installation.<br><img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress5.png">
6. Isikan data yang dibutuhkan untuk halaman website.<br><img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress6.png">
7. Login untuk masuk ke dashboard pada link `localhost/wordpress/wp-admin`.<br><img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress7.png">
8. Jika berhasil maka tampilan akan seperti ini.<br><img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress8.png"><br>Pada halaman dashboard diatas kita bisa melihat ada beberapa section. Pertama, navbar yang berisi hal utama yang akan sering dilakukan dengan wordpress seperti membuat post baru, melihat update kembali ke dashboard dan sebagainya. Kedua, sidebar berisi menu utama yang bisa kita buat dan kita tambahkan/ganti pada website kita seperti tema, post, plugin dan lain lain. ketiga, mainwork yaitu tempat kita untuk melakukan pekerjaan kita dalam membuat website kita.

### Membuat Konten
Menggunakan wordpress sangat erat kaitannya dengan tujuannya yaitu agar bisa dengan mudah membuat website tanpa pengetahuan coding dan dapat dengan mudah melakukan publikasi konten. Ada dua macam konten yang ada pada wordpres.
1. **Post**<br>Post adalah salah satu tipe konten yang bisa dicategorize, diberi tag dan bisa dijadwal peng-upload-annya. Untuk membuat post baru kita tekan tombol `+ New` pada navbar dan pilih post. Selanjutnya masukkan judul dan isi dari post yang akan kalian publish. Terdapat beberapa pengaturan yang bisa dipilih pada sidebar dikanan halaman, seperti tags, status&visibility dsb. Selain itu kalian juga bisa memodifikasi isi pada post kalian pada sub menu Block pada sidebar, seperti mengubah warna, ukuran dan lain sebagainya. Jika kalian sudah selesai mengisi post kalian dengan yang kalian inginkan kalian bisa tekan tombol `Save Draft` untuk menyimpan sebagai draf atau `Publish` untuk mem-publish post kalian jika dirasa sudah siap.<br><img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress9.png">
2. **Page**<Br>Page adalah salah satu konten yang bertujuan untuk ditampilkan dan sering kali secara statis, untuk menyampaikan informasi yang jarang berubah. Page tidak bisa diberi kategori atau tag, tapi page bisa dijadikan sub page dari page yang lainnya. Untuk membuat page baru kita tekan tombol `+ New` pada navbar dan pilih `page`. Kemudian kalian masukkan isi dari halaman yang kalian buat. Pada page kalian juga bisa memodifikasi isinya seperti warna, ukuran teks dan lain sebagainya. Ketika membuat page baru kita juga bisa menentukan url name dari page yang kita buat serta bisa menentukan apakah dia termasuk child dari page yang lain pada menu Permalink dan Page Attributes di sidebar. Sama seperti post kalian bisa menyimpan page yang kalian buat sebagai draf atau langsung di publish jika dirasa sudah selesai dengan cara yang sama seperti pada post.<br><img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress10.png">

### Memasang Plugin
Terdapat ribuan plugin yang dapat memudahkan dan meningkatkan fungsi wordpress. Ada yang gratis dan ada yang berbayar. Terdapat banyak fungsi yang bisa dilakukan dengan menggunakan wordpress mulai dari security hingga search engine optimization. Cara menginstall plugin sangat mudah dilakukan. Kita tinggal menuju ke menu plugin pada sidebar kita di dashboard. Kali ini kita coba untuk menginstall plugin Elementor karena nantinya kita akan menggunakan plugin ini. Tekan tombol `Add New` .Search dengan keyword `Elementor` pada search bar. Pilih plugin dengan nama `Elementor Page Builder`. Pada foto diatas kita telah menginstall plugin itu, jika kalian belum menginstall maka akan muncul tombol `Install Now` dan klik saja pluginnya dan ikuti proses instalasi.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress11.png">

Sebagai catatan tidak disarankan untuk menginstall terlalu banyak plugin karena akan memengaruhi performa situs website kita.

### Memodifikasi Tema
Salah satu kemudahan juga membuat website dengan wordpress yaitu design. Terdapat banyak pilihan tema mulai dari yang gratis maupun berbayar dan memiliki fungsinya masing masing seperti onlineshop, blog dan banyak lagi. Cara instalasi juga sangat mudah sekali mirip dengan menginstall plugin. Buka menu Appearance dan pilih Theme. Kemudian pilih `Add New` dan cari tema yang kalian inginkan untuk website kalian lalu pilih `install`. Kalian juga bisa melihat bagaimana tampilan website kalian sebelum melakukan instalasi dengan memilih tombol `preview`.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress12.png">

### Elementor
Elementor adalah sebuah page builder 
yang khusus diciptakan untuk website berbasis Wordpress. Dengan menggunakan plugin ini kita dapat dengan bebas mengubah dan mendesain ulang tampilan web. Kemudahan menggunakan elementor adalah sistemnya yang drag and drop dan bekerja pada front-end website. Jadi kita bisa secara langsung mengubah tampilan dan melihat tampilan jadinya secara realtime. Satu satunya yang dibutuhkan agar dapat membuat website dengan menggunakan elementor adalah kreatifitas karena tidak perlu memikirkan apa yang terjadi dibelakang layar dan semua codingnya. Banyak hal yang bisa kita lakukan dengan elementor seperti membuat landing page, form, custom post type, pop-up dan masih banyak lagi dengan kustomisasi yang sangat bervariasi.

### Tampilan elementor
Ketika elementor sudah terinstal pada wordpress kalian. Kalian bisa membuat sebuah post atau page dengan elementor. Terdapat tombol `edit with Elementor` yang bisa kalian pilih.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress13.png">

Kemudian akan muncul tampilan seperti ini
<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress14.png">

Bagian ini disebut Element Library. Terdapat banyak pilihan elemen yang bisa dipilih untuk ditambahkan pada halaman website kita ketika menggunakan Elementor.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress15.png">

Terdapat dua cara yang bisa dilakukan untuk mengedit website dengan Elementor.
1. Menggunakan Template. Cara ini dilakukan dengan menekan icon folder pada bagian ini.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress16.png">

2. Mendesign dari nol. Cara ini dilakukan dengan menekan icon + pada bagian sebelumnya dan akan diberikan pilihan layout.<br>
<img src="https://github.com/minons1/PelatihanSoftwareHouseHMTCITS/blob/master/img/wordpress17.png">

Ketika kita mendesign dari nol maka kita harus memilih sendiri elemen yang akan dimasukkan pada layout yang telah kita pilih.

Terdapat banyak hal yang bisa kalian pelajari dan buat menggunakan Elementor ketika menggunakan wordpress untuk membuat website. Terdapat banyak referensi yang bisa kalian pelajari dan eksplor lebih lanjut pada bagian referensi dibawah atau kalian bisa mencari informasi lebih lanjut mengenai membuat website dengan wordpress.

### Referensi
https://www.hostinger.co.id/tutorial/cara-membuat-wordpress-lengkap

https://www.rumahweb.com/journal/install-wordpress-di-localhost/

https://www.niagahoster.co.id/blog/panduan-lengkap-menggunakan-elementor/