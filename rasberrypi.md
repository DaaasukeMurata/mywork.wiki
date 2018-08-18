<!-- TOC -->

- [ubuntu 14.04](#ubuntu-1404)
    - [reference:](#reference)
    - [ubuntu 14.04 install](#ubuntu-1404-install)
- [環境設定](#%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)
    - [apt-get](#apt-get)
    - [領域増加](#%E9%A0%98%E5%9F%9F%E5%A2%97%E5%8A%A0)
    - [wifi用ソフト追加](#wifi%E7%94%A8%E3%82%BD%E3%83%95%E3%83%88%E8%BF%BD%E5%8A%A0)
    - [desktop install](#desktop-install)
    - [SSH](#ssh)
    - [avahi daemon](#avahi-daemon)
    - [vnc server](#vnc-server)
    - [CUI起動](#cui%E8%B5%B7%E5%8B%95)
- [ROS](#ros)
    - [reference](#reference)
- [ros indigo install](#ros-indigo-install)
    - [準備](#%E6%BA%96%E5%82%99)
    - [環境設定](#%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)
- [vimの設定](#vim%E3%81%AE%E8%A8%AD%E5%AE%9A)
    - [vimインストール](#vim%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
    - [color変更](#color%E5%A4%89%E6%9B%B4)
    - [.vimrc変更点](#vimrc%E5%A4%89%E6%9B%B4%E7%82%B9)
- [lsのエイリアス設定](#ls%E3%81%AE%E3%82%A8%E3%82%A4%E3%83%AA%E3%82%A2%E3%82%B9%E8%A8%AD%E5%AE%9A)
- [ソフトupdate](#%E3%82%BD%E3%83%95%E3%83%88update)

<!-- /TOC -->

# ubuntu 14.04

## reference:

- [ref] Raspberry Pi 2にUbuntu 14.04を入れてみた  
<http://qiita.com/mechamogera/items/2c21b125937b70a80aca>

- [ref] Raspberry Pi 2にUbuntu 14.04をインストールする方法  
<https://tiryoh.com/blog/archives/859>  

- [ref] ubuntu wiki - RaspberryPi  
<https://wiki.ubuntu.com/ARM/RaspberryPi>

## ubuntu 14.04 install

Download  
<https://wiki.ubuntu.com/ARM/RaspberryPi#Download-1>  
file :2015-04-06-ubuntu-trusty.zip

macでimageをsdカードに書き込み

```
mac$ diskutil list
 # /dev/disk*の番号確認

 # 以下、/dev/disk2の場合
mac$ diskutil umount /dev/disk2
mac$ diskutil umountDisk /dev/disk2
mac$ sudo dd bs=1m if=./2015-04-06-ubuntu-trusty.img of=/dev/rdisk2
```

# 環境設定

以下、RaspberryPi2での操作

## apt-get

 起動後、有線でinternet接続し、
```
rpi2$ sudo apt-get update
rpi2$ sudo apt-get upgrade
```

## 領域増加
    rpi2$ sudo fdisk /dev/mmcblk0
- 削除 (d, 2)
- 再作成 (n, p, 2, enter, enter)
- 終了 (w)


再起動

    rpi2$ sudo reboot

    rpi2$ sudo resize2fs /dev/mmcblk0p2

swap確保

    rpi2$ sudo apt-get install dphys-swapfile

## wifi用ソフト追加
```
rpi2$ sudo apt-get install linux-firmware
```

## desktop install
```
rpi2$ sudo apt-get install lubuntu-desktop
```


## SSH
```
rpi2$ sudo apt-get install openssh-server
```

静的ipに変更
```
rpi2$ /etc/network/interface

 # eth0設定をコメントアウトし、下記に修正
allow-hotplug eth0
iface eth0 inet static
address 128.247.77.200 #任意
netmask 255.255.255.0
```

terminalの$より前色変更（PCと間違えるため）
```
rpi2$ vi ~/.bashrc

export PS1="\[\e]0;\u@\h: \w\a\]${debian_chroot:+($debian_chroot)}\[\033[1;33m\]\h:\W$\[\033[0m\] "
```

- [ref] [Mac] ターミナルの$前の出力内容をカスタマイズする  
<http://www.yoheim.net/blog.php?q=20140309>

- [ref] プロンプトPS1の設定  
<http://d.hatena.ne.jp/riocampos+tech/20130528/p6>



## avahi daemon
```
rpi2$ sudo apt-get install avahi-daemon

rpi2$ sudo vi /etc/hostname
rpi2-daisuke # 任意

rpi2$ sudo vi /etc/hosts
127.0.1.1    rpi2-daisuke # /etc/hostnameと同じ名称に変更
```

## vnc server
```
rpi2$ sudo apt-get tightvncserver
```

lubuntu用に設定。
```
rpi2$ vi ~/.vnc/xstartup
```
[~/.vnc/xstartup]
```xstartup
#/etc/X11/Xsession
openbox &
/usr/bin/lxsession -s Lubuntu -e LXDE &
```

## CUI起動

- [ref] Ubuntu14.04LTSをCUIで起動する方法  
<http://note.kurodigi.com/ubuntu1404-cuilaunch/>

```
rpi2$ sudo vi /etc/init/lightdm.override
```
lightdm.override
```lightdm.override
manual
```

vncでwifiの設定が出来ない場合

- [ref] Failed to add/activate connection. (32) Insufficient privileges  
<http://askubuntu.com/questions/668411/failed-to-add-activate-connection-32-insufficient-privileges>

■初回のみ。

policyファイル作成してコピー
```
rpi2$ vi org.freedesktop.NetworkManager.pkla
```
```org.freedesktop.NetworkManager.pkla
[nm-applet]
Identity=unix-group:netdev
Action=org.freedesktop.NetworkManager.*
ResultAny=yes
ResultInactive=no
ResultActive=yes
```
```
rpi2$ sudo cp org.freedesktop.NetworkManager.pkla /etc/polkit-1/localauthority/50-local.d/
```

netdev groupに追加
```
rpi2$ sudo usermod -aG netdev user-name
rpi2$ sudo reboot
```

■毎回実施
```
rpi2$ /usr/lib/policykit-1-gnome/polkit-gnome-authentication-agent-1
rpi2$ tightvncserver -geometry 640x480
```



# ROS

## reference 

- [ref] ROS Indigo の Ubuntu へのインストール  
<http://wiki.ros.org/ja/indigo/Installation/Ubuntu>

# ros indigo install

## 準備
```sh
rpi2$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'

 # 公開鍵の設定
rpi2$ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -

 # update
rpi2$ sudo apt-get update
```

ROSベース: (最小構成) ROSパッケージ, ビルド, 通信ライブラリ. GUIツールの付属なし. 
```sh
rpi2$ sudo apt-get install ros-indigo-ros-base
```

rosdep
```sh
rpi2$ sudo rosdep init
rpi2$ rosdep update
```

```sh
rpi2$ vi ~/.bashrc

source /opt/ros/indigo/setup.bash

rpi2$ source ~/.bashrc
```

rosinstall
```sh
rpi2$ sudo apt-get install python-rosinstall
```

## 環境設定

catkin workspace
```sh
rpi2$ mkdir -p ~/work/ros/src
rpi2$ cd ~/work/ros/src
rpi2$ catkin_init_workspace

rpi2$ cd ~/work/ros/
rpi2$ catkin_make

rpi2$ vi ~/.bashrc

source ~/work/ros/devel/setup.bash
```

roscoreのPC名、自分のhost名設定
```sh
rpi2$ vi ~/.bashrc

export ROS_MASTER_URI=http://oftec-daisuke.local:11311
export ROS_HOSTNAME="rpi2-daisuke.local"
```

# vimの設定

## vimインストール

```sh
$ sudo apt-get install vim
```

.vimrc作成

```sh
$ cp /usr/share/vim/vimrc ~/.vimrc
```

## color変更

molokai.vimの取得

```sh
$ git clone https://github.com/tomasr/molokai
$ mv molokai/colors/molokai.vim ~/.vim/colors/
```

- set nocompatible設定
- color themeをmolokaiに変更

## .vimrc変更点

[~/.vimrc]
```sh
pi@raspberrypi:~ $ diff /usr/share/vim/vimrc ~/.vimrc
15c15,16
< "set compatible
---
> set nocompatible
> 
19c20,22
< "syntax on
---
> syntax on
> colorscheme molokai
> set t_Co=256
```


# lsのエイリアス設定

~/.bash_aliases作成

[.bash_aliases]

```bash
alias la='ls -a'
alias ll='ls -la'
alias l='ls'
# export LSCOLORS=gxfxcxdxbxegedabagacad
```

# ソフトupdate

```su
sudo apt-get update
sudo apt-get upgrade
sudo rip-update
```






