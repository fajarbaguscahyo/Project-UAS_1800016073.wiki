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

