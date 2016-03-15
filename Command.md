# コマンド

## Features

### Unix and Linux

#### cd - ディレクトリを移動

```
$ cd sample
$ cd ./sample
```

* 上の階層への移動は`cd ../..`などを指定

#### pwd - 現在のディレクトリを確認

```
$ pwd [options]
```

#### ls - ファイルやディレクトリの情報を表示

```
$ ls [options]
```

* オプションは以下
    * `ls -a` ドットファイル（ファイル名の先頭にピリオドがあるファイル）を含んだすべてのファイルを表示
    * `ls -l` 詳細も併せて表示
* エイリアス`ll`で、`ls -l`と同等

#### mkdir - ディレクトリを作成

```
$ mkdir [options] sample
```

* オプションは以下
    * `mkdir -p sample/sub` 指定したサブディレクトリごと作成

#### mv - ファイルやディレクトリを移動

```
$ mv [options] source.txt dest
$ mv [options] source ./dest
```

* ファイル名が指定された場合は、名前の変更

#### sudo - 指定したユーザーでコマンドを実行

```
$ sudo [options] cd /sample
```

* オプションは以下
    * `sudo -s` 環境変数 SHELL で指定されたシェルを実行

#### su - ユーザを切替

```
$ su [options]
```

* オプションは以下
    * `su user` ログインするユーザを指定
    * `su -` ログイン・シェルを使用してユーザを切り替え（ルート権限を保持するスーパーユーザ）
