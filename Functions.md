```php
User::find()
        ->field('id', [
          'max' => []
        ])
        ->getRawSql();
```
```sql
select max(users.id) from users
```