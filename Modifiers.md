# Modifiers
> Example: Define a standart SQL function `min`
```php
class SQLModifier extends SQLBaseModifier
{
  public static function mod_min(&$queryObject, $field) {
    parent::default_handler('min', $queryObject, $field);
  }
}
```