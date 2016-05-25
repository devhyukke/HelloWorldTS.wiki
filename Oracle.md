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

## Reference  

* [忘れっぽいエンジニアのオラクルSQL リファレンス](http://oracle.se-free.com/)
