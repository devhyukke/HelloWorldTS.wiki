# Thymeleaf

## Description

XML, XHTML, HTMLを使用したテンプレートを変換する Java のテンプレートエンジン。  

## Usage

### HTML

#### Basic

HTML に Thymeleaf のレイアウトを指定する。  

```html
<!DOCTYPE html>
<html lang="ja"
      xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/web/thymeleaf/layout">
<head>
  <meta charset="utf-8"/>
  <meta http-equiv="X-UA-Compatible" content="IE=edge"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Sample</title>
```

#### Thymeleaf Layout Dialect

ベースとなるテンプレートページに、各コンテンツページを組み込んで生成することができる。  
コンテンツページに`layout:decorator`を指定する。  
全体的に読み込むスタイルシートやスクリプトファイルは、個別に指定する必要はなくなる。  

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

ベースとするテンプレートページの例は以下の通り。  
`layout:title-pattern="$CONTENT_TITLE"`を指定することで、各コンテンツのタイトルを反映することができる。  
テンプレートページに指定した`layout:fragment="content"`の箇所に、各コンテンツページの同属性の箇所が埋め込まれる形になる。  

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
