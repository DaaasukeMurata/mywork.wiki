<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [ROS lubuntuをvirtual boxで起動したい](#ros-lubuntuvirtual-box起動)
	- [[準備]VirtualBoxでUSB2.0を使う](#準備virtualboxusb20使)
	- [やりかた](#)
	- [VirtualBoxのコマンドを使うやり方](#virtualbox使方)
		- [vmdk作成](#vmdk作成)
		- [Virtual box登録](#virtual-box登録)
		- [毎回実施する手順](#毎回実施手順)
	- [disk permissionの設定](#disk-permission設定)
		- [/dev/disk2の権限変更](#devdisk2権限変更)
		- [VirtualBoxをroot権限で実行](#virtualboxroot権限実行)
		- [/dev/disk*のgroupに入る](#devdiskgroup入)
	- [Plop Boot Managerをつかうやり方](#plop-boot-manager方)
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

## [準備]VirtualBoxでUSB2.0を使う

VirtualBox、インストールしただけではUSB2.0をTargetOSで使えない。
ExtensionPackのinstallが必要

http://ameblo.jp/apple-ojisan/entry-11120073955.html

## やりかた

## VirtualBoxのコマンドを使うやり方

http://p--q.blogspot.jp/2015/11/virtualboxusb1.html
http://agnipulse.com/2009/07/boot-your-usb-drive-in-virtualbox/


### vmdk作成

USB umount

    $ diskutil umount /Volumes/Untitled

vmdk作成

    $ sudo vboxmanage internalcommands createrawvmdk -filename ~/VirtualBox\ VMs/USB_disk2.vmdk -rawdisk /dev/disk2
    $ sudo chmod 666 USB_disk2.bmdk

### Virtual box登録

ストレージに、vmdk登録。
エラーが出る場合は、vmdkファイルのpermission確認。

![img/virtualbox1.png](img/virtualbox1.png)

PAEを有効にしないと起動しない(ROS lubuntu がi386だから？)

![img/virtualbox2.png](img/virtualbox2.png)


### 毎回実施する手順

- USB umount'$ diskutil umount /Volumes/Untitled'

- VirtualBox起動、実行




## disk permissionの設定

8/6 今のところいい解決方法が見つかっていない

### /dev/disk2の権限変更

    & sudo chmod 666 /dev/disk2

結果OK。ただUSB抜き差しで元に戻ってしまうため、毎回必要。

### VirtualBoxをroot権限で実行

未実施。

### /dev/disk*のgroupに入る

http://kokufu.blogspot.jp/2015/09/virtualbox-raw-disk-vmdk.html

/dev/disk*のgroupを調べる。以下では、"operator"

    MacbookAir:VirtualBox VMs murata$ ls -al /dev/disk*
    brw-r-----  1 root  operator    1,   0  8  6 13:41 /dev/disk0
    brw-r-----  1 root  operator    1,   1  8  6 13:41 /dev/disk0s1
    brw-r-----  1 root  operator    1,   3  8  6 13:41 /dev/disk0s2
    brw-r-----  1 root  operator    1,   2  8  6 13:41 /dev/disk0s3
    brw-r-----  1 root  operator    1,   4  8  6 13:41 /dev/disk1
    brw-r-----  1 root  operator    1,   5  8  7 12:12 /dev/disk2
    brw-r-----  1 root  operator    1,   6  8  7 12:12 /dev/disk2s1
    brw-r-----  1 root  operator    1,   7  8  7 12:12 /dev/disk2s2


自分をdiskのgroup(operator)に追加

macの例(ubuntuでは、gpasswd)

    $ sudo dscl . -append /Groups/operator GroupMembership murata

groupを見て、"operator"が追加されているのを確認

    MacbookAir:VirtualBox VMs murata$ groups
    staff operator everyone localaccounts _appserverusr admin _appserveradm _lpadmin _appstore _lpoperator _developer com.apple.access_ftp com.apple.access_screensharing com.apple.access_ssh

結果NG, mac os xではgroupのoperatorに、write権限がない。

http://apple.stackexchange.com/questions/114514/can-the-default-permissions-on-dev-disk-be-changed



## Plop Boot Managerをつかうやり方

http://p--q.blogspot.jp/2015/11/plop-boot-managerusb.html

試してみたけど、usbをうまく認識してくれなかった。未解決。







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
