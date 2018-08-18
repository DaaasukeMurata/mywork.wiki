<!-- TOC -->

- [ubuntu 14.04](#ubuntu-1404)
    - [image file](#image-file)
    - [ubuntu install](#ubuntu-install)
- [環境設定](#%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)
    - [ディスプレイなしで操作](#%E3%83%87%E3%82%A3%E3%82%B9%E3%83%97%E3%83%AC%E3%82%A4%E3%81%AA%E3%81%97%E3%81%A7%E6%93%8D%E4%BD%9C)

<!-- /TOC -->

# ubuntu 14.04

## image file

- 内蔵のWifi, Bluetooth deviceを使用できるように、公式ではなく以下のubuntu imageからinstllする。  
<https://plus.google.com/+IanMORRISON/posts/S7WHKnq4MQS>  
filename : ubuntu-14.04.2-desktop-linuxium-ics.iso

- .isoからブートUSBの作成は、以下参照  
[ref] MacでUbuntu USBブートを作る。  
<http://qiita.com/TakeoChan/items/3ab34a4eb09d8edeb998>

- [ref] Install Ubuntu 14.04 LTS on the 2GB Intel Compute Stick  
<http://liliputing.com/2015/07/install-ubuntu-14-04-lts-on-the-2gb-intel-compute-stick.html>


## ubuntu install

普通にinstallするのみ。

/dev/mmcblk0 が、内蔵eMMC。消してしまうとWindowsが起動できなくなるが、使わないので気にしない。

20min程度でinstall完了。


# 環境設定

基本は、RaspberryPi2にubuntuを入れたときと一緒。

## ディスプレイなしで操作


HDMI Displayを挿していないと、画面共有が使えない。
HDMIのダミープラグと、HDMI中継器（タイプAメス-タイプAメス）が必要。

<http://ascii.jp/elem/000/001/019/1019910/>



VNCはunityが動かない？設定が大変なため、デスクトップ共有を使用

- [ref] Ubuntu 14.04でデスクトップ共有を使い、Macから操作する  
<https://webnetforce.net/ubuntu-14-04でデスクトップ共有を使い、macから操作する/>




