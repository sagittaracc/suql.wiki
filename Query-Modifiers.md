```php
User::find()->join(UserGroup::class)
            ->join(Group::class)
                ->field('name')
                ->field(['name' => 'count'], [
                    'group' => [],
                    'count' => [],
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