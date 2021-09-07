## Configuration
.env file
or
config/database.php

## Read a database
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
DB::insert('insert into users (id, name) values (?, ?)', [1, 'Marc']);
```

## Insert a database
```
DB::table('users')->insert([
    'email' => 'kayla@example.com',
    'votes' => 0
]);
```

## Delete a database
```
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