
# macにnode.js install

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

# VS Code の設定

https://qiita.com/rubytomato@github/items/064e8085d8e25d461fbd

## 拡張機能 ESLintのinstall

VSCodeの拡張機能から、install

dbaeumer.vscode-eslint

## tsd install

## eslint install

```sh
mac-air:~$ tsd --version
>> tsd 0.6.5

mac-air:~$ eslint -v
v4.8.0
```

## typings install

tsdは非推奨になったらしく、typingsに置き換わるらしい。

https://qiita.com/literalice/items/d83249a5646abcb0bec6


```sh
$ npm install -g typings

$ typings -v
2.1.1
```

## typings実行

作成するprojectの中に入って、

```sh
# typings.jsonの作成
mac-air:javascript$ typings init

mac-air:javascript$ typings install dt~node --global
```

## npmのpath設定

npmがinstallされていないと警告が出るため、下記設定。（pathはnpmの場所）

```
    // 型定義の自動取得に使用される実行可能ファイルへのパスを指定します。TypeScript 2.3.4 以上が必要です。
    "typescript.npm": "/Users/murata/.nodebrew/current/bin/npm"
```

