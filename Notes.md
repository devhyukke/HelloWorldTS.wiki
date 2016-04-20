# 覚書

## Description

その他ナレッジの覚書。  

## Topic

### Java

Enum の判定は、`#equals(Enum)`より`==`を使用した方がいい。  

* 単一オブジェクトであることが保証されているため、`==`で問題ない
* コンパイル時に型チェックが行われるため安全である
* 変数として使用された場合は、`null`の際に`NullPointerException`が発生してくれるため状況がわかりやすい
    * たとえば`SampleEnum.ENUM1.equals(enumVal)`で`enumVal`が`null`だった場合、例外ではなく`false`になってしまう
* 参考
    * [enum の比較は安心して == を使ってください](http://etc9.hatenablog.com/entry/2013/10/03/092927)

## Reference

* [モダンなWebプロジェクトにおけるベストプラクティス](http://postd.cc/best-practices-in-modern-web-projects/)
