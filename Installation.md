# Installation
1. Pada root folder, jalankan perintah
```bash
composer require itmm/sso
```
2. Tambahkan `Itmm\Sso\SsoServiceProvider::class,` pada `app.php`
```bash
'providers' => [
    ...
    Itmm\Sso\SsoServiceProvider::class,
];
```
3. Jalankan perintah `composer dump-autoload atau composer du` pada command line
4. Publish komponen package menggunakan perintah
```bash
php artisan vendor:publish --tag=sso-components --force
```
5. Tambahkan `'verified.sso' => \App\Http\Middleware\VerifySso::class,` pada `app/Http/Kernel.php`
```bash
protected $routeMiddleware = [
    ...
    'verified.sso' => \App\Http\Middleware\VerifySso::class,
];
```
6. Pada file `.env` tambahkan parameter berikut
```bash
JWT_KEY="[jwt key]"
SSO_URL=[sso-url]:[sso-port]
```
7. Jalankan perintah `php artisan optimize:clear`
