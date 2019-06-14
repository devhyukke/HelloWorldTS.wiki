# MySQL

## Description

### Command / SQL
* `mysql -u root -pmanager`: ログイン
* `show database` DB確認
* `show processlist` プロセス確認 
    * `show full processlist` カラム `info` をすべて表示
    * `select * from information_schema.processlist` DML 的な記述方法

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

* `explain extended` `filtered` カラムを含んだ実行計画
* 結果 `type = ALL` インデックスが効かずフルスキャン
* 結果 `rows` フェッチされる行数見積もり 適切にインデックスされていれば少なくなる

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
* [漢のコンピューター道 - Using Filesort](http://nippondanji.blogspot.com/2009/03/using-filesort.html)