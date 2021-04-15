### Insert Query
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
[< Prev](https://github.com/sagittaracc/suql/wiki/Fetch-data-from-databases)
[Next >](https://github.com/sagittaracc/suql/wiki/Execute-queries)