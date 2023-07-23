<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [.shのformatter](#shのformatter)
- [DefaultのTerminalを、Git bashに変更](#defaultのterminalをgit-bashに変更)
- [日本語のbackspace問題](#日本語のbackspace問題)
- [言語毎に、インデントのサイズを規定する](#言語毎にインデントのサイズを規定する)
- [Python 環境](#python-環境)
  - [Python Extention install](#python-extention-install)
  - [pylintの無効化](#pylintの無効化)
  - [code foramat](#code-foramat)
    - [autopep8 install](#autopep8-install)
    - [formatterの指定(defaultで設定済み)](#formatterの指定defaultで設定済み)
    - [code format実行方法](#code-format実行方法)
- [virtual box で黒画面になる](#virtual-box-で黒画面になる)
- [複数PCで設定同期、SettingSync](#複数pcで設定同期settingsync)
  - [初回環境設定](#初回環境設定)
- [設定Upload \& Download](#設定upload--download)
- [markdown preview](#markdown-preview)
- [markdown index 自動生成](#markdown-index-自動生成)
- [plugin install方法](#plugin-install方法)

<!-- /TOC -->

# .shのformatter

shell-formatの拡張機能を使用。

windows版のshfmtは
https://github.com/mvdan/sh/releases
からDL。c:/windows/など、pathの通っているとこ炉にshfmt.exeを格納


# DefaultのTerminalを、Git bashに変更

https://qiita.com/daikiozawa/items/48a9fe0e2898c7dd78ae



# 日本語のbackspace問題

- [ref]Remove backspace control character  
  <https://marketplace.visualstudio.com/items?itemName=satokaz.vscode-bs-ctrlchar-remover>

- To handle with the basic function of VS Code without using this extension, input [\b] for search by typing ⌥⌘F and using .* (⌥⌘R), To search backspaces control character in the document. In addition, you can delete it by pressing Replace All (⌥⌘Enter).

# 言語毎に、インデントのサイズを規定する

- [ref] Visual Studio Codeで言語ごとにインデントの設定をしたい  
<https://ja.stackoverflow.com/questions/34014/visual-studio-codeで言語ごとにインデントの設定をしたい>

settings.json

```json
    // 言語限定
    "[ruby]": {
        // 1 つのタブに相当するスペースの数。`editor.detectIndentation` がオンの場合、この設定はファイル コンテンツに基づいて上書きされます。
        "editor.tabSize": 2
    },
    "[html]": {
        // 1 つのタブに相当するスペースの数。`editor.detectIndentation` がオンの場合、この設定はファイル コンテンツに基づいて上書きされます。
        "editor.tabSize": 2
    },
    "[javascript]": {
        // 1 つのタブに相当するスペースの数。`editor.detectIndentation` がオンの場合、この設定はファイル コンテンツに基づいて上書きされます。
        "editor.tabSize": 2
    },
```

# Python 環境

## Python Extention install

Visual Codeから↓のinstall

https://marketplace.visualstudio.com/items?itemName=donjayamanne.python


## pylintの無効化

pylintは、pythonソースファイルの静的解析Tool.  
importがありませんと、怒られるので、Visual Codeのユーザ設定に、以下記載  
（ホントは怒られ無いよう解決すべき)

```
    // Whether to lint Python files.
    "python.linting.enabled": false
```

## code foramat

### autopep8 install

PEP8はpythonのcoding規約。autopep8は、自動formatter

```sh
$ sudo pip install autopep8
```

### formatterの指定(defaultで設定済み)

ユーザ設定に以下記載

```
    // Provider for formatting. Possible options include 'autopep8' and 'yapf'.
    "python.formatting.provider": "autopep8",
```

### code format実行方法

(mac) SHIFT + option + F


# virtual box で黒画面になる

```sh
$ vi ~/.bashrc

alias code='code --disable-gpu'
```

ubuntu lancher

```sh
$ sudo vi /usr/share/applicaitons/code.desktop

Exe=/usr/share/code/code --disable-gpu %U
```



# 複数PCで設定同期、SettingSync

- [ref] Visual Studio Codeのおすすめ拡張機能 (3/3)  
<http://www.atmarkit.co.jp/ait/articles/1606/22/news044_3.html>

## 初回環境設定

- 拡張機能、"Visual studio Code Setting Sync" install

- github personal access token取得

  - 作成した時に、表示されるtoken（ランダムな文字列の並び）をメモっておくこと。

# 設定Upload & Download

[Upload ]
```
> sync: Upload
```

personal access tokenを要求されるので、入力。

Uploadしたginst IDが表示されるので、メモっておく。


[Download]
```
> sync: Download Setting
```
personal access token, ginst IDを聞かれるので入力。

ginst IDは、
```
<script src="https://gist.github.com/DaaasukeMurata/XXXXXXX.js"></script>`
```
の、XXXXの部分。




# markdown preview

command + V(shift + v)


# markdown index 自動生成

- [ref] Visual Studio CodeでMarkdown目次(TOC)を作成する便利Plugin  
<http://qiita.com/bj1024/items/16ec641dc88f74028192>

plugin install  

https://marketplace.visualstudio.com/items?itemName=AlanWalk.markdown-toc

```
    ext install markdown-toc
```
コマンドパレット(cmd+P）からコマンド実行

[作成]
```
    >TOC Create
```
[更新（保存したら勝手にされる）]
```
    >TOC Update
```
[削除]
```
    >TOC Update
```


# plugin install方法

コマンドパレット(cmd+P）を表示して次のコマンドを入力

    ext install ${library名}


