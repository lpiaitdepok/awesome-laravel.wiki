## to install all of the framework's dependencies.
```
composer install
```

## update
updates of your dependencies, it is possible for you to update the dependencies with the command below:
```
composer update
```

## 
Rename or copy .env.example file to .env

## database
You may also seed your database using the migrate:fresh command in combination with the --seed option, which will drop all tables and re-run all of your migrations. This command is useful for completely re-building your database:

php artisan migrate:fresh --seed

## 
```
php artisan key:generate
```