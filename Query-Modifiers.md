```php
User::find()->distinct()->field('name')->getRawSql();
```
```sql
select distinct users.name from users
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Field-Modifiers)
[Next >](https://github.com/sagittaracc/suql/wiki/Order-Data)