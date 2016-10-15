<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [virtual box で黒画面になる](#virtual-box-黒画面)
- [複数PCで設定同期、SettingSync](#複数pc設定同期settingsync)
    - [初回環境設定](#初回環境設定)
- [設定Upload & Download](#設定upload-download)
- [markdown preview](#markdown-preview)
- [markdown index 自動生成](#markdown-index-自動生成)
- [plugin install方法](#plugin-install方法)

<!-- /TOC -->

# virtual box で黒画面になる

```
$ vi ~/.bashrc

alias code='code --disable-gpu'
```

ubuntu lancher

```
$ sudo vi /usr/share/applicaitons/code.desktop

Exec=/usr/share/code/code --disable-gpu --new-window %U
```



# 複数PCで設定同期、SettingSync

http://www.atmarkit.co.jp/ait/articles/1606/22/news044_3.html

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

http://qiita.com/bj1024/items/16ec641dc88f74028192

plugin install  
https://marketplace.visualstudio.com/items?itemName=AlanWalk.markdown-toc


    ext install markdown-toc

コマンドパレット(cmd+P）からコマンド実行

[作成]

    >TOC Create

[更新（保存したら勝手にされる）]

    >TOC Update

[削除]

    >TOC Update



# plugin install方法

コマンドパレット(cmd+P）を表示して次のコマンドを入力

    ext install ${library名}


