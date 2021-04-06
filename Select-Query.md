```php
User::find()->getRawSql();
```
```sql
select * from users
```

```php
User::find()->select(['id', 'name'])->getRawSql();
```
```sql
select users.id, users.name from users
```

```php
User::find()->select(['id' => 'uid', 'name' => 'uname'])->getRawSql();
```
```sql
select users.id as uid, users.name as uname from users
```