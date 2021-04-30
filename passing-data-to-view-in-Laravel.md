## Using view()
Write the below code in the ‘routes/web.php’ file.
```
Route::get('/', function()
{
    return view('greeting', array('name' => 'Taylor'));
});
```
or
```
Route::get('/', function () {
    return view('greeting', ['name' => 'Taylor']);
});
```