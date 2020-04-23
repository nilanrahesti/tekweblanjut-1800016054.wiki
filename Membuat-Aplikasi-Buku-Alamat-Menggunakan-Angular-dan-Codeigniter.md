Persyaratan utama sebelum melakukan instalasi Angular adalah NodeJS. Kemudian Instalasi Angular ini tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io

## Memulai Angular

Membuat project baru Angular dilakukan menggunakan command line (cmd), lalu Tulislah perintah sebagai berikut :** ng new buku-alamat**

lalu perintah tersebut akan menghasilkan output **Would you like to add Angular routing? (y/N)**. Ketik y untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman. Selanjutnya akan muncul pertanyaan **Which stylesheet format would you like to use?**. Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

Jika menggunakan Windows dapat di lakukan perintah **cd buku-alamat** , Lalu setelah itu masuk ke folder Aplikasi Angular dengan tuliskan perintah **ng serve**

Setelah itu Buka browser Anda dan arahkan ke alamat **localhost:4200** , maka sudah dapat diakses melalui alamat domain **localhost **dengan port 4200

## Memasang Template

Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini : **ng add @angular/material**

Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini: app.module.ts untuk menuliskan perintah-perintah program termasuk algoritma, buka file app.module.ts dan import modul material desain. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

<img width="193" alt="1" src="https://user-images.githubusercontent.com/62325707/80114399-b8885400-85ad-11ea-8913-09e8eb0b660e.png">

## Membuat Desain UI

Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut :

<img width="959" alt="2" src="https://user-images.githubusercontent.com/62325707/80117639-9ee90b80-85b1-11ea-9e81-f941f983a577.png">

Alur aktivitas yang akan kita buat adalah sebagai berikut : Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.

 1. Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat.
 2. Menu Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.

## Membuat Toolbar

## Membuat Card Daftar Alamat

Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.

Membuat desain card pada** app.component.html**. Gambar pada **matListAvatar **mengarah pada folder **src/assets**. Oleh sebab itu Anda perlu menambahkan gambar dengan nama **avatar.png** agar gambar tersebut muncul sebagai avatar pada list yang dibuat.

Membuat list menu, yaitu daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. 

Tambahkan kode pada **app.module.ts** yaitu MatMenuModule

## Dialog Penambahan Alamat

Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. 

## Dialog Detail Alamat

<img width="960" alt="4" src="https://user-images.githubusercontent.com/62325707/80117473-6e08d680-85b1-11ea-8bd9-6112ced8959e.png">

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Buatlah komponen baru dengan menuliskan perintah **ng generate component detail-alamat** pada terminal.

<img width="960" alt="5" src="https://user-images.githubusercontent.com/62325707/80117485-72cd8a80-85b1-11ea-852a-d4ca39a203aa.png">

Lalu kita akan membuat dialog konfirmasi hapus data. Konfirmasi ini dilakukan untuk menghapus data dan memastikan bahwa pengguna benar-benar akan menghapus data. **ng generate component dialog-konfirmasi**

## Membuat Dialog Edit Data

Dialog edit data ini sama saja dengan dialog membuat data baru. Oleh karna itu, menu EDIT pada list alamat akan kita buat pada tahap selanjutnya.

## Komunikasi Angular dengan Server

Angular ini sebagai salah satu framework MVC dalam membangun aplikasi web berbasis Javascript merupakan teknologi yang sangat populer dan memiliki keunggulan dalam dokumentasi yang terstruktur dan lengkap. Dokumentasinya sendiri merupakan sumber belajar utama yang dapat diakses oleh pengguna Angular, belum lagi dukungan relawan dan komunitas yang banyak sekali merilis e-book gratis tentang belajar Angular. Banyak juga website dan channel Youtube yang memberikan pelajaran gratis tentang Angular.

## Membuat API menggunakan Codeigniter

Pada tahap ini kalian akan menggunakan aplikasi xampp yang dapat membantu kalian membuat web service dengan mudah. sebelum melanjutkan ke tahap selanjutnya jangan lupa mengaktifkan xampp terlebih dulu. seperti gambar di bawah ini :

<img width="960" alt="6" src="https://user-images.githubusercontent.com/62325707/80117509-79f49880-85b1-11ea-9e32-915d6d53ac9d.png">

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

Kemudian kalian Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api. Seperti gambar di bawah ini :

<img width="960" alt="7" src="https://user-images.githubusercontent.com/62325707/80117540-837e0080-85b1-11ea-9fa0-962c3fd8679c.png">

