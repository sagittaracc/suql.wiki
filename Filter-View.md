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
    return UsersView::find()
             ->filter('uid', ['equal', ':uid'])
             ->filter('username', ['like', ':username'])
             ->filter('gid', ['equal', ':gid'])
             ->filter('group_name', ['like', ':group_name']);
  }
}
```
### Filter by passing a value
```php
$query = FilterUsersView::find();
$data = $query->fetchAll([':uid' => 1]);
```
### Do not filter by passing null
```php
$query = FilterUsersView::find();
$data = $query->fetchAll([':uid' => null]);
```