# Modifiers
To develop your own modifiers:
1. Include `dist/suql.phar` in your project
2. Define the `SQLModifier` class that has to be extended from the `SQLBaseModifier` class.
3. Define a public static function with the `mod_` prefix and then the name of the modifier.
> Example: Define a standart SQL function `min`
```php
class SQLModifier extends SQLBaseModifier
{
  public static function mod_min(&$queryObject, $field) {
    parent::default_handler('min', $queryObject, $field);
  }
}
```
> Example: When has the first user registered?
<pre>
users{
 registration@firstReg.<b>min</b>
};
</pre>
| firstReg            |
|---------------------|
| 2019-06-12 10:03:16 |