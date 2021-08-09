Laravel: 8 (may compatible in other version)

url helper
```
use Illuminate\Routing\UrlGenerator

// Get the current URL without the query string...
echo url()->current();

// Get the current URL including the query string...
echo url()->full();

// Get the full URL for the previous request...
echo url()->previous();
```

## Each of these methods may also be accessed via the URL facade:
```
use Illuminate\Support\Facades\URL;

echo URL::current();
```

Generating a URL inside view
```
{{ url('index') }}
```
or for name routing
```
// edit on \routes\web.php
Route::get('/', function() { 
})->name('index');
// edit on \resources\views\*.blade.php
<a href="{{ route('index') }}">Index</a>
```

Next page:

https://github.com/lpiaitdepok/awesome-laravel/wiki/URL-2

https://github.com/lpiaitdepok/awesome-laravel/wiki/passing-data-to-view-in-Laravel