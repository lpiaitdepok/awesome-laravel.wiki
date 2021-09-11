## Controller
```
php artisan make:controller controller_name
```
output
```
app\Http\Controllers\controller_name.php
```
## Resources
php artisan make:controller controller_name --resource

* index()
* create()
* store()
* show()
* edit()
* update()
* destroy()

## Model dan Migration
```
php artisan make:model model_name --migration
```
output
```
app\Models\model_name.php
and
database\migrations\timestamp_create_model_names_table.php
```

## Login
```
php artisan make:auth
```

## make seeder
```
php artisan make:seeder UserSeeder
```