# Selenium メモ
## 概要
Seleniumは、クロスブラウザ、クロスプラットフォームのUTテストツール。
ブラウザを立ち上げ、その要素を操作、取得して、想定される状態をテストすることができる。

## 使用方法 
### Selenium Server
1. Selenium Server および各ブラウザに対するドライバを[[サイト|http://www.seleniumhq.org/download/]]からダウンロード
    * サーバは 「selenium-server-standalone-x.x.x.jar」を使用
    * ブラウザが Internet Explorer の場合は、「Internet Explorer Driver Server (IEDriverServer.exe)」を使用
    * ブラウザが Firefox の場合は、ドライバは不要
    * ブラウザが Google Chrome の場合は、「Third Party Browser Driver (chromedriver.exe)」を使用
1. ローカルにフォルダを作成し、ダウンロードしたJarおよびドライバexeファイルを格納
1. Windowsのコマンドプロンプトから、作成したフォルダに移動
1. Javaコマンドを実行して、サーバを起動  
Webドライバのオプションを指定しないと、テストプログラム側で実行時にドライバのパスが把握できないためにエラーになる
    ```
    > java -jar selenium-server-standalone-2.45.0.jar -Dwebdriver.chrome.driver=chromedriver.exe -Dwebdriver.ie.driver=IEDriverServer.exe
    ```
1. サーバを停止する場合は、`Ctrl + C`を押下

### テストプログラム
#### Node.js

TODO

## 参考
* [[Selenium - Web Browser Automation|http://www.seleniumhq.org/]]
* [[入門、Selenium - Seleniumの仕組み - CodeGrid|https://app.codegrid.net/entry/selenium-1]]
* [[selenium-webdriver - npm|https://www.npmjs.com/package/selenium-webdriver]]
