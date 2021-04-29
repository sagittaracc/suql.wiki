### Using the group modifier to group by
```php
User::find()->join(UserGroup::class)
            ->join(Group::class)
                ->groupBy('name')
                ->countBy(['name' => 'count'])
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
#### Raw WHERE
```php
User::find()
        ->select(['id', 'name'])
        ->where('id mod 2 = 0')
        ->getRawSql();
```
```sql
select
    users.id,
    users.name
from users
where id mod 2 = 0
```
#### Using Equal modifier
```php
User::find()
        ->select(['id', 'name'])
        ->where([
          'id' => 1,
          'name' => 'users',
        ])
        ->getRawSql(),
```
```sql
select users.id, users.name from users where users.id = 1 and users.name = 'users'
```
#### Using custom modifier
```php
User::find()
        ->select(['id', 'name'])
        ->where(['id', 'greater', [1]])
        ->getRawSql(),
```
```sql
select users.id, users.name from users where users.id > 1
```
### Using the filter modifier which filters data if it's not null
```php
User::find()
        ->filter('name', ['like', 'yuriy'])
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
        ->filter('name', ['like', null])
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
### CASE WHEN Operator
```php
public static function mod_test_case($ofield, $params)
{
    $table = $ofield->getTable();
    $field = $ofield->getField();
    $fieldName = new SuQLFieldName($table, $field);
    $anotherFieldName = new SuQLFieldName('groups', 'id');

    SuQLCaseModifier::parse([
        [
            [$fieldName, '$ = 1'],
            'admin',
        ],
        [
            [$fieldName, '$ = 2'],
            'user',
        ],
        [
            '$1 and $2' => [
                [$fieldName, '$ > 3'],
                [$anotherFieldName, '$ < 10', '%t.%n']
            ],
            'guest'
        ],
        [
            'nobody'
        ]
    ], $ofield, $params);
}
/**
 * Somewhere in your code you use that modifier like this
 */
 User::find()->field('id', ['test_case'])->getRawSql()
```
```sql
select case
           when users.id = 1 then 'admin'
           when users.id = 2 then 'user'
           when users.id > 3 and groups.id < 10 then 'guest'
           else 'nobody'
       end
from users
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Use-Views)
[Next >](https://github.com/sagittaracc/suql/wiki/Filter-View)