To clear all the cached packages.
```
composer [clearcache|clear-cache|cc]
```
Remove any specific package from your composer.json file.
```
composer remove vendor-name/package-name
```
Show a list of the packages installed with their version number.
```
composer show
```
# alias
```
composer info
```
List of packages installed, provided by the vendor.
```
composer show 'guzzlehttp/*'
```
Downloads and installs all the libraries and dependencies outlined in the composer.lock file.

If the file does not exist it will look for composer.json and do the same, creating a composer.lock file.
```
composer install
```