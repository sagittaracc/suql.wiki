### Condition
```php
new SuQLCondition(
    new SuQLFieldName('users', 'id'),
    '$ > 0'
)
```
```sql
users.id > 0
```
### Expression
```php
new SuQLExpression(
    '$1 and $2',
    [
        new SuQLCondition(new SuQLFieldName('users', 'id'), '$ > 0'),
        new SuQLCondition(new SuQLFieldName('users', 'id'), '$ < 10'),
    ]
)
```
```sql
users.id > 0 and users.id < 10
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Use-your-own-placeholders)