### SELECT all
**SuQL**
```
users {*};
```
**SQL**
```sql
select users.* from users;
```
***
### SELECT fields
**SuQL**
```
users {
  id@uid,
  name@uname
};
```
**SQL**
```sql
select
  users.id as uid,
  users.name as uname
from users
```
***
### WHERE
**SuQL**
```
users {
  id@uid,
  name@uname
} [uid > 5 and uname <> 'admin'];
```
**SQL**
```sql
select
  users.id as uid,
  users.name as uname
from users
where
  users.id > 5 and users.name <> 'admin'
```
***
### GROUP
**SuQL**
```
groups {
  name,
  name@cnt.group.count
};
```
**SQL**
```sql
select
  groups.name,
  count(groups.name) as cnt
from groups
group by groups.name
```
***
### JOIN
**SuQL**
```
users {
  id@uid
}

user_group {
  user_id@ug_uid.join(uid),
  group_id@ug_gid
}

groups {
  id@gid.join(ug_gid),
  name@gname,
  name@cnt.group.count
};
```
**SQL**
```sql
select
  users.id as uid,
  user_group.user_id as ug_uid,
  user_group.group_id as ug_gid,
  groups.id as gid,
  groups.name as gname,
  count(groups.name) as cnt
from users
inner join user_group on user_group.user_id = users.id
inner join groups on groups.id = user_group.group_id
group by groups.name
```
***
### ORDER
**SuQL**
```
users {
  name@uname.desc,
  id@uid.asc
};
```
**SQL**
```sql
select
  users.name as uname,
  users.id as uid
from users
order by users.name desc, users.id asc
```
***
### Nested query
**SuQL**
```
#t1 = users {
  id@uid
} [uid > 1]

user_group {
  user_id@ug_uid.join(users.id)
}

groups {
  id@gid.join(user_group.group_id),
  name@gname,
  name@cnt.group.count
} [gid > 2];

t1 {
  gname,
  cnt
};
```
**SQL**
```sql
select
  t1.gname,
  t1.cnt
from (
  select
    users.id as uid,
    user_group.user_id as ug_uid,
    groups.id as gid,
    groups.name as gname,
    count(groups.name) as cnt
  from users
  inner join user_group on user_group.user_id = users.id
  inner join groups on groups.id = user_group.group_id
  where users.id > 1 and groups.id > 2
  group by groups.name
) t1
```
***
### HAVING
**SuQL**
```
users {
  id@uid
}

user_group {
  user_id@ug_uid.join(uid)
}

groups {
  id@gid.join(user_group.group_id),
  name@uname.group('admin'),
  name@cnt.count
};
```
**SQL**
```sql
select
  users.id as uid,
  user_group.user_id as ug_uid,
  groups.id as gid,
  groups.name as uname,
  count(groups.name) as cnt
from users
inner join user_group on user_group.user_id = users.id
inner join groups on groups.id = user_group.group_id
group by groups.name
having uname = 'admin'
```
***