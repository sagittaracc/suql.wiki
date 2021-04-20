- Create a View
```php
namespace app\model;

class UsersView extends \PDOSuQL
{
  public function view()
  {
    return User::find()
               ->select([
                 'id' => 'uid',
                 'login' => 'username'
               ])
             ->join(UserGroup::class)
             ->join(Group::class)
               ->select([
                 'id' => 'gid',
                 'name' => 'group_name'
               ]);
  }
}
```
### Filter by passing a value or null to not filter
```php
$query = UsersView::find()
             ->filter('uid', ['equal', 1])
             ->filter('username', ['like', null])
             ->filter('gid', ['equal', null]);
             ->filter('groupname', ['like', null]);

$data = $query->fetchAll();
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Field-Modifiers)
[Next >](https://github.com/sagittaracc/suql/wiki/Query-Modifiers)