Pastikan folder kalian rest-api, sebagai gambar di bawah ini :

<img width="960" alt="8" src="https://user-images.githubusercontent.com/62325707/80117566-8a0c7800-85b1-11ea-9a5a-e533c137e66d.png">

Kemudian kita membuat **api.service.ts** dengan menjalankan perintah berikut ini melalui terminal. **ng g service api**

pada browser Lalu jalankan Angular dan periksa Console pada browser. Klik bagian **Network **dan perhatikan gambar di bawah ini :

<img width="960" alt="9" src="https://user-images.githubusercontent.com/62325707/80117579-8d076880-85b1-11ea-82bb-6bd999a39441.png">

## Menampilkan Data Server

Pertama, Membuat Mysql database. Untuk melakukan hal ini, buatlah data pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama **buku_alamat.**

Kemudian coba buat data sample dengan mengeksekusi kode sql berikut ini: INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY',);

Maka hasilnya seperti gambar di bawah ini :

<img width="960" alt="10" src="https://user-images.githubusercontent.com/62325707/80117592-90025900-85b1-11ea-94a9-9cc874c267ae.png">

Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.

Selanjutnya buka file application/controllers/Api.php kode di atas itu merupakan contoh API yang siap digunakan. Kemudian buka di browser http://localhost/rest-api/index.php/api/data

Menampilkan Data pada Aplikasi Angular Pertama perbarui pada file **api.service.ts**

Lalu jalankan aplikasi Angular dan coba periksa apakah data alamat nya ada yang salah atau data yang sudah tersedia dengan memeriksa **Network** pada browser.

Kemudian perbarui file **app.component.html**

Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.

<img width="960" alt="12" src="https://user-images.githubusercontent.com/62325707/80117636-9db7de80-85b1-11ea-96d2-9425d1fae907.png">

## Menambahkan Data Baru

Fungsi **simpan(data)** akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class **Api.php**.

buka file **tambah-alamat.component.ts**.

MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi** simpan(data)**.

Kemudian buka file **tambah-alamat.component.html** dan sesuaikan kode.

Kita menggunakan **[(ngModel)]** untuk mengambil data input. Ada cara lain yaitu menggunakan FormBuilde Penyimpanan diletakkan pada tombol pada saat di klik yaitu dengan menjalankan fungsi **simpan(data)**. Kemudian tambahkan modul Form pada **app.module.ts**. yaitu import { FormsModule, ReactiveFormsModule } from '@angular/forms';

Membuat List Daftar Alamat Otomatis Diperbarui Buka file **app.compponent.ts **maka tambahkan dialog dengan perintah **this.dialogRef.close(true);**

## Menampilkan Data

Buka dialog detail data pada **file app.component.html**.

Kemudian buka file **app.component.ts** dan tambahkan Atribut **data:item** pada object **dialogRef **yang akan mengirimkan data item ke komponen dialog detail data.

Lalu bukalah file pada file **detail-alamat.component.ts** dan sesuaikan kode.

**{{data.nama}}** akan menampilkan variabel nama yang diperoleh dari list data dan nama atribut pada objek data merupakan nama atribut yang ada pada database.

## Memperbarui Data

Sesuaikan file **tambah-alamat.component.ts**

Variabel **data **akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Lalu jangan lupa memodifikasi file** app.component.ts** untuk fungsi **buatAlamat()**agar fungsi **simpan(data)** memiliki dua fungsi.

## Menghapus Data

Untuk menambahkan fungsi menghapus data, maka buka **file app.component.ts** dan sesuaikan.

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data pada file **app.component.html**

## Mendidtribusikan Aplikasi ke Website

Pertama buka cmd lalu tuliskan perintah sebagai berikut :

**ng build --base-href ./**

Maka Perintah tersebut akan menciptkan **dist** pada proyek Angular

<img width="960" alt="11" src="https://user-images.githubusercontent.com/62325707/80117623-98f32a80-85b1-11ea-963d-ef348d2dde1c.png">

Kemudian jangan lupa pindahkan isi folder tersebut pada folder **htdocs** pada **Xampp**. Pastikan nama folder pada **htdocs **adalah **buku-alamat**. Akses melalui browser dengan alamat **localhost/buku-alamat**.

<img width="960" alt="12" src="https://user-images.githubusercontent.com/62325707/80117636-9db7de80-85b1-11ea-96d2-9425d1fae907.png">





















