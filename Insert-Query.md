### Insert values
```php
$user = new User();

$user->insert([
    'id' => 1,
    'name' => 'Yuriy',
])->getRawSql();
```
```sql
insert into users (id,name) values (1,'Yuriy')
```
### Insert with placeholder
```php
$user = new User();

$user->insert(['id', 'name'])->getRawSql();
```
```sql
insert into users (id,name) values (:id,:name)
```