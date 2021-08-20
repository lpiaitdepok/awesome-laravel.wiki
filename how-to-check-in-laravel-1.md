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
```

## display the domain, method, URI, name, action and middleware for the routes it includes in the generated table.
```
php artisan route:list
```

## display composer configuration
```
composer config --list --global
```

## display composer package path / find Composer's global installation path
```
composer global show
```
or
```
composer global about
```