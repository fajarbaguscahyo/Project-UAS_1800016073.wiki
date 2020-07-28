Welcome to the Project-UAS_1800016073 wiki!
*Membuat Aplikasi Angular
Pastikan PC/Komputer sudah terinstall NodeJS dan Angular.

Membuat project baru Angular, bukalah Command Prompt (CMD) lalu ketikkan ng new (tekwebuas). Pada saat akan proses pembuatan project akan muncul pertanyaan Would you like to add Angular routing? (y/N) maka ketik y lalu enter, untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.

Kemudian akan muncul pertanyaan Which stylesheet format would you like to use? maka pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS.

dengan menggunakan perintah (ng new nama tekwebuas)


*Setelah itu masuk kedalam folder aplikasi Angular dengan menuliskan perintah cd project-uas dan untuk menjalankan project maka ketiklah perintah ng s --open untuk membuka localhostnya

*untuk membuat aplikasi, terlebih dahulu kita harus paham struktur file pada Angular
*app-routing-module.ts untuk mengatur navigasi.
app.component.css untuk membuat style desain user interface
app.component.html untuk membuat desain user interface.
app.component.spec.ts
app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
app.module.ts adalah file utama aplikasi untuk mengatur library-libary

*perintah ng add @angular/material, untuk material desain dapat diakses 
*Buatlah folder dalam app dengan nama material lalu didalamnya buatlah file bernama material.ts dan isi dengan kode berikut.
berikut merupakan isi lengkap dari  file app.module.ts dan import modul-modul material design.
*tambahkan folder
*Mengatur Router

mengatur routing untuk semua halaman. Setiap aplikasi dijalankan maka sebenarnya secara default akan mengarah ke halaman app.component.ts. Oleh sebab itu, file HTML terkait yakni app.component.html akan menjadi kontainer utama aplikasi
*Halaman akan diarahkan ke path login jika tidak ada path yang terdeteksi. Sementara itu, path login akan mengarah ke komponen LoginComponent. Sehingga secara default halaman yang terbuka adalah halaman login. Karena router ini dimasukkan dalam module AppModule maka itu artinya halaman login.component.html akan ditampilkan didalam yang berada didalam app.component.ts. 
![uas3](https://user-images.githubusercontent.com/62321614/88675475-2f853980-d115-11ea-81f8-2d43da3c0899.PNG)
![app routimg modul  ts](https://user-images.githubusercontent.com/62321614/88675485-314efd00-d115-11ea-8266-9344d61d2f5d.PNG)
![componentmaterial](https://user-images.githubusercontent.com/62321614/88675488-32802a00-d115-11ea-993a-1d9ef5516911.PNG)
![Componenttambahdata html](https://user-images.githubusercontent.com/62321614/88675493-3318c080-d115-11ea-9cf8-4bd5e1d61562.PNG)
![gambaruas1](https://user-images.githubusercontent.com/62321614/88675505-34e28400-d115-11ea-87f7-bca1d4953de7.PNG)
![hasil2](https://user-images.githubusercontent.com/62321614/88675509-357b1a80-d115-11ea-981f-b9abb4d62f67.PNG)
![hasilUAS](https://user-images.githubusercontent.com/62321614/88675517-36ac4780-d115-11ea-9ce8-3806fe4b9d0a.PNG)
![login component html](https://user-images.githubusercontent.com/62321614/88675521-3744de00-d115-11ea-8808-a9cd515d32e1.PNG)
![tambah data  ts](https://user-images.githubusercontent.com/62321614/88675528-37dd7480-d115-11ea-9e79-1c7b920706bc.PNG)
![uas1](https://user-images.githubusercontent.com/62321614/88675530-38760b00-d115-11ea-97b0-5d2388036606.PNG)
![uas2](https://user-images.githubusercontent.com/62321614/88675533-39a73800-d115-11ea-8256-0a0b4fff56a9.PNG)

