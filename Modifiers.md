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



## CASE Expression as a custom modifier
> Example: Show groups permissions depends on the group name.
```php
class SQLModifier extends SQLBaseModifier
{
  // ...
  public static function mod_permission(&$queryObject, $field) {
    parent::mod_case([
      "$ = 'admin'" => "'can do everything'",
      "$ = 'user'"  => "'can read only'",
      'default'     => "'can do nothing'",
    ], $queryObject, $field);
  }
  // ...
}
```
<pre>
groups {
  id,
  name,
  name@permission.<b>permission</b>
};
</pre>
| id | name  | permission        |
|----|-------|-------------------|
| 1  | admin | can do everything |
| 2  | user  | can read only     |
| 3  | guest | can do nothing    |