### Simple View
```php
UserGroupView::find()->field('id')->getRawSql();
```
```sql
select
  app_model_UserGroupView.id
from (
  select
    *
  from users
  inner join user_group on users.id = user_group.user_id
  inner join groups on user_group.group_id = groups.id
) app_model_UserGroupView
```
[< Prev](https://github.com/sagittaracc/suql/wiki/Join-Query)
[Next >](https://github.com/sagittaracc/suql/wiki/Field-Modifiers)