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
[< Prev](https://github.com/sagittaracc/suql/wiki/Select-Query)
[Next >](https://github.com/sagittaracc/suql/wiki/Use-Views)