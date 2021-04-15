### Insert Query (Just a raw query) - extend the model from \SuQL
```php
$user = new User([
    'id' => 1,
    'name' => 'Yuriy',
]);

$user->getRawSql();
```
```sql
insert into users (id,name) values (1,'Yuriy')
```
### Insert with placeholder
```php
$user = new User(['id', 'name']);

$user->getRawSql();
```
```sql
insert into users (id,name) values (:id,:name)
```
### Safe insert - extend the model from \PDOSuQL
```php
$user = new UserDb([
    'id' => 0,
    'login' => 'user'
]);

$user->save();
```