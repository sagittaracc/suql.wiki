```php
User::find()
        ->field('id', [
          'asc' => []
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