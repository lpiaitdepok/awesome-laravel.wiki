# public path:
```
{{ url('/') }}/
```

laravel helper function_path.
```
// Path to the project's root folder    
echo base_path();

// Path to the 'app' folder    
echo app_path();        

// Path to the 'public' folder    
echo public_path();

// Path to the 'storage' folder    
echo storage_path();

// Path to the 'storage/app' folder    
echo storage_path('app');
```

using the URL facade and calling the asset method
```
{{ URL::asset('file name.extension') }}
```

