### Join Tables
```php
User::find()->join(UserGroup::class)
            ->join(Group::class)
            ->getRawSql();
```
```sql
select * from users
inner join user_group on users.id = user_group.user_id
inner join groups on user_group.group_id = groups.id
```

### Join with a View
```php
User::find()->join(UserGroupView::class)->getRawSql();
```
```sql
select * from users
inner join (
  select * from users
  inner join user_group on users.id = user_group.user_id
  inner join groups on user_group.group_id = groups.id
) app_model_UserGroupView on users.id = app_model_UserGroupView.user_id
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Select-Query)
[Next >](https://github.com/sagittaracc/suql/wiki/Use-Views)