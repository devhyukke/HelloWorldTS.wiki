# MongoDB メモ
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

サーバプロセスを停止する。  
[Ctrl] + [C]

クライアントシェルを起動する。
```
> mongo
```

### データベース

***◆ データベース操作***  
Oracle RDBMSのスキーマに相当する。  
作成した時点では、デフォルトで`local`が存在している。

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

データベースのバージョンを確認する。
```
> db.version();
```

***◆ コレクション操作***  
RDBMSのテーブルに相当する。

コレクションの一覧を表示する。
```
> show collections;
```

コレクション`things`を作成する。  
明示的に作成しない場合でも、ドキュメントを操作することで自動的に作成される。
```
> db.createCollection('things');
```

コレクション`things`を削除する。
```
> db.things.drop();
```

***◆ ドキュメント操作***  
RDBMSのレコードに相当する。  
コレクション`things`に対して以下の操作を行う。  
`{ }`の前後にスペースを入れないと正常に動作せず、`...`が表示される。

ドキュメントを追加する。
```
> db.things.save( {"name":"Taro", "age":19} );
```

ドキュメントを検索する。
```
> db.things.find();
```

ドキュメントを更新する。`update( {before}, {after} )`
```
> db.things.update( {"name":"Taro", "age":19}, {"name":"T-row", "age":20} );
```

ドキュメントをインクリメントで更新する。
```
> db.things.update( {"name":"T-row", "age":20}, { $inc : {"age":1} } );
```

ドキュメントを削除する。
```
> db.things.remove( {"name":"T-row"} );
```

## 参考
* [[MongoDB（公式サイト）|https://www.mongodb.org/]]
* [[はじめてのMongoDB|http://qiita.com/ANTON072/items/e0534daa4b2fb0f553eb]]
* [[MongoDB コマンドメモとか書き|http://qiita.com/svjunic/items/285e9cf20169d70aa1fa]]
