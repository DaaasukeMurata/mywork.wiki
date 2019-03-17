
<!-- TOC -->

- [forever](#forever)
- [初回設定](#%E5%88%9D%E5%9B%9E%E8%A8%AD%E5%AE%9A)
  - [macにnode.js install](#mac%E3%81%ABnodejs-install)
  - [VS Code拡張機能 ESLintのinstall](#vs-code%E6%8B%A1%E5%BC%B5%E6%A9%9F%E8%83%BD-eslint%E3%81%AEinstall)
  - [tsd install](#tsd-install)
  - [eslint install](#eslint-install)
  - [typings install](#typings-install)
  - [VSCodeの設定](#vscode%E3%81%AE%E8%A8%AD%E5%AE%9A)
    - [VSCode npmのpath設定](#vscode-npm%E3%81%AEpath%E8%A8%AD%E5%AE%9A)
    - [VSCode 静的検証](#vscode-%E9%9D%99%E7%9A%84%E6%A4%9C%E8%A8%BC)
- [Projectごとの設定](#project%E3%81%94%E3%81%A8%E3%81%AE%E8%A8%AD%E5%AE%9A)
  - [typings設定](#typings%E8%A8%AD%E5%AE%9A)
  - [eslint設定](#eslint%E8%A8%AD%E5%AE%9A)
- [ES2015の使用](#es2015%E3%81%AE%E4%BD%BF%E7%94%A8)
  - [Babel（トランスパイラ）](#babel%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B9%E3%83%91%E3%82%A4%E3%83%A9)
  - [Webpack（バンドラ）](#webpack%E3%83%90%E3%83%B3%E3%83%89%E3%83%A9)
- [npmのパッケージ管理](#npm%E3%81%AE%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E7%AE%A1%E7%90%86)
  - [npm init](#npm-init)
  - [npm install](#npm-install)
  - [npm list](#npm-list)

<!-- /TOC -->

# forever 

https://qiita.com/naga3/items/2b069bbf12087ba75bac

# 初回設定

## macにnode.js install

- [ref] Macでnode.jsをインストール、npmコマンドも使用可にする【2017.8月最新版】  
<https://qiita.com/non0311/items/664cf74d9ff4bad9cf46#_reference-5a130893265071bb7d37>

nodebrew(node.jsのver管理)を使ってinstall

```sh
# version
mac-air:~$ mac-air:work$ nodebrew -v
nodebrew 0.9.7
mac-air:~$ node -v
v8.6.0
mac-air:~$ npm -v
5.3.0
```

## VS Code拡張機能 ESLintのinstall

VS Codeの拡張機能から、install

dbaeumer.vscode-eslint

## tsd install

型定義を管理するツール。
typingsに置き換わったため、不要。

## eslint install

```sh
mac-air:~$ npm install eslint -g

mac-air:~$ eslint -v
v4.8.0
```

## typings install

tsdは非推奨になったらしく、typingsに置き換わるらしい。
型定義を管理するツール。

- [ref] TypeScriptの型定義管理ツールTypingsについて  
<https://qiita.com/literalice/items/d83249a5646abcb0bec6>


```sh
$ npm install -g typings

$ typings -v
2.1.1
```

## VSCodeの設定

- [ref] Visual Studio CodeでJavascriptの開発環境を構築する  
<https://qiita.com/rubytomato@github/items/064e8085d8e25d461fbd>

### VSCode npmのpath設定

npmがinstallされていないと警告が出るため、下記設定。（pathはnpmの場所）

[setting.json]
```json
    // 型定義の自動取得に使用される実行可能ファイルへのパスを指定します。TypeScript 2.3.4 以上が必要です。
    "typescript.npm": "/Users/murata/.nodebrew/current/bin/npm"
```

### VSCode 静的検証

[setting.json]
```json
    // JavaScript の検証を有効/無効にします。
    "javascript.validate.enable": true,
```

# Projectごとの設定

## typings設定

作成するprojectの中に入って、

```sh
# typings.jsonの作成
mac-air:javascript$ typings init
```

## eslint設定

eslintrc.jsonっファイルが作成される。

```sh
mac-air:mindsweeper_es2015$ eslint --init
? How would you like to configure ESLint? Answer questions about your style
? Are you using ECMAScript 6 features? Yes
? Are you using ES6 modules? Yes
? Where will your code run? Browser
? Do you use CommonJS? No
? Do you use JSX? No
? What style of indentation do you use? Spaces
? What quotes do you use for strings? Double
? What line endings do you use? Unix
? Do you require semicolons? Yes
? What format do you want your config file to be in? JSON
Successfully created .eslintrc.json file in /Users/murata/work/javascript/mindsweeper_es2015
```

インデントが4じゃないと怒られるため、「.eslintrc.json」のindentを2に変更。
webpackでbundleしたjsファイルでerrとなるため、消してしまっても良いかも。

```json
    "rules": {
        "indent": [
            "error",
            2
        ],
```

"unexpected console statement"と、consoleに対してエラーが出るので`no-console`をoffで上書き

```json
    "rules": {
        "no-console" : "off",
```

文字列がダブルクオーテーションで無いとerrとなるため、quotesのルール削除。

```json
    "rules": {
        // "quotes": [
        //     "error",
        //     "double"
        // ],
```


# ES2015の使用

ES2015では、class, export / importなど便利な機能が用意された。
しかし、ブラウザが新仕様に準拠していないため、そのまま実行出来ない。（2017/10/7, chromeでもimportでerrが出る）

そのため、

- トランスパイル（ES2015のコードを、ES5のコードに変換）

- バンドル（複数のjsファイルを、1つのjsにまとめる）

を実行する必要がある。

## Babel（トランスパイラ）

```sh
# install
mac-air:mindsweeper_es2015$ npm install -D babel-cli babel-preset-es2015

# 設定ファイル作成
mac-air:mindsweeper_es2015$ echo { "presets": ["es2015"] } > .babelrc
```

## Webpack（バンドラ）

```sh
# install
mac-air:mindsweeper_es2015$ npm install -D babel-core babel-loader babel-preset-es2015 webpack
```

設定ファイル作成

[webpack.config.js]
```js
module.exports = {
  // build対象のディレクトリ
  context: __dirname + '/src',
  // 起点となるjsファイル。importしているファイルは自動で読み込まれる
  entry: "./entry.js",
  output: {
    path: __dirname + '/www/js',
    // 出力ファイル名
    filename: 'bundle.js'
  },
  devtool: 'source-map'
  // module: {
  //   // loaderの指定
  //   loaders: {
  //     test: /\.js$/,
  //     exclude: /node_modules/,
  //     loader: "babel-loader",
  //     query: {
  //       presets: ['es2015']
  //     }
  //   }
  // }
};
```

```sh
# 実行。
# "-w"をつけると、ファイルを保存するたびに実行される
# ctrl + cで終了
mac-air:mindsweeper_es2015$ node_modules/.bin/webpack -w
```


# npmのパッケージ管理

## npm init

```sh
$ npm init
```

で、package.jsonファイルが作成される。
package.jsonファイルには、installしたパッケージが記録され、`npm instal`でpackage.jsonに記載されたパッケージがインストールされる。

## npm install

- インストール先は、ローカル or グローバルが指定できる

```sh
# ローカルinstall。node_modulesディレクトリ内にinstallされる
$ npm install hogehoe

# グローバルinstall。system全体で利用できる。
$ npm install -g hogehoge
```

- パッケージ名を指定しない場合、package.jsonに記載されたパッケージがインストール

## npm list

install済みのパッケージの表示。依存関係も表示される。

```sh
# ローカル
$ npm list

# グローバル
$ npm list -g
/Users/murata/.nodebrew/node/v8.6.0/lib
├─┬ eslint@4.8.0
│ ├─┬ ajv@5.2.3
│ │ ├── co@4.6.0
│ │ ├── fast-deep-equal@1.0.0
│ │ ├── json-schema-traverse@0.3.1
│ │ └── json-stable-stringify@1.0.1 deduped
│ ├─┬ babel-code-frame@6.26.0
│ │ ├─┬ chalk@1.1.3
```




