## Requirements:
* PHP >= 7.2.5
* BCMath PHP Extension
* Ctype PHP Extension
* Fileinfo PHP Extension
* JSON PHP Extension
* Mbstring PHP Extension
* OpenSSL PHP Extension
* PDO PHP Extension
* Tokenizer PHP Extension
* XML PHP Extension
* Composer has installed
* Apache has installed

## Installation Via Composer
If your computer already has PHP and Composer installed, you may create a new Laravel project by using Composer directly. After the application has been created, you may start Laravel's local development server using the Artisan CLI's serve command:
```
composer create-project laravel/laravel example-app

cd example-app

php artisan serve
```
or
```
composer create-project --prefer-dist laravel/laravel example-app

cd example-app

php artisan serve
```

## The Laravel Installer
Or, you may install the Laravel Installer as a global Composer dependency:
```
composer global require laravel/installer

laravel new example-app

cd example-app

php artisan serve
```

If you cannot run the Laravel, you can run this:
```
php -S localhost:8000 -t public
```

### Make sure to place Composer's system-wide vendor bin directory in your $PATH so the laravel executable can be located by your system. This directory exists in different locations based on your operating system; however, some common locations include:
```
macOS: $HOME/.composer/vendor/bin
Windows: %USERPROFILE%\AppData\Roaming\Composer\vendor\bin
GNU / Linux Distributions: $HOME/.config/composer/vendor/bin or $HOME/.composer/vendor/bin
```

## For Optimization on Production.
* Install application dependencies, such as the Laravel framework itself.
* If you run composer update in development and commit the `composer.lock` file to your repository, then `composer install` will install the exact same versions in production.
```
composer install --no-interaction --no-dev
```

## To install specific version of laravel try this command on terminal:
```
composer create-project --prefer-dist laravel/laravel:"5*" example-app
```
or 
```
composer create-project --prefer-dist laravel/laravel="^5*" example-app
```

Next Pages:

https://github.com/lpiaitdepok/awesome-laravel/wiki/Make-in-Laravel

https://github.com/lpiaitdepok/awesome-laravel/wiki/Database-1

https://github.com/lpiaitdepok/awesome-laravel/wiki/moving-Laravel-project-between-computers

https://github.com/lpiaitdepok/awesome-laravel/wiki/composer-command-list