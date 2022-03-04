<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [日本語のbackspace問題](#%E6%97%A5%E6%9C%AC%E8%AA%9E%E3%81%AEbackspace%E5%95%8F%E9%A1%8C)
- [言語毎に、インデントのサイズを規定する](#%E8%A8%80%E8%AA%9E%E6%AF%8E%E3%81%AB%E3%82%A4%E3%83%B3%E3%83%87%E3%83%B3%E3%83%88%E3%81%AE%E3%82%B5%E3%82%A4%E3%82%BA%E3%82%92%E8%A6%8F%E5%AE%9A%E3%81%99%E3%82%8B)
- [Python 環境](#python-%E7%92%B0%E5%A2%83)
    - [Python Extention install](#python-extention-install)
    - [pylintの無効化](#pylint%E3%81%AE%E7%84%A1%E5%8A%B9%E5%8C%96)
    - [code foramat](#code-foramat)
        - [autopep8 install](#autopep8-install)
        - [formatterの指定(defaultで設定済み)](#formatter%E3%81%AE%E6%8C%87%E5%AE%9Adefault%E3%81%A7%E8%A8%AD%E5%AE%9A%E6%B8%88%E3%81%BF)
        - [code format実行方法](#code-format%E5%AE%9F%E8%A1%8C%E6%96%B9%E6%B3%95)
- [virtual box で黒画面になる](#virtual-box-%E3%81%A7%E9%BB%92%E7%94%BB%E9%9D%A2%E3%81%AB%E3%81%AA%E3%82%8B)
- [複数PCで設定同期、SettingSync](#%E8%A4%87%E6%95%B0pc%E3%81%A7%E8%A8%AD%E5%AE%9A%E5%90%8C%E6%9C%9Fsettingsync)
    - [初回環境設定](#%E5%88%9D%E5%9B%9E%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)
- [設定Upload & Download](#%E8%A8%AD%E5%AE%9Aupload--download)
- [markdown preview](#markdown-preview)
- [markdown index 自動生成](#markdown-index-%E8%87%AA%E5%8B%95%E7%94%9F%E6%88%90)
- [plugin install方法](#plugin-install%E6%96%B9%E6%B3%95)

<!-- /TOC -->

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


