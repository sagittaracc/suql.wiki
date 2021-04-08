```php
User::find()
        ->field('id', [
          'max'
        ])
        ->getRawSql();
```
```sql
select max(users.id) from users
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Order-Data)
[Next >](https://github.com/sagittaracc/suql/wiki/Extend-SuQL)