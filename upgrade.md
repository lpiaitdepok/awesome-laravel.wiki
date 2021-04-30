## upgrade composer
composer self-update --stable

## downgrade composer
composer self-update --1

## upgrade package
composer update laravel/framework

## update all package from prefer source
```
composer update --prefer-source
composer dump-autoload
```