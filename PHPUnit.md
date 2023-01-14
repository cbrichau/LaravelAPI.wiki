## What is it?

> _"PHPUnit is a programmer-oriented testing framework for PHP."_ [[source]](https://phpunit.de/)

## Setup

1. Install the package with `./vendor/bin/sail composer require phpunit/phpunit --dev` (in wsl terminal) or `composer require phpunit/phpunit --dev` (in the php container).

2. Create the `/app/.env.testing` file containing the details of the testing environment, including the test database:

```env
APP_ENV=testing

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=testing
DB_USERNAME=sail
DB_PASSWORD=password
```

3. Use the example tests (in `/app/app/tests/Unit/ExampleTest.php` and `/app/app/tests/Feature/ExampleTest.php`) to create your tests.

## Usage

Run the tests with `./vendor/bin/sail artisan test` (or [an alternative command](Cheatsheet#commands)).

The output should look like this:

| *Using the artisan command* |
|:--:|
| ![image](https://user-images.githubusercontent.com/47520641/208912786-3c9168e8-8e17-4efb-800a-52aa91f6433e.png) |

| *Using the phpunit command* |
|:--:|
| ![image](https://user-images.githubusercontent.com/47520641/208912984-173c23e4-19a5-472c-b25b-92a3f1abe9d0.png) |