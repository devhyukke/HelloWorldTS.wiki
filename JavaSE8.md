# Java SE 8

## Description

Java SE のバージョン 8 の新機能。  

## Usage

### Lambda

メソッド引数に処理をそのまま渡す、JavaScript のような記述ができる。  

コレクションのソート処理を例として、従来の記述は以下の通り。  

```java
Collections.sort(list, new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.compareToIgnoreCase(b);
    }
});
```

ラムダ式に置き換えた記述は以下の通り。  

```java
Collections.sort(list, (a, b) -> a.compareToIgnoreCase(b));
```

* 引数が１つであれば括弧`()`は不要、２つ以上であれば括弧を付けて記述
* 処理が１行であれば中括弧`{}`は不要、２行以上であれば中括弧で囲って記述

    ```java
sample.doSomething(str -> {
        // Do Something
});
    ```

* `@FunctionalInterface`が付与された関数インタフェースがパラメータに定義されたメソッドに対して、ラムダ式を渡すことが可能

#### Method Reference

ラムダ式にクラスや変数のメソッド名をそのまま指定した記述ができる。  

```java
// e -> System.out.println(e)
sample.doSomething(System.out::println);
// (a, b) -> a.compareToIgnoreClass(b)
Collections.sort(list, String::compareToIgnoreCase);
// x -> new Person(x)
names.stream().map(Person::new);
```

* ラムダ式の引数をそのままメソッドの引数に渡したり、その引数のメソッドをそのまま呼び出したりする場合に置き換えることができる
* 変数のメソッドに引数を指定する場合は、変数名とメソッド名を`::`で連結して指定
* 引数のメソッドを呼び出す場合は、クラス名とメソッド名を`::`で連結して指定

### Stream

データ集合に対する処理を流れるように記述できる。  

コレクションの件数カウント処理を例として、従来の記述は以下の通り。  

```java
List<String> list = Arrays.asList("C", "C++", "Java", "Scala", "Ruby");
int count = 0;
for (String language : list) {
    if (language.startsWith("C")) {
        count++;
    }
}
```

ストリームを利用した記述は以下の通り。  

```java
long count = list.stream()
        .filter(language -> language.startsWith("C"))
        .sum();
```

* 以下のようなパートで操作される   
    1. ストリーム生成
        * コレクションからストリームを作成
        * `#stream()`
    1. 中間操作
        * 連鎖的にストリームを取得
        * `#filter()`
    1. 終端操作
        * 最終的な結果を取得
        * `#sum()`
        * 終端操作が実行されて、はじめて中間操作も評価される

### Optional

`null`かもしれない値を表現する。  

従来の記述は以下の通り。  

```java
String name = sample.getName();
if (name == null) {
    name = "no name";
}
System.out.println(name);
```

オプショナルを利用した記述は以下の通り。  

```java
Optional<String> value = Optional.ofNullable(sample.getName());
String name = value.orElse("no name");
```

```java
Optional.ofNullable(sample.getName())
        ifPresent(name -> System.out.println(name));
```

### Others Examples

#### Type Conversion

`Sample`を`SampleCsv`に型変換する例。  

```java

		List<Sample> samples = this.repository.findAllByIds(ids);
		List<SampleCsv> csvDatas = samples.stream()
				.map(sample -> this.mapper.map(sample, SampleCsv.class))
				.collect(Collectors.toList());
```

#### Filtering

プロパティが空でないものだけにフィルタリングする例。  

```java
		dto.getAnotherSample.stream()
				.filter(another -> StringUtils.isNotEmpty(another.getSampleName()))
```

## Reference

* [Java 8 新機能つまみぐい](http://qiita.com/oohira/items/9c13f92815266cc5112c)  
* [Javaメソッド参照メモ](http://www.ne.jp/asahi/hishidama/home/tech/java/methodreference.html)
