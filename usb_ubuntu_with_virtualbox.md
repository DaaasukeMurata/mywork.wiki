
<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [ROS lubuntuをvirtual boxで起動したい](#ros-lubuntu%E3%82%92virtual-box%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%97%E3%81%9F%E3%81%84)
- [VirtualBox ExtensionPackのinstall](#virtualbox-extensionpack%E3%81%AEinstall)
- [/dev/disk*を仮想ドライブに割当、起動](#devdisk%E3%82%92%E4%BB%AE%E6%83%B3%E3%83%89%E3%83%A9%E3%82%A4%E3%83%96%E3%81%AB%E5%89%B2%E5%BD%93%E8%B5%B7%E5%8B%95)
        - [vmdk作成](#vmdk%E4%BD%9C%E6%88%90)
        - [Virtual box登録](#virtual-box%E7%99%BB%E9%8C%B2)
    - [VirtualBox Guest Additionsのinstall](#virtualbox-guest-additions%E3%81%AEinstall)
    - [VirtualBox Network設定の変更](#virtualbox-network%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%A4%89%E6%9B%B4)
    - [USB Joystickをlubuntuで使用](#usb-joystick%E3%82%92lubuntu%E3%81%A7%E4%BD%BF%E7%94%A8)
    - [ROS lubuntu USBを勝手にmountしないようにする](#ros-lubuntu-usb%E3%82%92%E5%8B%9D%E6%89%8B%E3%81%ABmount%E3%81%97%E3%81%AA%E3%81%84%E3%82%88%E3%81%86%E3%81%AB%E3%81%99%E3%82%8B)
    - [毎回実施する手順](#%E6%AF%8E%E5%9B%9E%E5%AE%9F%E6%96%BD%E3%81%99%E3%82%8B%E6%89%8B%E9%A0%86)
- [disk permissionの設定(調査中)](#disk-permission%E3%81%AE%E8%A8%AD%E5%AE%9A%E8%AA%BF%E6%9F%BB%E4%B8%AD)
    - [/dev/disk2の権限変更](#devdisk2%E3%81%AE%E6%A8%A9%E9%99%90%E5%A4%89%E6%9B%B4)
    - [VirtualBoxをroot権限で実行](#virtualbox%E3%82%92root%E6%A8%A9%E9%99%90%E3%81%A7%E5%AE%9F%E8%A1%8C)
    - [/dev/disk*のgroupに入る](#devdisk%E3%81%AEgroup%E3%81%AB%E5%85%A5%E3%82%8B)
- [Plop Boot Managerをつかうやり方(未解決)](#plop-boot-manager%E3%82%92%E3%81%A4%E3%81%8B%E3%81%86%E3%82%84%E3%82%8A%E6%96%B9%E6%9C%AA%E8%A7%A3%E6%B1%BA)
- [VirtalBox GuestOSでUSB認識しない場合](#virtalbox-guestos%E3%81%A7usb%E8%AA%8D%E8%AD%98%E3%81%97%E3%81%AA%E3%81%84%E5%A0%B4%E5%90%88)

<!-- /TOC -->

# ROS lubuntuをvirtual boxで起動したい

# VirtualBox ExtensionPackのinstall

VirtualBox、インストールしただけではUSB2.0をGuestOSで使えない。
ExtensionPackのinstallが必要

- [ref] VirtualBoxでUSB2.0を認識させる方法  
<http://ameblo.jp/apple-ojisan/entry-11120073955.html>



# /dev/disk*を仮想ドライブに割当、起動

http://p--q.blogspot.jp/2015/11/virtualboxusb1.html
http://agnipulse.com/2009/07/boot-your-usb-drive-in-virtualbox/


### vmdk作成

USB umount

    $ diskutil umount /Volumes/BOOT
    $ diskutil umount /Volumes/FAT32


vmdk作成

    $ sudo vboxmanage internalcommands createrawvmdk -filename ~/VirtualBox\ VMs/USB_disk2.vmdk -rawdisk /dev/disk2
    $ sudo chmod 666 USB_disk2.vmdk

### Virtual box登録

ストレージに、vmdk登録。
エラーが出る場合は、vmdkファイルのpermission確認。

![img/virtualbox1.png](img/virtualbox1.png)

PAEを有効に変更。(lubuntuが32bit(i386)のため)

![img/virtualbox2.png](img/virtualbox2.png)


## VirtualBox Guest Additionsのinstall

GustOS Typeをubuntu 32bitに変更。

![img/virtualbox3.png](img/virtualbox3.png)

GuestOS起動

Virtualbox Menu -> デバイス -> Guest AdditionsのDiscImage挿入

autorun.sh実行し、インストール。

[動作確認]

解像度が変更できるようになるはず。


## VirtualBox Network設定の変更

Virtual box GuestOSの設定 -> ネットワーク


defaultのNAT設定では、"rasberrypi-<yourname>"などの、名前で解決できなかったため、ブリッジモードに変更。

![img/virtualbox4.png](img/virtualbox4.png)

[動作確認]

    oftec@oftec$ ssh pi@raspberrypi-<yourname>

で接続できればOK

## USB Joystickをlubuntuで使用

Virtual box GuestOSの設定 -> ポート -> USB からデバイスフィルター追加。

![img/virtualbox5.png](img/virtualbox5.png)

[動作確認]

    oftec@oftec$ ls /dev/input/js*

でjsの番号調べて

    oftec@oftec$ jstest /dev/input/js*

で動けばOK




## ROS lubuntu USBを勝手にmountしないようにする

UUIDを調べる

    MacbookAir:~ murata$ diskutil info /Volumes/BOOT\ 1/
    Device Identifier:        disk2s1
    Device Node:              /dev/disk2s1
    Volume UUID:              8F245271-6DCD-38B4-969E-AD8953E53399

    MacbookAir:~ murata$ diskutil info /Volumes/FAT32/
    Device Identifier:        disk2s3
    Device Node:              /dev/disk2s3
    Volume UUID:              7DD5E4B1-6F43-3F0D-AFE7-0F40A9EFFD1E


/etc/fstabに記載

    $ sudo vi /etc/fstab

    UUID=8F245271-6DCD-38B4-969E-AD8953E53399 none    msdos   rw,noauto
    UUID=7DD5E4B1-6F43-3F0D-AFE7-0F40A9EFFD1E none    msdos   rw,noauto


http://www.zone0.net/jp/2007/fstab01.html


## 毎回実施する手順


- disk番号確認

    $ diskutil list

- /dev/disk2の権限変更

    $ sudo chmod 666 /dev/disk2

- USB umount（上の/etc/fstabの設定で、自動マウントを無効にしていれば必要なし）

    $ diskutil umount /Volumes/BOOT
    $ diskutil umount /Volume/FAST32

- VirtualBox起動、実行





# disk permissionの設定(調査中)

8/6 今のところいい解決方法が見つかっていない

## /dev/disk2の権限変更

    & sudo chmod 666 /dev/disk2

結果OK。ただUSB抜き差しで元に戻ってしまうため、毎回必要。

## VirtualBoxをroot権限で実行

未実施。

## /dev/disk*のgroupに入る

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



# Plop Boot Managerをつかうやり方(未解決)

http://p--q.blogspot.jp/2015/11/plop-boot-managerusb.html

試してみたけど、usbをうまく認識してくれなかった。未解決。


# VirtalBox GuestOSでUSB認識しない場合

- HostOSにUSB認識させる

- VirtualBox 仮想マシンの設定 -> ポート -> USB にUSB追加。メーカ、製品名、シリアルNoを空白に

- GuestOS起動

- GuestOS起動中にUSB挿入



