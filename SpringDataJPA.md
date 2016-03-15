# Spring Data JPA

## Description

Java による永続化に関する仕様である JPA (Java Persistence API) をサポートした O/R マッピングフレームワークのこと。

## Usage

### Entity

#### Basic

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

### Repository

#### Basic

`@Repository`を付与し、`JpaRepository`をエンティティと`ID`をパラメータとして継承したインタフェースを作成する。  
実装クラスは自動生成されるため、作成しない。  
基本的なエンティティの CRUD は、`JpaRepository`が提供してくれる。  

```java
@Repository
public interface SampleRepository extends JpaRepository<Sample, Long> {
}
```

リポジトリをインジェクションする。  

```java
@Service
@Transactional
public class SampleService {

	@Autowired
	private SampleRepository repository;
```

##### Select

１件を検索する際は、`#findOne(ID)`を実行する。  

```java
	public Sample findOne(Integer id) {
		Sample entity = this.repository.findOne(id);
```

複数件を検索する際は、`#findAll(Iterable<ID>)`を実行する。  

```java
	public Sample findAll(Iterable<Integer> ids) {
		List<Sample> entities = this.repository.findAll(ids);
```

全件数を取得する場合は`#count()`、`ID`の存在を確認する場合は`#exists(ID)`をそれぞれ実行する。  

```java
	public long count() {
		return this.repository.count();
	}

	public boolean exists(Integer id) {
		return this.repository.exists(id);
	}
```

##### Insert or Update

登録または更新する際は、`#save(T)`または`#saveAndFlush(T)`を実行する。  
`#save(T)`は、永続化する操作を`EntityManager`に蓄積するだけ、`#saveAndFlush(T)`は同様に蓄積した後、永続層（Database）に反映するまで行う処理になっている。  
一意成約違反があった場合は、Spring によって`DataIntegrityViolationException`がスローされる。  

```java
	public Sample register(Sample entity) {
		try {
			// Case 1
			entity = this.repository.save(entity);
			this.repository.flush();
			// Case 2
			entity = this.repository.saveAndFlush(entity);
		} catch (DataIntegrityViolationException e) {
			// Handle error
		}
```

##### Delete

削除する際は、`#delete(ID)`または`#delete(T)`を実行する。  

```java
	public void delete(Sample entity) {
		try {
			// Case 1
			this.repository.delete(entity.getSampleId());
			// Case 2
			this.repository.delete(entity);
		} catch (EmptyResultDataAccessException e) {
			// Handle error
		}
```

## Reference

* [Spring Data JPA - Reference Documentation](http://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
* [Spring Data JPA でのクエリー実装方法のまとめ](http://qiita.com/tag1216/items/55742fdb442e5617f727)
