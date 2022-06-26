- `composer create-project laravel/laravel nama-project 8.6`

- setting database

- tambah field di **tabel user**, lihat file [disini](https://github.com/ihsanhaaa/google-login-auth/wiki/table-user)

- tambah dimodel user, lihat file [disini](https://github.com/ihsanhaaa/google-login-auth/wiki/model-user)

- `php artisan make:seeder AdminUserSeeder`, kemudian tambahkan coding [berikut](https://github.com/ihsanhaaa/google-login-auth/wiki/AdminUserSeeder.php)

- kemudian tambahkan coding [berikut](https://github.com/ihsanhaaa/google-login-auth/wiki/DatabaseSeeder.php) di file **DatabaseSeeder.php**

- `php artisan migrate:fresh --seed`

- tambahkan code [berikut](https://github.com/ihsanhaaa/google-login-auth/wiki/.env) pada baris paling bawah di file .env


