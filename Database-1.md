## Configuration
.env file
or
config/database.php

## Read a database ( Query Builder - Laravel 8 )
use Illuminate\Support\Facades\DB;

$users = DB::select('select * from users');

foreach ($users as $user) {
    echo $user->name;
}

## Update a database
```
use Illuminate\Support\Facades\DB;
```
```
$affected = DB::table('users')
              ->where('id', 1)
              ->update(['votes' => 1]);
```

## Insert a database
```
use Illuminate\Support\Facades\DB;
DB::table('users')->insert([
    'email' => 'kayla@example.com',
    'votes' => 0
]);
```

## Delete a database
```
use Illuminate\Support\Facades\DB;
DB::table('users')->delete();

DB::table('users')->where('votes', '>', 100)->delete();
```

## effectively re-creates your entire database:
```
php artisan migrate:refresh
```

## Refresh the database and run all database seeds...
```
php artisan migrate:refresh --seed
```