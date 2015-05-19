# MongoDB
## コマンド
### プログラム
* `mongod`
    * サーバプロセスを起動する。
    * 主なオプションは以下の通り。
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
* `mongo`
    * クライアントシェルを起動する。

### データベース
* データベース
    * `show dbs;`
        * データベースの一覧を表示する。
    * `use test;`
        * データベースを切り替える。
    * `show collections;`
        * コレクションの一覧を表示する。
        * コレクションはRDBMSのテーブルに相当する。
* コレクション
