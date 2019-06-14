# JavaScript

## Description

### HTML DOM Elements

#### Finding HTML Element

##### Find by ID

```javascript
var element = document.getElementById('sample');
```

* 引数に ID を指定

##### Find by Tag name

```javascript
var elements = document.getElementsByTagName('p');
```

* 引数に要素名を指定
* 複数の要素が取得される可能性がある

##### Find by Class name

```javascript
var elements = document.getElementsByClassName('sample');
```

* 引数に`class`名を指定
* 複数の要素が取得される可能性がある

### Selectors

任意のエレメントを DOM ツリーから選び出すための書式。  

#### Basic

##### ID

`#sample`

```html
<div id="sample">
</div>
```

##### Element

`div` `p` `li` etc.

```html
<div>
  <p>sample</p>
  <ul>
    <li></li>
  </ul>
</div>
```

##### Class

`.sample`

```html
<div class="sample">
</div>
```

##### Wild Card

`*`

```javascript
// sample で始まる class の要素をすべて取得
var elements = document.querySelector('.sample*');
```

```html
<div class="sample1">
  <p class="sample1-1"></p>
</div>
<div class="sample2"></div>
```

##### Multiple selectors

###### AND

`selector1 selector2 ... selectorN` 半角スペースで連結

```javascript
// すべてに合致する要素をすべて取得
var elements = document.querySelector('div #sample1 .sample2');
```

```html
<div id="sample1" class="sample2">
</div>
```

###### OR

`selector1, selector2, ..., selectorN` カンマで連結

```javascript
// いずれかに合致する要素をすべて取得
var elements = document.querySelector('#sample1, .sample2, div');
```

```html
<div>
  <p id="sample1">sample</p>
  <ul class="sample2">
    <li></li>
  </ul>
</div>
```

## Reference

* [Selectors - jQuery 日本語リファレンス](http://semooh.jp/jquery/api/selectors/)
* [JSON.stringifyについて改めて調べる](https://qiita.com/qoAop/items/57d35a41ef9629351c3c)