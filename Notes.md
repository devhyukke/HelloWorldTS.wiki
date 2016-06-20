# メモ

## Description

その他ナレッジの覚書。  

## Topic

### Development

#### Java

##### Enum の比較

`#equals(Enum)`より`==`を使用した方がいい。  

* 単一オブジェクトであることが保証されているため、`==`で問題ない
* コンパイル時に型チェックが行われるため安全である
* 変数として使用された場合は、`null`の際に`NullPointerException`が発生してくれるため状況がわかりやすい
    * たとえば`SampleEnum.ENUM1.equals(enumVal)`で`enumVal`が`null`だった場合、例外ではなく`false`になってしまう
* 参考
    * [enum の比較は安心して == を使ってください](http://etc9.hatenablog.com/entry/2013/10/03/092927)

##### 文字列の連結

`+`演算子より`java.lang.StringBuilder#append(String)`の方がいい。

* `+`演算子では、コンパイル時に内部的に`StringBuilder`への変換が行われる分だけ、処理が遅くなるため

### Environment

#### Eclipse

##### 種類

Eclipse には、様々な言語に合わせた統合開発環境が用意されている。  

* 参考 [テックノート](http://javatechnology.net/tool/eclipse-ee-developers/)  
* ダウンロード [MargeDoc Project](http://mergedoc.osdn.jp/)

###### Eclipse IDE for Java Developers

* Java 開発のための IDE
* 余計なプラグインが入っていない、最低限必要な機能だけが揃ったプレーンなツール
* Tomcat などの Web 開発に必要なものを動かす場合は、プラグインを都度入れる必要がある

###### Eclipse IDE for Java EE Developers

* Java EE 開発のための IDE
* HTML や CSS 、 JavaScript などのWeb 開発で必要な機能があらかじめインストールされている

###### Pleiades

* 英語の Eclipse を日本語化するためのプラグイン

###### Pleiades All in One

* Eclipse に Pleiades プラグインやその他便利なプラグインがセットになったもの

##### よく施す設定

###### テキストファイル・エンコーディング

    General > Workspace - Text file encoding

* `Other: UTF-8`を選択

###### インストール済み JRE

    Java > Installed JREs

* JDK がインストールしてあれば、そのパスを設定

###### コード・スタイル

    Java > Code Style > Clean Up
                      > Code Templates
                      > Formatter
                      > Organize Imports

* インポート可能な XML があれば指定
* インポート編成には、デフォルトのパッケージに以下を追加
    * `jp`
    * `jp.co`

###### 保管アクション

    Java > Editor > Save Actions

* `Platform the selected actions on save`をチェック
* `Additional actions`をチェック
* `Configuration`をクリック
    * `Code organizing` - `Remove trailing whitespace`をチェック
    * `Unnecessary Code` - `Remove unused imports`をチェック

###### エラー/警告

    Java > Compiler > Errors/Warnings

* `serialVersionUID なしのシリアライズ可能クラス`を"警告"に変更

###### テキスト修飾

    Team > Git > Label Decorations - Text Decorations

* 変更があった場合にファイル名やフォルダ名の左に付与されるマークを指定

###### Web リソース関連のエディタ

Eclipse IDE for Java EE Developer の場合

    Web > CSS Files > Editor
        > HTML Files > Editor

* `Indent using spaces`をチェック
* `Indent size`を指定  
    * HTML は、階層が深く横に広がりやすいため`2`を選択  
    * CSS は、標準的な設定として`4`を選択  

##### クリーン起動

Eclipse のショートカットを作成し、末尾に`-clean`オプションを付与することで、プラグインのキャッシュやレジストリを削除した上で起動することができる。  

    C:\apps\eclipse\4.5\eclipse\eclipse.exe -clean

##### 著作者の設定

eclipse.ini ファイルに`-Duser.name`を追加することで、指定した著作者を`@author`に自動設定できる。  

    -Duser.name=hyukke

##### 起動構成ファイルの生成

起動するクラスや引数を事前に定義した起動構成ファイル（*.launch）を生成して保存しておくことができる。  
Eclipse のメニューから以下を選択して実行する。  

         Menu - Run > Run Configurations... 
    Side menu - Java Application > XXXXApplication 
      Content - Common tab > Save as > Check [Shared file] > Apply

#### Application Server Dependency

##### シリアライズ可能ではないセッションオブジェクト

クラスタ構成（AP サーバ複数台とロードバランサの構成など）の環境において、アクセスされたリクエスト処理で、セッションのオブジェクトが上手く生成されない可能性がある。  

* 対象のクラスに`Serializable`が付与されていないことで発生する
* セッションに格納するシリアライズ可能なオブジェクトが、複数のサーバのインスタンス間でレプリケート（セッションを複製）されるが、シリアライズ可能でないとその対象外になってしまう  
* 参考
    * [セッション レプリケーション - Web Server 管理ガイド Oracle](https://docs.oracle.com/cd/E19146-01/820-0875/gehie/index.html)
    * [クラスタ環境とセッションとSerializableの関係](http://javawock.blog.shinobi.jp/java/%E3%82%AF%E3%83%A9%E3%82%B9%E3%82%BF%E7%92%B0%E5%A2%83%E3%81%A8%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A8serializable%E3%81%AE%E9%96%A2%E4%BF%82)

## Reference

* [モダンなWebプロジェクトにおけるベストプラクティス](http://postd.cc/best-practices-in-modern-web-projects/)
* [プログラマーのためのネーミング辞書 | codic](https://codic.jp/)
