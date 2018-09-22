Welcome to the PasswordValidator-Package wiki!

## Usecase
Validate the password on Laravel such as

* Is there atleast a Uppercase letter
* Is there atleast a Lowercase letter
* Is there atleast a Digit

## Installation
Assume you have all dependency

run this command `composer require prokawsar/password-validator`

> Currently auto-discovery feature is not working

So you have to add  `  prokawsar\PasswordValidator\PasswordValidatorServiceProvider::class
` in `config/app.php` file in provider section


