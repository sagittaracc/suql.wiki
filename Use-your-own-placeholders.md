This motherfucking framework generates placeholders by itself but just in case you have to use your own placeholders because it requires another framework you also use you can do it like this:

```php
User::find()
        ->field('id', [
          'greater' => [new SuQLPlaceholder('id')]
        ])
        ->getRawSql(),
```
```sql
select users.id from users where users.id > :id
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Complex-WHERE-Conditions)
[Next >](https://github.com/sagittaracc/suql/wiki/Expressions-and-Conditions)