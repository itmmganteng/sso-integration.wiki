# Penggunaan middleware
untuk menggunakan middleware sso, tambahkan middleware pada route
```php
Route::middleware(['verified.sso'])->group(function(){
    //code
});
```