```php
namespace app\model;

use \PDOSuQL;

class Product extends PDOSuQL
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
[< Prev](https://github.com/sagittaracc/suql/wiki/Extend-SuQL)
[Next >](https://github.com/sagittaracc/suql/wiki/Insert-Query)