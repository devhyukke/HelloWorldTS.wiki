# Spring Boot

## Description

Spring の各種フレームワークを統合し、各種設定の簡略化と Tomcat を組み込みで動かせるようにしたフレームワーク。  

## Usage

### Dependencies

Gradle による依存関係の例は、以下の通り。  

```gradle
// バックBLプロジェクト
project(':xxxx-domain') {
    apply plugin: 'spring-boot'

    dependencies {
        compile group: "org.springframework.boot", name: "spring-boot-starter-data-jpa"
    }
}
// フロントWebプロジェクト
project(':xxxx-web') {
    apply plugin: 'spring-boot'
    apply plugin: 'org.hidetake.ssh'

    dependencies {
        compile project(':xxxx-domain')
        compile group: "org.springframework.boot", name: "spring-boot-starter-web"
        compile group: "org.springframework.boot", name: "spring-boot-starter-thymeleaf"
    }
}
```

### Development

Spring Boot によるアプリケーションを起動するためのエントリーポイントとなるクラスを作成する。  

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.ScopedProxyMode;
import org.springframework.data.jpa.repository.config.EnableJpaRepositories;

@Configuration
@EnableAutoConfiguration
@ComponentScan(
		basePackages = {"jp.ne.hyukke.tose", "asset.pipeline.springboot"},
		scopedProxy = ScopedProxyMode.TARGET_CLASS)
// XXX JPA のリポジトリを有効にする際の設定
@EnableJpaRepositories(repositoryFactoryBeanClass = CommonRepositoryFactoryBean.class)
public class App {
	public static void main(String[] args) {
		SpringApplication.run(App.class, args);
	}
}
```

リクエストをハンドリングするコントローラを作成する。  

```java
@Controller
@RequestMapping("samples")
public class SampleController {

	@RequestMapping(value = "index", method = RequestMethod.GET)
	public String show(Model model) {

		return "index";
	}
}
```

`index.html`などのサンプルを配置する。  

### Run

ビルドして生成される Jar を起動する。  

```
　　gradle build  
　　java -jar build\libs\spring-boot-hello-world-0.0.1-SNAPSHOT.jar
```

ブラウザで `http://localhost:8080`にアクセスする。  

## Reference

* [Spring Boot 使い方メモ](http://qiita.com/opengl-8080/items/05d9490d6f0544e2351a)
* [Spring Boot Reference Guide](http://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/)
* [SpringBootとGradleでHelloWorld](http://qiita.com/toruuetani/items/290d22a42c33c73831da)
* [SpringBoot(with Thymeleaf)](http://qiita.com/uzresk/items/31a4585f7828c4a9334f)
