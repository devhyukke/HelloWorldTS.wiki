# MongoDB
## コマンド
### プログラム
* `mongod`：サーバプロセス
    * `-version`：バージョン確認
    * `--dbpath`：ＤＢデータを格納するパス
        * `> mongod --dbpath E:\mongodb\data`
        * デフォルトでは`\data\db`が使用される
    * `--logpath`：ログファイルのパス
        * `> mongod --logpath D:\MongoDB\logs\mongodb.log`
    * `--config`：設定ファイルのパス
        * 設定ファイル「mangodb.conf」を配置、例としてログファイルの出力場所を指定
        ```
        systemLog:
          destination: file
          path: "E:\\mongodb\\logs\\mongodb.log"
          quiet: true
          logAppend: true
        ```
        * `> mongod --config E:\mongodb\mongodb.conf`
* `mongo`：クライアントシェル
