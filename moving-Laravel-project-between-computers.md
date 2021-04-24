## to install all of the framework's dependencies.
```
composer install
```

## update
updates of your dependencies, it is possible for you to update the dependencies with the command below:
```
composer update
```

## Environment Based Configuration
* the .env file that exists at the root of your application.
* Rename or copy .env.example file to .env
* configure your environment variables based on your database
```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=admin
DB_PASSWORD=admin
```

## database
You may also seed your database using the migrate:fresh command in combination with the --seed option, which will drop all tables and re-run all of your migrations. This command is useful for completely re-building your database:
```
php artisan migrate:fresh --seed
```

## generate a new Application Key
```
php artisan key:generate
```

## to load class. Otherwise you will get an error saying the class cannot be found.
```
composer dump-autoload
```
or
```
composer dumpautoload
```

## Clear the old boostrap/cache/compiled.php
```
php artisan clear-compiled
```

## Updating composer to stable channel version.
```
composer self-update --stable
```