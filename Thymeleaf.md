# Thymeleaf

## Description

XML, XHTML, HTMLを使用したテンプレートを変換する Java のテンプレートエンジン。  

## Usage

### HTML

Thymeleaf は`th:`を付与した属性を解釈して HTML を生成する。  
`html`要素に対して、記述した`th:`を Thymeleaf に解釈させるための名前空間を指定し、HTML を生成する。  

```html
<!DOCTYPE html>
<html lang="ja" xmlns:th="http://www.thymeleaf.org">
<head>
  <meta charset="utf-8"/>
  <meta http-equiv="X-UA-Compatible" content="IE=edge"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Sample</title>
</head>
<body>
  <div>
    <span th:text="Something text">Override text</span>
  </div>
```

#### Layout Dialect

##### Template Decorator

ベースとなるテンプレートページは Decorator と呼ばれる。  
名前空間（xmlns）にレイアウトを指定する、  
テンプレートページの例は以下の通り。  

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

  <link rel="shortcut icon" th:href="@{/assets/images/favicon.ico}" type="image/vnd.microsoft.icon"/>
  <link rel="icon" th:href="@{/assets/images/favicon.ico}" type="image/vnd.microsoft.icon"/>

  <!-- XXX Reading CSS Files... -->
</head>

<body class="layout">
  <div th:replace="fragments/header :: header"></div>
  <div class="side">
    <div th:replace="fragments/menu :: menu"></div>
  </div>
  <div class="main main-spread">
    <div layout:fragment="content"></div>
    <div th:replace="fragments/contentFooter :: contentFooter"></div>
  </div>

  <!-- XXX Reading Script Files... -->

</body>
</html>
```

* テンプレートページに指定した`layout:fragment="content"`の箇所に、各コンテンツページの同属性の箇所が埋め込まれる  
* `layout:title-pattern="$CONTENT_TITLE"` 各コンテンツのタイトルを反映することが可能  

##### Template Fragment

テンプレートページに対して、各コンテンツページは Fragment と呼ばれる。  
コンテンツページには、テンプレートページと同様に名前空間にレイアウトを指定し、`layout:decorator`でテンプレートページを指定する。  
コンテンツページ内の主要部分を置き換えるようにした例は以下の通り。  

```html
<!DOCTYPE html>
<html lang="ja"
      xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/web/thymeleaf/layout"
      layout:decorator="layout">
<head>
  <title>サンプル検索</title>
</head>
<body>
  <div layout:fragment="content">
    <!-- XXX Something Contents... -->
```

* `html`の属性において、 Decorator がページ全体に適用されるように指定
* 全体的に読み込むスタイルシートやスクリプトファイルは、個別の指定は不要  
* コンテンツページに指定した`layout:fragment`が、テンプレートページの同属性の箇所に置き換わる

スクリプトの読み込みを置き換えるようにした例は以下の通り。  

```html
  <!-- Decorator -->
  <div layout:fragment="contentScripts" th:remove="tag"></div>
</body>
```

```html
  <!-- Fragment -->
  <div layout:fragment="contentScripts">
    <script th:src="@{/js/xxxx.js}"></script>
  </div>
</body>
```

#### Standard Expression Syntax

HTML 要素に特殊な属性および式を埋め込むことによって、置換された HTML が生成される。  

##### Variable Expression

`th:`から始まる属性に変数式`${...}`を指定すると、指定した値によって要素が置換される。  
テキストが指定されていても上書きされる。  

```html
    <p th:text="${sample.sampleId}">0001</p>
```

##### Selection Variable Expression

`th:object`によって選択したオブジェクトのプロパティは、選択変数式`*{...}`で指定することができる。  

```html
    <div th:object=${sample}>
        <p th:text="*{sampleId}"></p>
    </div>
```

##### Link URL Expression

URL を指定する際は、リンク URL 式`@{...}`を指定することができる。  
絶対 URL に加え、相対 URL も指定することが可能。  

```html
    <div>
        <!-- 絶対 URL -->
        <a href="sample.html" th:href="@{http://www.sample.co.jp}">Absolute URL</a>
        <!-- ページ相対 URL -->
        <a href="sample.html" th:href="@{sample/search.html}">Related Page URL</a>
        <!-- コンテキスト相対 URL -->
        <a href="sample.html" th:href="@{/sample/search}">Related Context URL</a>
        <!-- サーバー相対 URL 、同じサーバ内の異なるコンテキストの URL を指定 -->
        <a href="sample.html" th:href="@{~/another/sample/search}">Related Server URL</a>
        <!-- プロトコル相対 URL -->
        <a href="sample.html" th:href="@{//sample.co.jp/sample.js}">Related Protocol URL</a>
    </div>
```

## Reference

* [Tutorial: Using Thymeleaf (ja)](http://www.thymeleaf.org/doc/tutorials/2.1/usingthymeleaf_ja.html)
* [Tutorial: Thymeleaf + Spring](http://www.thymeleaf.org/doc/tutorials/2.1/thymeleafspring.html)
* [thymeleaf 2.0.5 API](http://www.thymeleaf.org/apidocs/thymeleaf/2.0.5/index.html)
* [Thymeleafの機能メモ](http://qiita.com/rubytomato@github/items/ac65c2203d16d1a1bbd7)
