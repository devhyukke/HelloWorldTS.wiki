# SQL

## Description
標準の書き方のサンプル

### DML

#### select

```sql
select company.company_id
     , company.company_name
  from t_company company
       inner join m_company_type type
               on type.delete_flag = 0
              and type.company_type = company.company_type
        left join t_company_detail detail
               on detail.delete_flag = 0
              and detail.company_id = company.company_id
 where company.delete_flag = 0
 order by company.company_id asc
        , company.updated_datetime desc
```

#### insert
```sql
insert into t_company (
                      company_id
                    , company_name
                    , registered_datetime
                    , registered_user
                    , updated_datetime
                    , updated_user
                    , delete_flag
          ) values (
                      'COM01'
                    , 'Test Company'
                    , '2019-09-10 12:00:00.0'
                    , 'MANUAL'
                    , '2019-09-10 12:00:00.0'
                    , 'MANUAL'
                    , 0
          )
;
```

##### insert ... select
```sql
insert into t_company
       select company_id
            , company_name
            , registered_datetime
            , registered_user
            , updated_datetime
            , updated_user
            , delete_flag
         from t_bk_company
        where company_id = 'COM01'
;
```

#### update

##### 単一テーブル
```sql
update m_staff
   set to_date = '2019-09-10'
     , registered_user = 'MANUAL'
 where delete_flag = 0
   and staff_id = 'TEST01'
   and current_date() between from_date and to_date
;
```

##### 複数テーブル
```sql
update m_staff staff
     , m_staff_role role
   set staff.to_date = '2019-09-10'
     , staff.registered_user = 'MANUAL'
 where staff.delete_flag = 0
   and staff.staff_id = role.staff_id
   and staff.staff_id = 'TEST01'
   and current_date() between staff.from_date and staff.to_date
;
```

#### パフォーマンス・チューニング

##### 1. in を exists にする
サブクエリの `in` や `=` に比べると `exists` の方が速い

```sql
-- Before
select company.company_id
  from t_company company
 where company.delete_flag 0
   and company.company_id in ( 
                        select company_id
                          from t_company_group group
                         where group.delete_flag = 0 
                               )
```

```sql
-- After
select company.company_id
  from t_company company
 where company.delete_flag 0
   and company.company_id exists ( 
                            select 1
                              from t_company_group group
                             where group.delete_flag = 0
                               and group.company_id = company.company_id 
                                   )
```

##### 2. exists を inner join にする
`exists` 自体も遅く、 `inner join` の方が速い

```sql
-- Before
select company.company_id
  from t_company company
 where company.delete_flag 0
   and company.company_id exists ( 
                            select 1
                              from t_company_group group
                             where group.delete_flag = 0
                               and group.company_id = company.company_id
                                   )
```

```sql
-- After
select company.company_id
  from t_company company
       inner join t_company_group group
               on group.delete_flag = 0
              and group.company_id = company.company_id
 where company.delete_flag 0
```

##### 3. not exists を left join ~ is null にする
`not in` よりは `not exists` の方が速いが、それ自体も `not` しているため遅い  
`left join` でキーを `is null` すると速くなる

```sql
-- Before
select company.company_id
  from t_company company
 where company.delete_flag 0
   and company.company_id not exists ( 
                                select 1
                                  from t_company_group group
                                 where group.delete_flag = 0
                                   and current_date() between group.from_date and group.to_date
                                   and group.company_id = company.company_id
                                       )
```

```sql
-- After
select company.company_id
  from t_company company
        left join ( 
             select group.company_id
               from t_company_group group
              where group.delete_flag = 0
                and current_date() between group.from_date and group.to_date ) group
 where company.delete_flag 0
   and group.company_id is null
```

##### 4. or を union にする
`or` だとインデックスが効かず遅いため `union` した方が速い  
ソートが掛からない分 `union all` にできるとさらに速い

```sql
-- Before
select company.company_id
  from t_company company
 where company.delete_flag 0
   and (  company.company_name like 'Corp%'
       or company.tel like '03%' )
```

```sql
-- After
select company.company_id
  from t_company company
 where company.delete_flag 0
   and company.company_name like 'Corp%'
 union
select company.company_id
  from t_company company
 where company.delete_flag 0
   and company.tel like '03%'
```

## Reference
* [EXISTS と SQL の高速化について](http://kkoudev.github.io/blog/2013/09/14/sql/)