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
[< Prev](https://github.com/sagittaracc/suql/wiki/Select-Query)
[Next >](https://github.com/sagittaracc/suql/wiki/Use-Views)