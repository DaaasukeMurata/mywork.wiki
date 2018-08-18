<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [Arduino library作成](#arduino-library%E4%BD%9C%E6%88%90)
    - [The Arduino libraries uses a UppercaseUppercase convention for Library names, and lowercaseUppercase naming convention for the functions.](#the-arduino-libraries-uses-a-uppercaseuppercase-convention-for-library-names-and-lowercaseuppercase-naming-convention-for-the-functions)
    - [keywords.txt](#keywordstxt)
    - [ライブラリ変更時](#%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E5%A4%89%E6%9B%B4%E6%99%82)
    - [ライブラリのアンインストール](#%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
    - [reference:](#reference)
- [viで矢印キーがBとかになる](#vi%E3%81%A7%E7%9F%A2%E5%8D%B0%E3%82%AD%E3%83%BC%E3%81%8Cb%E3%81%A8%E3%81%8B%E3%81%AB%E3%81%AA%E3%82%8B)
- [sshの自動化](#ssh%E3%81%AE%E8%87%AA%E5%8B%95%E5%8C%96)

<!-- /TOC -->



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
