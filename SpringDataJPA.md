# Spring Data JPA

## Description

Java による永続化に関する仕様である JPA (Java Persistence API) をサポートした O/R マッピングフレームワークのこと。

## Usage

### Entities

#### Standard

`@Entity`を付与してエンティティを作成する。  
`@GeneratedValue`で ID の自動生成が可能。   
デフォルトでテーブル名やカラム名の「_（アンダースコア）」をキャメルケースに置き換えた名前がクラス名またはフィールド名になるが、差異があるなど必要であれば`@Table`や`@Column`で名称を指定する。  

```java
@Entity
@Table(name = "sample_master")
public class Sample {
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	@Column(name = "sample_id")
	private Integer sampleId;
```

`@Enumerated`を付与することで、`enum`で定義した定数に変換が可能となる。  

```java
	@Enumerated(EnumType.STRING)
	private SampleStatus status;
```

#### Abstract Class

抽象化する必要があれば、`@MappedSuperclass`を付与したクラスを作成して、各エンティティに継承させる。  

```java
@MappedSuperclass
public abstract class AbstractEntity {

	@CreatedDate
	@Column(updatable = false)
	@DateTimeFormat(pattern = "yyyy/MM/dd HH:mm:ss")
	private DateTime createDate;

	@CreatedBy
	@Column(updatable = false)
	private String createUsername;

	@LastModifiedDate
	@DateTimeFormat(pattern = "yyyy/MM/dd HH:mm:ss")
	private DateTime updateDate;

	@LastModifiedBy
	private String updateUsername;

	@Version
	private Integer version;
```

```java
@Entity
@Table(name = "sample_master")
public class Sample extends AbstractEntity  {
```

#### Related Tables

エンティティの関係が一対多または多対一の場合は、`@OneToMany`や`@ManyToOne`を付与したエンティティをフィールドにする。  
`@JoinColumn`で結合条件を指定し、`@where`で条件が指定可能。  

```java
@Entity
public class Sample {

	@OneToMany(mappedBy = "sample")
	@Where(clause = "delete_flg = 0")
	List<AnotherSample> anotherSamples;
```

```java
@Entity
public class AnotherSample {

	@ManyToOne
	@JoinColumn(name = "sample_id", nullable = "false")
	private Sample sample;
```

### Repositories

## Reference

* [Spring Data JPA - Reference Documentation](http://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
* [Spring Data JPA でのクエリー実装方法のまとめ](http://qiita.com/tag1216/items/55742fdb442e5617f727)
