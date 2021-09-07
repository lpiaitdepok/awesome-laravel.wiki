you should include a hidden CSRF token field in the form so that the CSRF protection middleware can validate the request. You may use the @csrf Blade directive to generate the token field:
```
<form method="POST" action="/profile">
    @csrf

    ...
</form>
```