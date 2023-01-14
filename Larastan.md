## What is it?

> _"Larastan focuses on finding errors in your code. It catches whole classes of bugs even before you write tests for the code."_ [[source]](https://github.com/nunomaduro/larastan)

> _"Larastan is a [phpstan](https://github.com/phpstan/phpstan) wrapper for Laravel."_ [[source]](https://madewithlaravel.com/larastan)

## Setup

1. Install the package with `./vendor/bin/sail composer require nunomaduro/larastan --dev` (in wsl terminal) or `composer require nunomaduro/larastan --dev` (in the php container).

2. Create the `/app/app/phpstan.neon` file containing the paths to include in the analysis, and the analysis' strictness (level=0-9):

```
includes:
  - ./vendor/nunomaduro/larastan/extension.neon

parameters:
  paths:
    - app/
    - database/factories
    - database/seeders
    - routes
    - tests
  level: 9
```

## Usage

Execute the analysis with `./vendor/bin/phpstan analyze` (in the php container).

The output should look like this:

![image](https://user-images.githubusercontent.com/47520641/208913809-1dd8707f-0577-4f66-8eb2-32a0502aecb7.png)
