# MySQL

## Description

### Command
1. `mysql -u root -pmanager` - ログイン
1. `show database` - DBを表示
1. `show processlist` - プロセスを表示 
    * `show full processlist` - `info` をすべて表示
    * `select * from information_schema.processlist` - DML 的な記述方法
1. `show columns from [any_table]` カラムの情報を表示
1. `set sql_safe_updates = 1` キーを指定しないとエラーになる安全な更新
    * `set sql_safe_updates = 0` 設定を停止
    * `set sql_safe_updates = 1` 設定を起動
        * デフォルトの設定

### SQL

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
* [SELECT文の評価順序の話](https://qiita.com/suzukito/items/edcd00e680186f2930a8)