The `Decimal` class has been created to make easier handling large numbers inside financial applications without precision loss.

## Import

To import the `Decimal` class, you must add the following line in the header of your PHP script:
```php
use \Litipk\BigNumbers\Decimal as Decimal;
```

## Constructors

The `Decimal` class provides many static constructors.

### From any given value:
The most generic constructor, but also the slowest one.
```php
Decimal::create($value, $scale=null)
```
 * `$value` : Any PHP native variable that represents a number.
 * `$scale` : The precision we want (measured in number of digits behind the fixed point).

### From Integers
```php
Decimal::fromInteger($intValue, $scale=null)
```

### From Floating Point Numbers
```php
Decimal::fromFloat($fltValue, $scale=null)
```

### From Strings
```php
Decimal::fromString($strValue, $scale=null)
```

### From other Decimal objects
Constructs a new Decimal object based on a previous one, but changing it's $scale property.
```php
Decimal::fromDecimal(Decimal $b, $scale=null)
```

## Binary Operators
Remember that all `Decimal` objects are immutable, all operators return new instances rather than modify the object that called the method.

### Addition
```php
// c = a + b
$c = $a->add($b, $scale); // $a and $b are Decimal objects. $scale is optional (positive integer).
```

### Subtraction
```php
// c = a - b
$c = $a->sub($b, $scale); // $a and $b are Decimal objects. $scale is optional (positive integer).
```

### Multiplication
```php
// c = a · b
$c = $a->mul($b, $scale); // $a and $b are Decimal objects. $scale is optional (positive integer).
```

### Division
```php
// c = a / b
$c = $a->div($b, $scale); // $a and $b are Decimal objects. $scale is optional (positive integer).
```

### Pow
```php
// c = a^b
$c = $a->pow($b, $scale); // $a and $b are Decimal objects. $scale is optional (positive integer).
```

If `$b` is 0.5 then is preferable to use the `sqrt` method rather than the `pow` method.

### Comparisons

## Unary Operators

### Square Root
```php
$b = $a->sqrt($scale); // $scale is optional (positive integer).
```

### Logarithms
Logarithm with base 10:
```php
$b = $a->log10($scale); // $scale is optional (positive integer).
```

### Sign Operations
Absolute value (in this case,the number with positive sign):
```php
$b = $a->abs();
```

Additive inverse (sign change):
```php
$b = $a->additiveInverse();
```

### "Rounding"
Classic rounding, finding the closest number with given number of decimal digits:
```php
$b = $a->round($scale); // Scale is optional (0 by default, must be a positive integer).
```

Floor. Finds the closest number with given decimal digits (specified by `$scale`) discarding the ones above the given number:
```php
$b = $a->floor($scale); // Scale is optional (0 by default, must be a positive integer).
```

Ceil. Finds the closest number with given decimal digits (specified by `$scale`) discarding the ones below the given number:
```php
$b = $a->ceil($scale); // Scale is optional (0 by default, must be a positive integer).
```

## Property Getters

TODO

## PHP's Native Types Interaction

