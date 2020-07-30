# Initialization

Before using the library, you need to create an instance of the `ApiClient` class. The setting is to pass one a region of two variants `RU` or `EN` to the constructor of this class.

Example of usage 

Import Composer dependencies:
```php
require __DIR__ . '/vendor/autoload.php';
```

- in the `RU` region:

  By default, the `RU` region is set.

  ```php
  $client = new Warface\ApiClient(); // or $client = new Warface\ApiClient(RequestController::REGION_RU);
  ```
- in the `EN` region:
  ```php
  $client = new Warface\ApiClient(RequestController::REGION_EN);
  ```
# Methods


