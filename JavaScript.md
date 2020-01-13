# JavaScript

## Description

### 基本

#### 二重否定の論理演算子
値を `boolean` に変換
```javascript
var foo = !!"sample";

// true
console.log(foo);
```

### ECMAScript6 (ECMAScript2015)

#### クラス構文
prototype ベースを、クラス形式の構文で記述できる。

```javascript
// prototype base
var Person = function(name) {
  this.name = name;
};
Person.prototype.sayHello = function() {
  console.log("Hello, I'm " + this.getName());
};
Person.prototype.getName = function() {
  return this.name;
};

// class base
class Person {
  constructor(name) {
    this.name = name;
  }
  sayHello() {
    console.log("Hello, I'm " + this.getName());   
  }
  getName() {
    return this.name;
  }
}
```

#### 分割代入
配列やオブジェクトの要素を、まとめて定義する各変数に分割して代入する。

```javascript
const array = [10, 20, 30];

const item1 = array[0];
const item2 = array[1];
const item3 = array[2];

const [ item1, item2, item3 ] = array; 
```

```javascript
const user = {
    id: "ID0001",
    name: "Taro",
    age: 28,
    birthday: "1990/05/10"
};

const { id, name, age, birthday } = user;
```

#### スプレッド構文
配列やオブジェクトの要素を展開する。

```javascript
const array = { "test", "test2", "test3" };
const array2 = { "test4", "test5" };

const spread = { ...array, ...array2 }
```

### ECMAScript2017

#### async / await
```javascript
async function () {
  const response = await command.getData({ id: "test" });
  if (response.isError()) {
    throw new TypeError("Something error.");
  }
}
```

### 用語

#### カリー化
複数の引数を持つ関数を、単一引数の関数にして、残り引数と戻り値を取る関数を返すように組み替える。

```javascript
const func = (arg, arg2, arg3) => {
  // Do something
};
func("arg", "arg2", "arg3");

const curriedFunc = (arg) => {
  return (arg2) => {
    return (arg3) => {
      // Do something
    };
  };
};
curriedFunc("arg")("arg2")("arg3");
```

<details>
  <summary>DOM 基本</summary>

### HTML DOM Elements

#### id で要素を取得

```javascript
var element = document.getElementById('sample');
```

#### タグで要素を取得

```javascript
var elements = document.getElementsByTagName('p');
```

* 複数の要素が取得される可能性がある

#### class で要素を取得

```javascript
var elements = document.getElementsByClassName('sample');
```

* 複数の要素が取得される可能性がある

### Selectors

#### ID

`#sample`

```html
<div id="sample">
</div>
```

#### Element

`div` `p` `li` etc.

```html
<div>
  <p>sample</p>
  <ul>
    <li></li>
  </ul>
</div>
```

#### Class

`.sample`

```html
<div class="sample">
</div>
```

#### Wild Card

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

#### Multiple selectors

##### AND

`selector1 selector2 ... selectorN` 半角スペースで連結

```javascript
// すべてに合致する要素をすべて取得
var elements = document.querySelector('div #sample1 .sample2');
```

```html
<div id="sample1" class="sample2">
</div>
```

##### OR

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

</details>

## Reference

* [ES2015(ES6) 入門](https://qiita.com/soarflat/items/b251caf9cb59b72beb9b)
* [イマドキのJavaScriptの書き方2018](https://qiita.com/shibukawa/items/19ab5c381bbb2e09d0d9)
* [JS スプレッド演算子を理解する - Qiita](https://qiita.com/akisx/items/682a4283c13fe336c547)
* [Selectors - jQuery 日本語リファレンス](http://semooh.jp/jquery/api/selectors/)
* [JSON.stringifyについて改めて調べる](https://qiita.com/qoAop/items/57d35a41ef9629351c3c)