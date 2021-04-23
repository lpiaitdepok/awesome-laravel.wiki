## list all available commands
```
php artisan
```

## description for details about a command, like usage and what options it accepts, you can run
```
php artisan help [command]
```

## check database migrate status
```
php artisan migrate:status
```

## Run the command while specifying the database connection name.
```
php artisan migrate:status --database=mysql
```

## Run the command while specifying the migrations path.
```
php artisan migrate:status --path=database/migrations

## 
```
php artisan route:list
```
```