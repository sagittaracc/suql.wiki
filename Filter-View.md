- Create a View
```php
namespace app\model;

use \SuQL;

class UsersView extends SuQL
{
  public function view()
  {
    return User::find()
               ->field(['id' => 'uid'])
               ->field(['login' => 'username'])
             ->join(UserGroup::class)
             ->join(Group::class)
               ->field(['id' => 'gid'])
               ->field(['name' => 'group_name']);
  }
}
```
- Create a View to define how we are going to filter it
```php
namespace app\model;

class FilterUsersView extends \PDOSuQL
{
  protected $dbname = 'test';
  public function view()
  {
    return UsersView::find();
  }

  public function normalize()
  {
    $this->setCurrentModel(UsersView::class)
         ->filter('uid', ['equal', ':uid'])
         // ->filter('username', ['like', ':username'])
         ->filter('gid', ['equal', ':gid']);
         // ->filter('groupname', ['like', ':groupname']);

    return $this;
  }
}
```
### Filter by passing a value or null to not filter
```php
$query = FilterUsersView::find()->normalize();
$data = $query->fetchAll([
   ':uid' => null,
   ':username' => null,
   ':gid' => null,
   ':groupname' => null,
]);
```