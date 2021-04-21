### Execute Select queries
#### Fetch all
```php
UserDb::find()
    ->select(['id', 'login', 'password', 'role'])
    ->where(['id', 'equal', [1]])
    ->fetchAll();
```
#### Fetch one
```php
UserDb::find()->field('id', ['greater' => [1]])->fetchOne();
```
### Execute Insert queries
```php
$user = new UserDb([
    'id' => 0,
    'login' => 'user'
]);
$user->save();
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Insert-Query)
[Next >](https://github.com/sagittaracc/suql/wiki/Compatibility-with-other-frameworks)