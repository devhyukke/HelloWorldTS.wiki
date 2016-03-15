# Spring Web MVC

## Description

Spring で Web アプリケーションを作るための機能を提供するフレームワーク。  

## Usage

### Controller

#### Basic

`@Controller`を付与してコントローラを作成する。  
`@RequestMapping`でリクエストのハンドリング先を指定する。  
戻り値に指定するものは、JSP やテンプレートエンジンを組み込んだ HTML など。  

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

#### Arguments

TODO

* SessionStatus
* Model
* Request Parameter
* BindingResult
* Redirect Attributes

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
@SessionAttributes(value = { "sampleForm", "samplePageable" })
public class AsReportController {
```

### Form

#### Basic

フォームは、特に何も指定せず POJO で作成する。  

```java
public class SampleForm {

	private String sampleName;
```

#### Validations

TODO 未記載

### View

#### Basic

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

#### Basic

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
`@ResponseStatus`でレスポンスのステータスが指定できる。  
`RedirectView`を戻り値としてリダイレクト先を指定する。  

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

## Reference

* [Spring MVCのコントローラでの戻り値いろいろ](http://qiita.com/tag1216/items/3680b92cf96eb5a170f0)
