```php
namespace app\model;

class FilterUserGroupView extends \PDOSuQL
{
  protected $dbname = 'test';
  public function view()
  {
    return User::find()
               ->field('id', [
                 'filter' => ['equal', ':uid']
               ])
             ->join(UserGroup::class)
             ->join(Group::class)
               ->field('*');
  }
}

```
### Filter by passing a value
```php
$query = FilterUserGroupView::find();
$data = $query->fetchAll([':uid' => 2]);
```
### Do not filter by passing null
```php
$query = FilterUserGroupView::find();
$data = $query->fetchAll([':uid' => null]);
```