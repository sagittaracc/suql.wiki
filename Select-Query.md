```php
User::find()->getRawSql();

// select * from users
```

```php
User::find()->select(['id', 'name'])->getRawSql();

// select users.id, users.name from users
```

```php
User::find()->select(['id' => 'uid', 'name' => 'uname'])->getRawSql();

// select users.id as uid, users.name as uname from users
```