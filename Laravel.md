cara menjalankan server di laravel:

`php artisan serve`

cara membuat file baru di laravel:

`composer create-project --prefer-dist laravel/laravel namafolder`

cara membuat controller di laravel:

`php artisan make:controller namacontroller`

cara membuat controller di laravel:

`php artisan make:controller namacontroller --resource` (untuk membuat fungsi method CRUD)

cara membuat tabel di migrasi:

`php artisan make:migration create_students_table` (students adalah nama tabel, bersifat jamak)

cara membuat migrasi:

`php artisan migrate`

`php artisan migrate:rollback`(untuk menghapus tabel yang telah dibuat oleh php artisan migrate)

cara membuat models equep:

`php artisan make:model Student`

cara untuk membuat controller dan model dalam sekali ketik:

`php artisan make:controller namaController -r -m namaModel`