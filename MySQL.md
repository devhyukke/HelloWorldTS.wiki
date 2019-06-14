# MySQL

## Description

### Command
* `mysql -u root -pmanager`: ログイン
* `show database` DB確認
* `show processlist` プロセス確認 
    * `show full processlist` カラム `info` をすべて表示
    * `select * from information_schema.processlist` DML 的な記述方法

### Effective SQL

#### General log
```sql
select * from mysql.general_log;
```

#### Slow Query を探す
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