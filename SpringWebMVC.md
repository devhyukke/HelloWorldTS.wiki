# Spring Web MVC

## Description

Spring で Web アプリケーションを作るための機能を提供するフレームワーク。  

## Usage

使用方法は、以下の通り。  
バージョンは、`org.springframework.boot 1.2.3`による実装時に使用されていた`spring-webmvc-4.1.6`を元に記載している。  

### Controller

`@Controller`を付与してコントローラを作成する。  
`@RequestMapping`でリクエストのハンドリング先を指定する。  
戻り値には、JSP やテンプレートエンジンを組み込んだ HTML などのビューを指定する。  

```java
import org.springframework.web.bind.annotation.RequestMethod;

@Controller
@RequestMapping("sample")
public class SampleController {

	@RequestMapping(value = "index", method = RequestMethod.GET)
	public String show() {
		return "sample/index";
	}
}
```

#### Model

`Model`に設定した値が`HttpServletRequest`に設定される。  

```java
@RequestMapping(method = RequestMethod.GET)
public String show(Model model) {
	List<Sample> samples = new ArrayList<>();
	model.addAttribute("samples", samples);
```

* 順序が保証されるクラスの実装である`ModelMap`を使用してもよい。  

#### Request Parameter

`@RequestParam`を付与することで、リクエストパラメータを取得することができる。  

```java
// URL が /detail?id=1&name=sample でクライアントからリクエスト
@RequestMapping(value = "detail", method = RequestMethod.GET)
public String showDetail(
		@RequestParam id, 
		@RequestParam(value = "name", required = false) sampleName,
		Model model) {
```

* 名前が同じであればアノテーション引数は省略可能  
* 属性`required`で必須かどうかを設定  

#### Other Parameters

##### Http Servlet Request and Response

引数に指定することで、リクエストやレスポンスを直接取得することができる。  

```java

@RequestMapping(value = "index", method = RequestMethod.POST)
public String showDetail(HttpServletRequest request, HttpServletResponse response) {
```

##### Http Session

引数にセッションを指定することができる。  

```java
@RequestMapping(value = "index", method = RequestMethod.POST)
public String showDetail(HttpSession session, Model model) {
```

##### Principal

`@AuthenticationPrincipal`を付与した引数を指定することで、認証情報を取得する。  

```java
@RequestMapping(method = RequestMethod.GET)
public String show(
            @AuthenticationPrincipal LoginUser loginUser, 
            Model model, SessionStatus status, HttpServletRequest request) {
```

#### Model Attribute

リクエストをマッピングする前に、`Model`へのバインディングする場合は、`@ModelAttribute`を付与したメソッドを定義する。  
`@RequestMapping`が付与されたメソッドが実行される前に毎回呼び出される。  

```java
	// Form setup
	@ModelAttribute("sampleForm")
	SampleForm setUpSampleForm() {
		return new SampleForm();
	}
```

#### Session Attributes

コントローラ内の画面遷移で持ちまわるデータをセッションにバインディングする場合は、クラスに`@SessionAttributes`を付与する。

```java
@Controller
@RequestMapping("sample")
@SessionAttributes(value = { "sampleSearchForm", "sampleForm" })
public class AsReportController {
```

* `name`だけでなく`type`でクラスを指定することも可能
* リクエストハンドラメソッド内で、`Model#addAttribute(String, Object)`でオブジェクトを設定しセッションに反映

処理が完了したときや開始するときなど、`SessionStatus#setComplete()`でセッションのデータを破棄させることができる。  

```java
	@RequestMapping(value = "search/clear", method = RequestMethod.GET)
	public String searchClear(SessionStatus sessionStatus) {
		sessionStatus.setComplete();
		return "redirect:/samples";
	}
```

* レスポンス後に処理されるため、このメソッド前後でセッションに新たなデータを格納しても、破棄されて無効になってしまうため注意  

#### Forward

戻り値に`forward:`を付与した URL 文字列を指定することで、指定した URL に遷移することができる。  

```java
	@RequestMapping(value = "create", method = RequestMethod.POST)
	public String create(RedirectAttributes attributes) {

		// XXX Do something...

		return "forward:/samples/detail?id=" + sample.getId();
```

#### Redirect

戻り値に`redirect:`を付与した URL 文字列を指定することで、指定した URL にリダイレクトすることができる。  
`RedirectAttributes`を使用して、Spring バージョン`3.1` から導入された Flash Scope でリダイレクト先にパラメータを指定することができる。  

```java
	@RequestMapping(value = "create", method = RequestMethod.POST)
	public String create(RedirectAttributes attributes) {

		// XXX Do something...

		ResultMessages messages = ResultMessages.success().add("success.message.key");
		attributes.addFlashAttribute(messages);
		return "redirect:/samples/detail?id=" + sample.getId();
	}
```

* 外部の URL を直接指定することも可能  

### Rest Controller

TODO 未記載

### Form

フォームは、特に継承やアノテーションの付与などは行わず POJO で作成する。  

```java
public class SampleForm {

	private String sampleName;

	public String getSampleName() {
		return this.sampleName;
	}

	public void setSampleName(String sampleName) {
		this.sampleName = sampleName;
	}
```

#### Validations

フォームへの入力値の妥当性を検証する場合は、検証用のアノテーションを付与する。  

```java
public class SampleForm {
	public static interface Update {};
	public static interface Delete {};

	@NotNull(groups = {Update.class, Delete.class})
	private Integer sampleId;

	@NotNull
	private SampleStatus status;

	@Valid
	List<AnotherSampleForm> anotherSamples;
```

* `groups`属性を指定することで、検証する対象をグループで限定することが可能  
* `@Valid`を付与することで、入れ子になったオブジェクトを検証することが可能  

