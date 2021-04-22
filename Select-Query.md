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
User::find()
        ->select([
          'id' => 'uid',
          'name'
        ])->getRawSql();
```
```sql
select users.id as uid, users.name from users
```
### Inline modifiers via SuQLModifier constructor
```php
User::find()
        ->select([
          'name',
          (new SuQLModifier('max'))->applyTo(['id' => 'max'])
        ])->getRawSql()
```
```sql
select users.name, max(users.id) as max from users
```
### Limit
```php
User::find()->limit(0, 3)->getRawSql();
```
```sql
select * from users limit 3
```
### Select raw expressions
```php
RawSuQL::find()->field('2 * 2')->getRawSql();
```
```sql
select 2 * 2
```
```php
User::find()->field('id')->raw('2 * 2')->getRawSql();
```
```sql
select users.id, 2 * 2 from users
```
[Next >](https://github.com/sagittaracc/suql/wiki/Join-Query)