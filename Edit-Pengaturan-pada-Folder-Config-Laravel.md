## app.php
sekarang coba edit pengaturan pada folder config laravel:
1. Masuk ke folder laravel, cari folder config > file app.php 
2. Klik kanan pada file app.php lalu pilih edit
3. Cari bagian URL, biasanya masih tertulis https://localhost
4. Ganti URL tersebut dengan nama domain Anda, lalu simpan.

## database.php
Setelah selesai mengedit file app.php, ada satu file lagi yang perlu Anda edit: 
1. Cari folder config > file database.php 
2. Klik kanan file tersebut dan pilih edit
3. Cari baris database, username, dan password dan ganti datanya sesuai database yang Anda buat untuk laravel.

## .htaccess
Pasang File .htaccess pada Folder Laravel 
1. Coba cek apakah file .htaccess sudah terpasang di folder laravel Anda? Jika belum, Anda perlu menambahkannya. Begini caranya: 
2. Buat file dengan nama .htaccess
3. Klik kanan pada file tersebut, lalu pilih edit
4. Masukkan kode script berikut ini:
```
<IfModule mod_rewrite,c>
RewriteEngine On 
RewriteRule ^(.*)$ public/$1 [L] 
</IfModule>
```
5. Simpan hasil kode script tersebut 