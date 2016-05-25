# Oracle Database  

## Description  

Oracle 社が提供するリレーショナルデータベース管理システム。

## Usage  

### Tools

#### SQL*Loader

一定の書式でテキストファイルに記述された大量のデータを、高速にデータベースに取り込むことができる。  
データを記述したファイルと、それに合わせた制御ファイルを作成する。  

```
-- 制御ファイル sample.ctl
LOAD DATA
CHARACTERSET 'JA16SJISTILDE'
INFILE 'sample.csv'
TRANCATE INTO TABLE SAMPLE
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"' (
    SAMPLE_ID,
    SAMPLE_NAME,
    SAMPLE_TYPE
)
```

コマンドラインから、制御ファイルやオプションを指定して、 SQL*Loaderを起動する。  

```
C:\> sqlldr username/password control=sample.ctl log=sample.log skip=1 errors=10000000 direct=y
```

* `username/password@//ip:port/connection-string` 左記の順で接続情報を指定（`@`以降はローカル環境であれば省略可）
    * ユーザ名
    * パスワード
    * IP アドレス
    * ポート
    * 接続文字列
* `control` 制御ファイルパスおよびファイル名
* `log` ログファイルパスおよびファイル名
* `skip` テキストデータの先頭から読み飛ばす行数
* `errors` 読み込み時にエラーが発生した際に中断するまでの件数

##### Including options

オプションは、制御ファイルに含めることができる。  

```
OPTIONS (
    ERRORS=10000000,
    SKIP=1,
    LOG='sample.log',
    direct=y
)
LOAD DATA
CHARACTERSET 'JA16SJISTILDE'
INFILE 'sample.csv'
TRANCATE INTO TABLE SAMPLE
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"' (
    SAMPLE_ID,
    SAMPLE_NAME,
    SAMPLE_TYPE
)
```

コマンドラインでは、制御ファイルのみ指定する。  

```
C:\> sqlldr username/password control=sample.ctl
```

##### Convert date and time

日付形式を変換してロードする場合は、制御ファイルのカラム定義に`TO_DATE`関数を指定する。  

```
-- ~ ~ ~ 省略
FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"' (
    SAMPLE_ID,
    SAMPLE_NAME,
    SAMPLE_TYPE,
    SAMPLE_DATETIME "TO_DATE(:SAMPLE_DATE, 'yyyy/MM/dd HH24/MI:SS')"
)
```

## Reference  

* [忘れっぽいエンジニアのオラクルSQL リファレンス](http://oracle.se-free.com/)
