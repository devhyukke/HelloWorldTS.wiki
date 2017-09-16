# Java SE 8

## Description

Java SE のバージョン 8 の新機能。  

## Usage

### Lambda

#### Lambda Statement - ラムダ式

メソッド引数に処理をそのまま渡す、JavaScript のような記述ができる。  
コレクションのソート処理の例。  

```java
// Java7 before
Collections.sort(list, new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return a.compareToIgnoreCase(b);
    }
});
```

```java
// Java8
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

#### Method Reference - メソッド参照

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

#### Example

##### forEach - 繰り返し処理

`#forEach(Consumer<T>)`

```java
List<String> languages = Arrays.asList("C", "C++", "Java", "Scala", "Ruby");
Sample sample = new Sample();

// Java7 before
for (String language : languages) {
    sample.doSomething(language);
}
```

```java
// Java8
// Lambda
languages.forEach(language -> sample.doSomething(language));
// Method Reference
languages.forEach(sample::doSomething);
```

### Stream

データ集合に対する処理を流れるように記述できる。  
コレクションの件数カウント処理を例。  

```java
// Java7 before
List<String> list = Arrays.asList("C", "C++", "Java", "Scala", "Ruby");
int count = 0;
for (String language : list) {
    if (language.startsWith("C")) {
        count++;
    }
}
```

```java
// Java8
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

#### Example

##### map - 型変換

`#map(Function<T,R>)`  

```java
// Sample -> SampleCsv
List<Sample> samples = this.repository.findAllByIds(ids);
List<SampleCsv> csvDatas = samples.stream()
		.map(sample -> this.mapper.map(sample, SampleCsv.class))
		.collect(Collectors.toList());
```

##### filter - 絞り込み

`#filter(Predicate<T>)`  

```java
dto.getAnotherSample.stream()
		.filter(another -> StringUtils.isNotEmpty(another.getSampleName()))
		.forEach(another -> repository.save(another));
```

##### find* - 検索

`#findFirst()` 最初の１つ実行  

```java
List<Sample> samples = this.repository.findBySampleName(sampleName);
samples.stream()
		.filter(sample -> SampleType.TYPE_A == sample.getSampleType())
		.findFirst()
		.ifPresent(sample -> registerHistory(sample));
```

##### *Match - 合致するかどうか

`#anyMatch(Predicate)` どれか１つに合致するかどうか  

```java
String name = "Sample Name";
if (samples.stream()
			.filter(sample -> StringUtils.isNotEmpty(sample.getSampleName()))
			.anyMatch(sample -> sample.getSampleName().equals(name))) {
		// Do something...
}
```

### Optional

`null`かもしれない値を表現する。  

```java
// Java7 before
String name = sample.getName();
if (name == null) {
    name = "no name";
}
System.out.println(name);
```

```java
// Java8
Optional<String> value = Optional.ofNullable(sample.getName());
String name = value.orElse("no name");
```

```java
// Java8
Optional.ofNullable(sample.getName())
        ifPresent(name -> System.out.println(name));
```

`#map`を使用して変換することも可能。

```java
// Java8
String sampleName = Optional.ofNullable(sample.getSampleType())
        map(type -> type.getName())
        orElse(null);
```

### Java Time

新設された API で日付を処理する。  
従来の日付との互換が面倒だが、日付の計算がしやすい。  

```java
LocalDate lastYearsDay = LocalDate.now()
		.plusYears(1);
```

|クラス|概要|例|
|---|---|---|
|`java.time.LocalDate`|日付|2016-04-24|
|`java.time.LocalTime`|時刻|15:29:18.393|
|`java.time.LocalDateTime`|日付と時刻を合わせた日時  内部に`LocalDate``LocalTime`のインスタンスを保持|2016-04-24T15:29:18.393|
|`java.time.ZonedDateTime`|タイムゾーンを有する日時|2016-04-24T15:29:18.394+09:00[Asia/Tokyo]|
|`java.time.OffsetDateTime`|オフセット（時差）を有する日時|2016-04-24T15:29:18.394+09:00|

* 基本的に従来の日付`Date`や`Calendar`などとは別の API であり直接の互換性はない
* `java.time.format.DateTimeFormatter` フォーマッターを使用することで日付および時刻の文字列出力や解析を行う
* `java.time.Instance` インスタンスを経由することで、従来の`Date`と相互変換が可能
* `java.time.ZoneId` タイムゾーン（Asia/Tokyoなど）を特定する ID
    * `ZoneId.systemDefault()`でシステムデフォルトのゾーンIDを取得

