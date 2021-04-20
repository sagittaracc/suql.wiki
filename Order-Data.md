```php
User::find()
        ->orderBy([
          'id' => 'asc',
          'name' => 'desc'
        ])
        ->getRawSql();
```
```sql
select
    users.id,
    users.name
from users
order by users.id asc, users.name desc
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Query-Modifiers)
[Next >](https://github.com/sagittaracc/suql/wiki/Functions)