## Clear Cache in Laravel (Terminal)
Log in to the system running your Laravel application and open a terminal. Then navigate to your Laravel application code. Here you can issue the commands to clear cache as followings:

### Clear Application Cache
Run the following command to clear the application cache of the Laravel application.
```
php artisan cache:clear
```

### Clear Route Cache
To clear route cache of your Laravel application execute the following command from the shell.
```
php artisan route:cache
```
and then
```
php artisan route:clear
```

### Clear Configuration Cache
You can use config:clear to clear the config cache of the Laravel application.
```
php artisan config:cache
```
and then
```
php artisan config:clear
```

### Clear Compiled Views Cache
Also, you may need to clear compiled view files of your Laravel application. To clear compiled view files run the following command from the terminal.
```
php artisan view:cache
```
and then
```
php artisan view:clear
```

### To clear all Laravel's cache
Compiled views cleared!
Application cache cleared!
Route cache cleared!
Configuration cache cleared!
Compiled services and packages files removed!
Caches cleared successfully!
```
php artisan optimize:clear
```

### Reoptimized class loader:
```
php artisan optimize
```

## Manually clear compiled class
```
php artisan clear-compiled
```

## Clear Cache in Laravel (Browser)
Most of the shared hosting providers don’t provide SSH access to the systems. In that case, you can clear the Laravel cache by calling the URL in the browser. You can simply place the below code in your routes/web.php file of the Laravel application. Then access this URL in the browser to clear the cache of the Laravel application.
```php
Route::get('/clear-cache', function() {
    Artisan::call('cache:clear');
    return "Cache is cleared";
});
```

### In the browser:

instead of Artisan simply use
```
cache()->clear();
```