指定可能なアノテーションは、以下のようなものがある。  

|アノテーション|種別|意味|
|---|---|---|
|`@NotNull`|javax|`null`ではないこと|
|`@Range`|hibernate|`min`以上`max`以下の値であること|
|`@Digits`|javax|整数の桁数が`integer`、小数点以下の桁数が`fraction`|
|`@Length`|hibernate|`min`以上`max`以下の桁数であること|

`@Valid`を付与したコントローラのパラメータに指定し、検証したフォームの処理を実行する。  
検証の結果エラーがあったかどうかは、`BindingResult#hasErrors()`で判定する。  

```java
	@RequestMapping(value = "create", method = RequestMethod.POST)
	public String create(
			@Validated SampleForm sampleForm,
			BindingResult result,
			Model model,
			RedirectAttributes attributes) {

		if (result.hasErrors()) {
			model.addAttribute(new Sample);
			return "as_reports/create";
		}

		// XXX Do something...
```

* フォームが指定されていない場合、`BindingResult`を指定すると`java.lang.IllegalStateException`が発生する。  

    ```java
    java.lang.IllegalStateException: An Errors/BindingResult argument is expected to be declared immediately after the model attribute, the @RequestBody or the @RequestPart arguments to which they apply: public java.lang.String XXXXController.xxxxmethod(.....)
    ```

### View

ビューに当たるリソースを作成する。  
下記は、テンプレートエンジンに Thymeleaf を使用した例。  

```html
<!DOCTYPE html>
<html lang="ja"
      xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/web/thymeleaf/layout">
<head>
  <meta charset="utf-8"/>
  <meta http-equiv="X-UA-Compatible" content="IE=edge"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title layout:title-pattern="$CONTENT_TITLE">Sample</title>
</head>

<body>
</body>
</html>
```

### Configuration

設定は、Spring Boot で定義した例。  

任意の設定クラスに`DispatcherServlet`の初期設定を定義する。

```java
	@Bean
	BeanPostProcessor setUpDispatherServlet() {
		return new BeanPostProcessor() {

			@Override
			public Object postProcessBeforeInitialization(Object bean, String beanName)
					throws BeansException {
				if (bean instanceof DispatcherServlet) {
					((DispatcherServlet) bean).setThrowExceptionIfNoHandlerFound(true);
				}
				return bean;
			}

			@Override
			public Object postProcessAfterInitialization(Object bean, String beanName)
					throws BeansException {
				return bean;
			}
		};
	}
```

`WebMvcConfigurerAdapter`を継承した設定クラスを作成する。  

```java
@Configuration
public class WebMvcConfig extends WebMvcConfigurerAdapter {
```

#### Resource Handlers

リソースの URL にアクセスされた際の設定を定義する。  
ファビコンや静的ファイルの URL とファイルが配置されたクラスパスを紐付け、キャッシュの有無や期間などを指定する。  

```java
@Configuration
public class WebMvcConfig extends WebMvcConfigurerAdapter {

	@Override
	public void addResourceHandlers(ResourceHandlerRegistry registry) {

		registry.addResourceHandler("/favicon.ico")
				.addResourceLocations("classpath:/static/images/favicon.ico")
				.setCachePeriod((int) TimeUnit.DAYS.toSeconds(365))
				.resourceChain(true)
				.addResolver(new GzipResourceResolver())
				.addResolver(new VersionResourceResolver().addContentVersionStrategy("/**"));

		registry.addResourceHandler("/assets/**")
				.addResourceLocations("classpath:/static/", "classpath:/META-INF/resources/webjars/")
				.setCachePeriod((int) TimeUnit.DAYS.toSeconds(365))
				.resourceChain(true)
				.addResolver(new GzipResourceResolver())
				.addResolver(new VersionResourceResolver().addContentVersionStrategy("/**"));
	}
```

#### Exception Handlers

例外が発生した場合の挙動をハンドリングする際は、`@ExceptionHandler`を付与したメソッドを定義する。  
コントローラごとに定義するとそれぞれ遷移先が変更できるようになる。  

```java
	// データなし、サンプルとして TERASOLUNA の例外を使用
	@ExceptionHandler(ResourceNotFoundException.class)
	@ResponseStatus(value = HttpStatus.NOT_FOUND)
	RedirectView resourceNotFoundHandler(ResourceNotFoundException e, HttpServletRequest request) {
		RedirectView redirectView = new RedirectView("/sample");
		FlashMap flashMap = RequestContextUtils.getOutputFlashMap(request);
		// XXX 何かメッセージなどあれば指定
		flashMap.put("resultMessages", e.getResultMessages());
		return redirectView;
	}

	// 排他エラー
	@ExceptionHandler(ObjectOptimisticLockingFailureException.class)
	@ResponseStatus(value = HttpStatus.CONFLICT)
	RedirectView objectOptimisticLockingFailureHandler(
			ObjectOptimisticLockingFailureException e, HttpServletRequest request) {

		// XXX ID が指定されていれば取得可能
		RedirectView redirectView = new RedirectView("/sample/detail?id=" + e.getIdentifier());
		FlashMap flashMap = RequestContextUtils.getOutputFlashMap(request);
		flashMap.put("resultMessages", ResultMessages.error().add(MessageKeys.E_DEI_0005));
		return redirectView;
	}
```

* `@ResponseStatus`でレスポンスのステータスが指定可能  
* `RedirectView`を戻り値としてリダイレクト先を指定  

## Reference

* [Spring MVCのコントローラでの戻り値いろいろ](http://qiita.com/tag1216/items/3680b92cf96eb5a170f0)
