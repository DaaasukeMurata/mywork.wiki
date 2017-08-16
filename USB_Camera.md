<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [USB Camera](#usb-camera)
    - [PCでCamera接続](#pccamera接続)
        - [接続](#接続)
        - [Package install](#package-install)
        - [動作確認](#動作確認)
    - [raspberryPiに、USBカメラ接続](#raspberrypiusb接続)
        - [接続](#接続)
        - [package install](#package-install)
        - [動作確認](#動作確認)
    - [画像認識](#画像認識)
        - [find object 2dのinstall](#find-object-2dinstall)
        - [実行](#実行)

<!-- /TOC -->

# USB Camera

ROSロボットプログラミング 8.1 USBカメラ

## PCでCamera接続

### 接続

USB Camera接続、認識されていることを確認。

```
$ lsusb
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 004: ID 056e:7016 Elecom Co., Ltd 
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

`Bus 001 Device 004: ID 056e:7016 Elecom Co., Ltd`がUSBカメラ。

```
$ ls /dev/video*
/dev/video0
```
でもいいかも。


### Package install

uvc_camera

http://wiki.ros.org/uvc_camera

image_raw : USBカメラの映像
camera_info : カメラの情報（キャリブレーションの情報？）
を配信するnode.

```
$ sudo apt-get install ros-indigo-uvc-camera
```


画像処理系
```
$ sudo apt-get install ros-indigo-image-*
$ sudo apt-get install ros-indigo-rqt-image-view
```

### 動作確認

uvc_cameraを起動し、

```
$ rosrun uvc_camera uvc_camera
```

topicで、`/image_raw`が配信されているのを確認。
```
$ rostopic list
/camera_info
/image_raw
/image_raw/compressed
/image_raw/compressed/parameter_descriptions
/image_raw/compressed/parameter_updates
/image_raw/compressedDepth
/image_raw/compressedDepth/parameter_descriptions
　・
　・
　・
```

映像確認

```
$ rqt_image_view
```
で起動後のwindow上部から、`/raw_image`を選択。映像が出ればOK。

映像表示されない場合、uvc_nodeを立ち上げたterminalとは、別のterminalで実行すれば行けた。（理由不明）


## raspberryPiに、USBカメラ接続

### 接続

PCにUSB接続と一緒。

/dev/video1に接続された。

### package install

uvc_cameraがinstall出来ない。
raspbian用のpackageは無いのかな？

```
$ sudo apt-get install ros-indigo-uvc-camera
```
が失敗する。

usb_camで代用。


### 動作確認

```
$ rosparam set usb_cam/video_device "/dev/video1"
$ rosrun usb_cam usb_cam_node
```

-> /dev/video1 : input/output error
　　と表示されうまくいかない。



## 画像認識

### find object 2dのinstall

http://wiki.ros.org/find_object_2d

Dependenciesのpkgは、lunbutuに最初から入っていたため、特に追加install必要なし。

usv_cameraを入れていなければ、追加でinstall.

libopencv-dev, libqt4-devも、lubuntuに入っていた。
もし入っていなければ、

```
$ sudo apt-get install libopencv-dev
$ sudo apt-get install libqt4-dev
```

find_object_2dのinstall
```
$ sudo apt-get install ros-indigo-find-object-2d
```


### 実行

```
$ rosrun uvc_camera uvc_camera_node

$ rosrun find_object_2d find_object_2d image:=/image_raw
```

で、Windowが立ち上がり、左にpngやjpegを入れれば、その物体を認識。

iqosのタバコ、joystickの画像を入れるが、認識率悪し。

要調査。






