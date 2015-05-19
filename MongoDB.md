# MongoDB
## コマンド
### プログラム

サーバプロセスを起動する。
```
> mongod
```
主なオプションは以下の通り。
* `-version`
    * バージョンを確認する。
* `--dbpath`
    * ＤＢデータを格納するパスを指定する。
    * 例：`> mongod --dbpath E:\mongodb\data`
    * デフォルトでは`\data\db`が使用される
* `--logpath`
    * ログファイルのパスを指定する。
    * 例：`> mongod --logpath D:\MongoDB\logs\mongodb.log`
* `--config`
    * 設定ファイルのパスを指定する。
    * 例：
        * 設定ファイル「mangodb.conf」を配置、例としてログファイルの出力場所を指定する。
        ```
        systemLog:
          destination: file
          path: "E:\\mongodb\\logs\\mongodb.log"
          quiet: true
          logAppend: true
        ```
        * `> mongod --config E:\mongodb\mongodb.conf`

クライアントシェルを起動する。
```
> mongo
```

### データベース

**◆ データベース操作**  

データベースの一覧を表示する。
```
> show dbs;
```

データベースを切り替える。
```
> use test;
```

使用中のデータベースを削除する。
```
> db.dropDatabase();
```

**◆ コレクション操作**  
コレクションはRDBMSのテーブルに相当する。

コレクションの一覧を表示する。
```
> show collections;
```

コレクション`things`を作成する。
```
> db.createCollection('things');
```

コレクション`things`を削除する。
```
> db.things.drop();
```
