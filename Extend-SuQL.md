### Extend the ```User``` model
```php
namespace app\model;

use \SuQL;

class User extends \SuQL
{
  // Use owr own modifiers
  protected function modifierList()
  {
    return array_merge(
      parent::modifierList(),
      [
        'SQLUserNameModifier',
      ]
    );
  }

  // ...

  // Find only users which was registered today
  public function new()
  {
    $this->field('*');
    $this->field('register', [
      'where' => ['DATE($) = CURDATE()'],
    ], false);

    return $this;
  }
}
```
### Extend modifiers
```php
class SQLUserNameModifier
{
  // User's name with the capital letter
  public static function mod_ucname($ofield, $params)
  {
    $ofield->setField("CONCAT(UCASE(LEFT({$ofield->getField()}, 1)), SUBSTRING({$ofield->getField()}, 2))");
  }
}
```
### Using
```php
User::find()->new()->getRawSql();
```
```sql
select users.* from users where DATE(users.register) = CURDATE()
```
```php
User::find()->field(['name' => 'user_name'], [
    'ucname'
])->getRawSql();
```
```sql
select CONCAT(UCASE(LEFT(users.name, 1)), SUBSTRING(users.name, 2)) as user_name from users
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Functions)
[Next >](https://github.com/sagittaracc/suql/wiki/Fetch-data-from-databases)