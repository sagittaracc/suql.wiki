```php
User::find()->distinct()->field('name')->getRawSql();
```
```sql
select distinct users.name from users
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Select-Query)
[Next >](https://github.com/sagittaracc/suql/wiki/Use-Views)