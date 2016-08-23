# React.js

## Description

Facebook が開発し OSS として公開している、 UI パーツを作成するための JavaScript ライブラリ。  

### Feature

* MVC モデルにおける View を担当
* コンポーネントの組み合わせで実装
    * 各 UI パーツをコンポーネント（部品）として定義し、それらを組み合わせることで画面を構築
    * HTML において親子関係になる要素をそれぞれ親ごと子ごとにコンポーネント化する形が基本
        * 親がステートを保持し、それらを操作するメソッドを提供
        * 親のステートやメソッドをデータとして子が受け取り、それを View に反映していくイメージ
        * ステートを保持するコンポーネントを親に集約し、最小限にすることで管理しやすい構造を実現
* Virtual DOM という仕組みを導入
    * 現時点での DOM を json 形式でメモリ上に書き出すことで仮想化する DOM のこと
    * 仮想化した DOM に対して一通りの変更を加え、 仮想化前との差分を Real DOM に反映することで、高速で動作するパフォーマンスを実現
* jQuery と共存可能

## Requirement

TODO

## Usage

### Component - コンポーネント

`React#createClass({})`を使用して、コンポーネントを作成する。  

```javascript
var Sample = React.createClass({
    render: function() {
        return (
            <section id="sample" className="sample">
                <h1>Sample Page</h1>
                <p>This is sample page.</p>
            </section>
        );
    }
});
```

* 引数にオプションを指定
    * `#render`メソッドで返却された要素がコンポーネント化
* HTML の属性は基本的にそのまま記述
    * 'class'属性は、`className`として記述
* 繰り返し描画するようなコンポーネントがある場合に、`key`が付与されていないと差分レンダリングできないため、警告が出力されてしまう

    ```javascript
return <Todo data={sample} key={sample.id} />;
    ```

    ```
Warning: Each child in an array or iterator should have a unique "key" prop. Check the render method of `TodoList`. See https://fb.me/react-warning-keys for more information.
    ```

### DOM Rendering - DOM の描画

`ReactDOM#render`で DOM を描画する。  

```javascript
ReactDOM.render(
    <Sample />,
    document.getElementsByTagName('main')[0]
);
```

* 第一引数にコンポーネントを、第二引数に描画する対象の要素を指定

## Reference

* [チュートリアル｜React](https://facebook.github.io/react/docs/tutorial-ja-JP.html)
* [5分で理解する React.js - Qiita](http://qiita.com/tomzoh/items/7fabe7cb57dd96425867)
* [出来る限り短く説明するReact.js入門 - Qiita](http://qiita.com/rgbkids/items/8ec309d1bf5e203d2b19)
* [Virtual DOM とは](http://js.hatenadiary.com/entry/2015/11/29/132556)
