- Create a View
```php
namespace app\model;

class UsersView extends \PDOSuQL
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
### Filter by passing a value or null to not filter
```php
$query = UsersView::find()
             ->filter('uid', ['equal', ':uid'])
             ->filter('username', ['like', ':username'])
             ->filter('gid', ['equal', ':gid']);
             ->filter('groupname', ['like', ':groupname']);

$data = $query->fetchAll([
    ':uid' => 1,
    ':username' => null,
    ':gid' => null,
    ':groupname' => null,
]);
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Field-Modifiers)
[Next >](https://github.com/sagittaracc/suql/wiki/Query-Modifiers)