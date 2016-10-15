<!-- TOC -->

- [reference:](#reference)
- [ubuntu 14.04 install](#ubuntu-1404-install)
- [環境設定](#環境設定)
    - [apt-get](#apt-get)
    - [領域増加](#領域増加)
    - [wifi用ソフト追加](#wifi用追加)
    - [desktop install](#desktop-install)
    - [SSH](#ssh)
    - [avahi daemon](#avahi-daemon)
    - [vnc server](#vnc-server)
- [ROS](#ros)

<!-- /TOC -->

# reference:
http://qiita.com/mechamogera/items/2c21b125937b70a80aca
https://tiryoh.com/blog/archives/859
https://wiki.ubuntu.com/ARM/RaspberryPi#Download-1


# ubuntu 14.04 install

Download
https://wiki.ubuntu.com/ARM/RaspberryPi#Download-1

file :2015-04-06-ubuntu-trusty.zip

macでimageをsdカードに書き込み

```
mac$ diskutil list
// /dev/disk*の番号確認

// 以下、/dev/disk2の場合
mac$ diskutil umount /dev/disk2
mac$ diskutil umountDisk /dev/disk2
mac$ sudo dd bs=1m if=./2015-04-06-ubuntu-trusty.img of=/dev/rdisk2
```

# 環境設定

以下、RaspberryPi2での操作

## apt-get

 起動後、有線でinternet接続し、
```
$ sudo apt-get update
$ sudo apt-get upgrade
```

## 領域増加
    $ sudo fdisk /dev/mmcblk0
- 削除 (d, 2)
- 再作成 (n, p, 2, enter, enter)
- 終了 (w)


再起動

    $ sudo reboot

    $ sudo resize2fs /dev/mmcblk0p2

swap確保

    $ sudo apt-get install dphys-swapfile

## wifi用ソフト追加
```
$ sudo apt-get install linux-firmware
```

## desktop install
```
$ sudo apt-get install lubuntu-desktop
```


## SSH
```
$ sudo apt-get install openssh-server
```

静的ipに変更
```
$ /etc/network/interface

// eth0設定をコメントアウトし、下記に修正
allow-hotplug eth0
iface eth0 inet static
address 128.247.77.200 #任意
netmask 255.255.255.0
```

terminalの$より前色変更（PCと間違えるため）
```
$ vi ~/.bashrc

export PS1="\[\e]0;\u@\h: \w\a\]${debian_chroot:+($debian_chroot)}\[\033[1;33m\]\h:\W$\[\033[0m\] "
```

http://www.yoheim.net/blog.php?q=20140309

http://d.hatena.ne.jp/riocampos+tech/20130528/p6



## avahi daemon
```
$ sudo apt-get install avahi-daemon

$ sudo vi /etc/hostname
rpi2-daisuke # 任意

$ sudo vi /etc/hosts
127.0.1.1    rpi2-daisuke # /etc/hostnameと同じ名称に変更
```

## vnc server
```
$ sudo apt-get tightvncserver
```

lubuntu用に設定。
```
$ vi ~/.vnc/xstartup

#/etc/X11/Xsession
openbox &
/usr/bin/lxsession -s Lubuntu -e LXDE &
```


# ROS




