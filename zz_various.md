<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [ROS lubuntuをvirtual boxで起動したい](#ros-lubuntuvirtual-box起動)
	- [VirtualBoxでUSB2.0を使う](#virtualboxusb20使)
	- [Plop Boot Manager](#plop-boot-manager)
- [Arduino library作成](#arduino-library作成)
	- [The Arduino libraries uses a UppercaseUppercase convention for Library names, and lowercaseUppercase naming convention for the functions.](#the-arduino-libraries-uses-a-uppercaseuppercase-convention-for-library-names-and-lowercaseuppercase-naming-convention-for-the-functions)
	- [keywords.txt](#keywordstxt)
	- [ライブラリ変更時](#変更時)
	- [ライブラリのアンインストール](#)
	- [reference:](#reference)
- [viで矢印キーがBとかになる](#vi矢印b)
- [sshの自動化](#ssh自動化)

<!-- /TOC -->


# ROS lubuntuをvirtual boxで起動したい

## VirtualBoxでUSB2.0を使う

VirtualBox、インストールしただけではUSB2.0をTargetOSで使えない。
ExtensionPackのinstallが必要

http://ameblo.jp/apple-ojisan/entry-11120073955.html

## Plop Boot Manager

http://p--q.blogspot.jp/2015/11/plop-boot-managerusb.html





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
