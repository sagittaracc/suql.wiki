### Fetch from a table
```php
namespace app\model;

class Product extends \PDOSuQLTable
{
  protected $driver = 'mysql';
  protected $dbname = 'store';

  public function table()
  {
    return 'products';
  }
}
```
```php
Product::find()->fetch();
```
### Fetch from a view
```php
namespace app\model;

class UsersView extends \PDOSuQLView
{
  protected $dbname = 'test';

  public function view()
  {
    return User::find()
               ->field(['id' => 'uid'])
               ->field(['login' => 'username'])
             ->join(UserGroup::class)
             ->join(Group::class)
               ->field(['id' => 'gid'])
               ->field(['name' => 'groupname']);
  }
}
```
```php
UsersView::find()->fetch();
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Extend-SuQL)
[Next >](https://github.com/sagittaracc/suql/wiki/Insert-Query)