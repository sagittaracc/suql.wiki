```php
User::find()->distinct()->field('name')->getRawSql();
```
```sql
select distinct users.name from users
```