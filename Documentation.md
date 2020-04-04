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
} ~ uid > 5 and uname <> 'admin';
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
[uid <--> user_id]
user_group {}
[group_id <--> gid]
groups {
  id@gid,
  name@gname,
  name@cnt.group.count
};
```
**SQL**
```sql
select
  users.id as uid,
  groups.id as gid,
  groups.name as gname,
  count(groups.name) as cnt
from users
inner join user_group on users.id = user_id inner
join groups on group_id = groups.id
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
} ~ uid > 1
[uid <--> user_id]
user_group {}
[group_id <--> gid]
groups {
  id@gid,
  name@gname,
  name@cnt.group.count
} ~ gid > 2;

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
	groups.id as gid,
	groups.name as gname,
	count(groups.name) as cnt
  from users
  inner join user_group on users.id = user_id
  inner join groups on group_id = groups.id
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
[uid <--> user_id]
user_group {}
[group_id <--> gid]
groups {
  id@gid,
  name@uname.group('admin'),
  name@cnt.count
};
```
**SQL**
```sql
select
  users.id as uid,
  groups.id as gid,
  groups.name as uname,
  count(groups.name) as cnt
from users
inner join user_group on users.id = user_id
inner join groups on group_id = groups.id
group by groups.name
having uname = 'admin'
```
***