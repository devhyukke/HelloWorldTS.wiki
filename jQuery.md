# jQuery

## Description

JavaScript によるコードを容易に記述できるようにした軽量なライブラリ  

## Usage

### Objects - オブジェクト

```javascript
// Elements
var $element1 = jQuery('div#sample');
var $element2 = $('p.sample');
// Document
var $document = $(document);
// Window
var $window = $(window);
```

* 別名として`$`のみでオブジェクトを生成するメソッドの呼び出しが可能
* jQuery のオブジェクトがわかるように、変数名に`$`を付与する命名規則としている

### Methods - メソッド

```javascript
var $element = $('#sample');
alert($element.val());
```

### API

#### Selectors - セレクタ

##### Basic

基本的な構文は、[JavaScript#Selectors](https://github.com/hyukke/HelloWorldTS/wiki/JavaScript#selectors) を参照。  

#### Attributes - 属性

##### attribute

```javascript
var id = $('#sample').attr('id');
```

##### value

```javascript
var val = $('#sample').val();
```

## Reference

* [jQuery 日本語リファレンス](http://semooh.jp/jquery/)
* [jQuery入門講座](http://www.jquerystudy.info/index.html)
* [jQuery - いろんなセレクタ指定方法＋αを覚えて、目的の要素をさくっと取得する！](http://www.detelu.com/blog/2011/11/jquery-selector-traversing/)
