### Select all the fields
```php
User::find()->getRawSql();
```
```sql
select * from users
```
### Select specific fields
```php
User::find()->select(['id', 'name'])->getRawSql();
```
```sql
select users.id, users.name from users
```
### Aliases for the fields
```php
User::find()->select(['id' => 'uid', 'name' => 'uname'])->getRawSql();
```
```sql
select users.id as uid, users.name as uname from users
```
### Select raw expressions
```php
RawSuQL::find()->field('2 * 2')->getRawSql();
```
```sql
select 2 * 2
```
```php
User::find()->field('id')->field('2 * 2')->getRawSql();
```
```sql
select users.id, 2 * 2 from users
```
[Next >](https://github.com/sagittaracc/suql/wiki/Join-Query)