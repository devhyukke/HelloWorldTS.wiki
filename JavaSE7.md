# Java SE 7

## Description

Java SE のバージョン 7 の新機能。

## Usage

### try-with-resources

ファイルの入出力やデータベース・ネットワークへの接続などの処理を行う際に、処理後にそれらのリソースのクローズを保証する。  
以下は MyBatis の`SqlSession`を使用した例。  

```java
// Java6 before
SqlSession sqlSession = null;
try {
    sqlSession = this.getSqlSession();

    // Do something.
    sqlSession.commit();

} finally {
    sqlSession.close();
}
```

```java
// Java7
try (SqlSession sqlSession = this.getSqlSession()) {

    // Do something.
    sqlSession.commit();
}
```

* `try`構文の中の処理が完了すると、自動的にクローズ処理が実行される
* クローズ処理をし忘れてメモリリークしてしまう可能性などを防ぐことが可能

### Diamond Notation

ジェネリクスで記述する際に、キャスト不要で型の制限ができる。  

```java
// Java6 before
List<String> list = new ArrayList<String>();

Sample sample = new Sample();
sample.setAnotherSamples(new ArrayList<Sample>);
```

```java
// Java7
List<String> list = new ArrayList<>();

Sample sample = new Sample();
sample.setAnotherSamples(new ArrayList<>);
```

* 代入するオブジェクトの型を省略し`<>`を記述できることからダイヤモンド記法
* コーディング量を減らすことができる

### Multi-catch of exceptions

複数の例外をまとめてキャッチすることができる。  

```java
// Java6 before
try {
    // Do something.
} catch (IOException e) {
    // Do something that throwed Exception.
} catch (ClassNotFoundException e) {
    // Do something that throwed Exception.
}
```

```java
// Java7
try {
    // Do something.
} catch (IOException | ClassNotFoundException e) {
    // Do something that throwed Exceptions.
}
```

* 冗長な例外処理を省くことができる

## Reference

* [今更人に聞けないJava5からの新機能（Java SE 7）](http://qiita.com/Usek/items/3b0ae76a08d2f1678884)
