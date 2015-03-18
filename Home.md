## Requirements

Litipk PHP BigNumbers supports PHP 5.3.x, 5.4.x, 5.5.x, and 5.6.,x
but also Facebook's [HHVM](http://www.hhvm.com). In any case, we recommend to use the latest PHP versions or HHVM.

## Install Instructions

You can install this library using [Composer](http://getcomposer.org/).

To install it via Composer, just write in the require block of your
composer.json file the following text:

```json
{
    "require": {
        "litipk/php-bignumbers": "0.7.0"
    }
}
```

## First Usage Examples

```php
<?php

  use \Litipk\BigNumbers\Decimal as Decimal;

  /**
   * There are many ways to create Decimal objects.
   */
  $ten = Decimal::fromInteger(10);
  $two = Decimal::fromString('2.0');

  /**
   * At this moment there are few binary operators
   * that we can use with Decimal objects:
   */
  $twenty = $ten->mul($two);
  $fifty = $twenty->add(Decimal::fromFloat(30.));

  /**
   * There are many unary operators too:
   */
  $five  = Decimal::fromInteger(-5)->abs();
  $five->additiveInverse()->equals(Decimal::fromInteger(-5)); // returns true

  /**
   * You can check many properties of your numbers:
   */
  $zero = Decimal::fromInteger(0);
  $zero->isZero(); // Returns true
?>
```

## Importing the Litipk\BigNumbers classes

Because Litipk\BigNumbers is distributed through [Composer](https://getcomposer.org) and follows the [PSR-4](http://www.php-fig.org/psr/psr-4/) standard, it uses classes autoloading. If you don't know how to use it, you should read this [section](https://getcomposer.org/doc/01-basic-usage.md#autoloading) of Composer's documentation.

The public classes in the library are:
 * `Decimal` : With this class you can create numbers with arbitrary precision.
 * `InfiniteDecimal` : With this class you can deal with infinite values.
 * `NumConstants` :  If you need using important numerical constants, this class will help you.

To import a specific class, you must add the following line in the header of your PHP script (Change `ClassName` with one of the listed public classes):
```php
use \Litipk\BigNumbers\ClassName as ClassName;
```

