# MySQL

## Description

### Command
* `mysql -u root -pmanager` - ログイン
* `show database` - DB確認
* `show processlist` - プロセス確認 
    * `show full processlist` - `info` をすべて表示
    * `select * from information_schema.processlist` - DML 的な記述方法
* `set sql_safe_updates = 1` キーを指定しないとエラーになる安全な更新
    * `set sql_safe_updates = 0` 設定を停止
    * `set sql_safe_updates = 1` 設定を起動

### SQL

書き方のサンプル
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

#### ソート
* パフォーマンス劣化に影響する `order by` 
    1. インデックスがあたっていない
    1. 駆動表でない
    1. `asc` `desc` が混在する

#### 実行計画
```
explain 
select * from any
```

* `explain extended` - `filtered` カラムを含んだ実行計画
* 結果 `type = ALL` インデックスが効かずフルスキャン
* 結果 `rows` フェッチされる行数見積もり 適切にインデックスされていれば少なくなる

### Function
* `now()` - 現在日時
* `current_date()` - 現在日付
* `ifnull(expr1, expr2)` - `expr1` が `null` であれば `expr2`
* `timediff(expr1, expr2)` - 日時 `expr1` と `expr2` の差分

### Effective SQL

#### General ログ取得
```sql
select * from mysql.general_log;
```

#### Slow Query 検出
```sql
select * 
  from information_schema.processlist 
 where Command != 'Sleep' 
   and state = 'statistics
```

```sql
select * 
  from mysql.slow_log 
 order by query_time desc;
```

## Reference
* [Explain 覚書](https://qiita.com/kzbandai/items/ea02727f4bb539fcedb5)
* [漢のコンピューター道 - Using Filesort](http://nippondanji.blogspot.com/2009/03/using-filesort.html)
* [EXISTS と SQL の高速化について](http://kkoudev.github.io/blog/2013/09/14/sql/)