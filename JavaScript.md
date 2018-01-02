
<!-- TOC -->

- [初回設定](#初回設定)
    - [macにnode.js install](#macにnodejs-install)
    - [VS Code拡張機能 ESLintのinstall](#vs-code拡張機能-eslintのinstall)
    - [tsd install](#tsd-install)
    - [eslint install](#eslint-install)
    - [typings install](#typings-install)
    - [VSCodeの設定](#vscodeの設定)
        - [VSCode npmのpath設定](#vscode-npmのpath設定)
        - [VSCode 静的検証](#vscode-静的検証)
- [Projectごとの設定](#projectごとの設定)
    - [typings設定](#typings設定)
    - [eslint設定](#eslint設定)
- [ES2015の使用](#es2015の使用)
    - [Babel（トランスパイラ）](#babelトランスパイラ)
    - [Webpack（バンドラ）](#webpackバンドラ)

<!-- /TOC -->

# 初回設定

## macにnode.js install

https://qiita.com/non0311/items/664cf74d9ff4bad9cf46#_reference-5a130893265071bb7d37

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

https://qiita.com/literalice/items/d83249a5646abcb0bec6


```sh
$ npm install -g typings

$ typings -v
2.1.1
```

## VSCodeの設定

https://qiita.com/rubytomato@github/items/064e8085d8e25d461fbd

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