#### Example

##### 現在の日付を取得

`#now()`  

```java
LocalDate today = LocalDate.now();
```

##### 従来の日付との相互変換

`#from(TemporalAccessor)`  
`#ofInstance(TemporalAccessor)`  

```java
Date src = Calendar.getInstance().getTime();

// java.util.Date -> java.time.LocalDate
LocalDate dest1 = LocalDate.from(src.toInstant().atZone(ZoneId.systemDefault()));
// java.util.Date -> java.time.LocalDateTime
LocalDateTime dest2 = LocalDateTime.from(src.toInstant().atZone(ZoneId.systemDefault()));
LocalDateTime dest3 = LocalDateTime.ofInstant(src.toInstant(), ZoneId.systemDefault());
```

```java
LocalDate src1 = LocalDate.now();
LocalDateTime src2 = LocalDateTime.now();

// java.time.LocalDate -> java.util.Date
Date dest1 = Date.from(src1.atStartOfDay(ZoneId.systemDefault()).toInstant());
// java.time.LocalDateTime -> java.util.Date
Date dest2 = Date.from(src2.atZone(ZoneId.systemDefault()).toInstant());
```

* `ZoneId`を指定せずに変換しようとすると例外が発生

```java
Exception in thread "main" java.time.DateTimeException: Unable to obtain LocalDate from TemporalAccessor: 2016-04-24T07:24:39.014Z of type java.time.Instant
```

##### 新設された日付同士の相互変換

`#atStartOfDay()` 時刻 0:00:00 を追加した`LocalDateTime`  
`#toLocalDate()` `#toLocalTime()`  

```java
// java.time.LocalDate -> java.time.LocalDateTime
LocalDate src1 = LocalDate.now();
LocalDateTime dest1 = src1.atStartOfDay();
// java.time.LocalDateTime -> java.time.LocalDate
LocalDateTime src2 = LocalDateTime.now();
LocalDate dest2 = src2.toLocalDate();
```

##### フォーマットされた文字列との相互変換

`#format(String)`  
`#parse(String, DateTimeFormatter)`  

```java
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy/MM/dd");

// -> String
LocalDate src1 = LocalDate.now();
String dest1 = formatter.format(src1);
// String ->
String src2 = "2016/04/24";
LocalDate dest2 = LocalDate.from(formatter.parse(src2));
LocalDate dest3 = LocalDate.parse(src2, formatter);
```

##### 日付の基本計算

`#plus*(long)` 指定された値を加算  
`#minus*(long)` 指定された値を減算  
`#with*(long)` 指定された値で変更  

```java
// java.time.LocalDate
final LocalDate localDate = LocalDate.now();
final LocalDate plusLocalDate = localDate.plusYears(1L)
        .plusMonths(2L)
        .plusDays(3L);
final LocalDate minusLocalDate = localDate.plusYears(1L)
        .minusMonths(2L)
        .minusDays(3L);
final LocalDate withLocalDate = localDate.withYear(2015)
        .withMonth(1)
        .withDayOfMonth(2);
// java.time.LocalDateTime
final LocalDateTime localDateTime = LocalDateTime.now();
final LocalDateTime plusLocalDateTime = localDateTime.plusYears(1L)
        .plusMonths(2L)
        .plusDays(3L)
        .plusHours(4L)
        .plusMinutes(5L)
        .plusSeconds(6L);
final LocalDateTime minusLocalDateTime = localDateTime.plusYears(1L)
        .minusMonths(2L)
        .minusDays(3L)
        .minusHours(4L)
        .minusMinutes(5L)
        .minusSeconds(6L);
final LocalDateTime withLocalDateTime = localDateTime.withYear(2015)
        .withMonth(2)
        .withDayOfMonth(3)
        .withHour(4)
        .withMinute(5)
        .withSecond(6);
```

## Reference

* [Java 8 新機能つまみぐい](http://qiita.com/oohira/items/9c13f92815266cc5112c)  
* [Javaメソッド参照メモ](http://www.ne.jp/asahi/hishidama/home/tech/java/methodreference.html)
* [Java8の日時APIはとりあえずこれだけ覚えとけ](http://qiita.com/tag1216/items/91a471b33f383981bfaa)
