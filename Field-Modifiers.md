### Using the group modifier to group by
```php
User::find()->join(UserGroup::class)
            ->join(Group::class)
                ->field('name')
                ->field(['name' => 'count'], [
                    'group',
                    'count',
                ])
                ->getRawSql();
```
```sql
select
  groups.name,
  count(groups.name) as count
from users
inner join user_group on users.id = user_group.user_id
inner join groups on user_group.group_id = groups.id
group by groups.name
```
### Using the where modifier to filter the data
```php
User::find()
        ->field('id', [
            'where' => ['$ mod 2 = 0']
        ])
        ->field(['name' => 'userName'])
        ->getRawSql();
```
```sql
select
    users.id,
    users.name as userName
from users
where users.id mod 2 = 0
```
### Using the filter modifier which filters data if it's not null
```php
User::find()
        ->field('name', [
          'filter' => ['like', 'yuriy']
        ])
        ->getRawSql();
```
```sql
select
    users.name
from users
where users.name like '%yuriy%'
```
```php
User::find()
        ->field('name', [
          'filter' => ['like', null]
        ])
        ->getRawSql();
```
```sql
select users.name from users
```
### Inline modifiers
```php
User::find()->field('id', function($ofield){
    $ofield->getOSelect()->addWhere("{$ofield->getField()} > 5");
})->getRawSql();
```
```sql
select users.id from users where users.id > 5
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Use-Views)
[Next >](https://github.com/sagittaracc/suql/wiki/Query-Modifiers)