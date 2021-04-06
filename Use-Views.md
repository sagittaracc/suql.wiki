### Simple View
```php
UserGroupView::find()->getRawSql();

// select * from users
// inner join user_group on users.id = user_group.user_id
// inner join groups on user_group.group_id = groups.id
```

### Nested View
```php
SubUserGroupView::find()->getRawSql();

// select * from (
//   select
//     app_model_UserGroupView.id,
//     app_model_UserGroupView.name
//   from users
//   inner join user_group on users.id = user_group.user_id
//   inner join groups on user_group.group_id = groups.id
// ) app_model_UserGroupView
```