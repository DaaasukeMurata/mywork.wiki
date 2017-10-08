<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [PlantUMLでのレイアウト指定](#plantumlでのレイアウト指定)
- [git 空のブランチ作成](#git-空のブランチ作成)
- [Arduino library作成](#arduino-library作成)
    - [The Arduino libraries uses a UppercaseUppercase convention for Library names, and lowercaseUppercase naming convention for the functions.](#the-arduino-libraries-uses-a-uppercaseuppercase-convention-for-library-names-and-lowercaseuppercase-naming-convention-for-the-functions)
    - [keywords.txt](#keywordstxt)
    - [ライブラリ変更時](#ライブラリ変更時)
    - [ライブラリのアンインストール](#ライブラリのアンインストール)
    - [reference:](#reference)
- [viで矢印キーがBとかになる](#viで矢印キーがbとかになる)
- [sshの自動化](#sshの自動化)

<!-- /TOC -->

# PlantUMLでのレイアウト指定

http://plantuml.com

矢印の間に、right, left, up, downを記載することで指定可

"<-left-" は、 "<-l-"と省略も可

```wsd
Class1 <-left- Class2
```

# git 空のブランチ作成

```sh
# --orphanをつけると、masterとは独立したブランチとなる
$ git checkout --orphan doc

# checkoutしたファイルを管理対象から削除
$ git rm --cached -r .
$ git clean -fd

# commit
$ touch foo
$ git add foo
$ git commit -m 'init'     # `master`にfooというファイルを作ってコミット。
```

# Arduino library作成

## The Arduino libraries uses a UppercaseUppercase convention for Library names, and lowercaseUppercase naming convention for the functions.

library名は、大文字。関数名は小文字のキャメル。

## keywords.txt

クラス名は、KEYWORD1

methodは、KEYWORD2


## ライブラリ変更時

NOTE: After making library changes, before recompiling, you may need to delete the <LibName>.o file which can be found by searching, or in a file similar to: c:\Documents and Settings\Administrator\Local Settings\Temp\build3998508668703718780.tmp

ライブラリの、cppやhを変更した後、*.oを削除しないとエラーになる時がある。
ライブラリの*.oは、tempファイル内に保存されるっぽい。ArduinoIDEを終了 -> 再起動で消えるっぽい。

## ライブラリのアンインストール

Arduinoのワークスペース、/libraries/


## reference:

http://playground.arduino.cc/Code/Library


# viで矢印キーがBとかになる

vi互換が原因らしい。互換モード解除

    :set nocompatible


# sshの自動化

~/.ssh/config

    # RasberryPi3 
    Host _pi
    HostName 128.247.77.200
    User pi
    Port 22
    # IdentityFile ~/.ssh/[秘密鍵ファイル名]

と書いておくと、

    ssh _pi

で接続できるようになる。
