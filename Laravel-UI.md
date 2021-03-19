`composer require laravel/ui`

`php artisan ui vue --auth`

Custom Halaman Dashboard

silahkan menuju `app > http > controller > providers > RouteServiceProvider.php`

untuk mengubah route dari halaman loginnya

   `public const DASHBOARD = '/dashboard';`

selanjutnya ubah pada loginController, sesuaikan dengan nama yang di ubah tadi

   `protected $redirectTo = RouteServiceProvider::DASHBOARD;`

Custom Halaman Login

Masuk ke `vendor > laravel > ui auth-backend > AuthenticatesUsers.php`

   `return view('auth.login');`




