```php
User::find()
        ->field('id', [
          'asc'
        ])
        ->field('name')
        ->getRawSql();
```
```sql
select
    users.id,
    users.name
from users
order by users.id asc
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Select-Query)
[Next >](https://github.com/sagittaracc/suql/wiki/Use-Views)