# Setting Project

- `composer create-project laravel/laravel nama-project 8.6`

- setting database

- tambah field di **tabel user**, lihat file [disini](https://github.com/ihsanhaaa/google-login-auth/wiki/table-user)

- tambah dimodel user, lihat file [disini](https://github.com/ihsanhaaa/google-login-auth/wiki/model-user)

- `php artisan make:seeder AdminUserSeeder`, kemudian tambahkan coding [berikut](https://github.com/ihsanhaaa/google-login-auth/wiki/AdminUserSeeder.php)

- kemudian tambahkan coding [berikut](https://github.com/ihsanhaaa/google-login-auth/wiki/DatabaseSeeder.php) di file **DatabaseSeeder.php**

- `php artisan migrate:fresh --seed`

- tambahkan code [berikut](https://github.com/ihsanhaaa/google-login-auth/wiki/.env) pada baris paling bawah di file **.env**

- kemudian di copy juga di file **.env.example**, tapi semua isiannya di kosongkan

# Install Breeze

- `composer require laravel/breeze --dev`

- `php artisan breeze:install`

- `npm install && npm run dev`

- `php artisan migrate`

- setelah itu maka akan banyak muncul file baru, selanjutnya kita ubah isi dalam file \resources\views\layouts\app.blade.php menjadi sebagai [berikut](https://github.com/ihsanhaaa/google-login-auth/wiki/app.blade.php)

- selanjutnya modif file auth.php di login-google-auth\routes\auth.php, tambahkan code [berikut](https://github.com/ihsanhaaa/google-login-auth/wiki/auth.php)

- `php artisan make:controller UserController`, kemudian tambahkan code [berikut](https://github.com/ihsanhaaa/google-login-auth/wiki/UserController.php)

- buat file dengan nama **login.blade.php** dan buat folder baru dengan nama **login** pada folder **auth**, atau di /login-google-auth\resources\views\auth\user\login.blade.php

# Install Socialite

- `composer require laravel/socialite`

- konfigurasi file login-google-auth\config\services.php, sebagai [berikut](https://github.com/ihsanhaaa/google-login-auth/wiki/services.php)

- 

