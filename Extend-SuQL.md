### These methods ```max```, ```filterLike``` was done over modifiers:
```php
User::find()->max('id')->getRawSql();
```
```sql
select max(users.id) from users
```
```php
User::find()->filterLike('name', 'yuriy')->getRawSql();
```
```sql
select users.name from users where users.name like '%yuriy%'
```
```php
User::find()->filterLike('name', null)->getRawSql();
```
```sql
select users.name from users
```
### This ```div``` modifier was defined on my own
```php
User::find()->field('id', [
  'div' => [2]
])->getRawSql();
```
```sql
select users.id / 2 from users
```