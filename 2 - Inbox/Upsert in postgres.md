---
noteID: 29a101a4-8738-4e00-a3ca-cb04d85a048d
---
**conflict checks for the unique columns only. Now this can be one column or a composite column or 2 or more columns.**

``` sql
--- create table

create table if not exists neer_test(
	id serial primary key,
	value text unique,
	num integer
);

--- insert into table and if there's conflict then update the table

insert  into neer_test 
values(2,'v1')
on conflict ("value")
do update 
set num = excluded.value + 1
returning *;




```


### Check if new row was inserted or previous data was updated
```sql
insert  into neer_test 
values(2,'v1')
on conflict ("value")
do update 
set num = 3
returning *, case xmax when 0 then 'inserted' else 'updated' end as operation;


```