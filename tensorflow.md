<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [source build](#source-build)
    - [how to](#how-to)
    - [効果](#%E5%8A%B9%E6%9E%9C)
- [ROSと一緒に使用するための、TensorFlow install](#ros%E3%81%A8%E4%B8%80%E7%B7%92%E3%81%AB%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AEtensorflow-install)
    - [PC ubuntu(x86)](#pc-ubuntux86)
    - [RaspberryPi ubuntu(ARM)](#raspberrypi-ubuntuarm)
        - [tensorflow build済みbinary使用する方法。](#tensorflow-build%E6%B8%88%E3%81%BFbinary%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)
        - [tensorflow ソースからbuildする方法](#tensorflow-%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%8B%E3%82%89build%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)
        - [tensorlow 以外の、python libraries install](#tensorlow-%E4%BB%A5%E5%A4%96%E3%81%AEpython-libraries-install)
- [以下、ROSと一緒に使わない場合](#%E4%BB%A5%E4%B8%8Bros%E3%81%A8%E4%B8%80%E7%B7%92%E3%81%AB%E4%BD%BF%E3%82%8F%E3%81%AA%E3%81%84%E5%A0%B4%E5%90%88)
- [python 環境](#python-%E7%92%B0%E5%A2%83)
    - [pyenv install](#pyenv-install)
        - [pyenv install - macの場合](#pyenv-install---mac%E3%81%AE%E5%A0%B4%E5%90%88)
        - [pyenv install - ubuntuの場合](#pyenv-install---ubuntu%E3%81%AE%E5%A0%B4%E5%90%88)
    - [anaconda install(mac/ubuntu 共通)](#anaconda-installmacubuntu-%E5%85%B1%E9%80%9A)
        - [install](#install)
        - [実行環境の変更](#%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83%E3%81%AE%E5%A4%89%E6%9B%B4)
        - [update](#update)
- [Tensorflow](#tensorflow)
    - [install](#install)
        - [conda environment作成](#conda-environment%E4%BD%9C%E6%88%90)
        - [Tensorflow install on conda](#tensorflow-install-on-conda)
    - [使い方](#%E4%BD%BF%E3%81%84%E6%96%B9)
    - [動作確認](#%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D)
    - [python package install](#python-package-install)
        - [matlibplot](#matlibplot)
        - [pandas](#pandas)

<!-- /TOC -->

# source build

``` sh
tensorflow/core/platform/cpu_feature_guard.cc:137] Your CPU supports instructions that this TensorFlow binary was not compiled to use: SSE4.1 SSE4.2 AVX AVX2 FMA
```

配布されているtensorflowのbinaryは、様々なCPUで動作するために作成されている。
使用するマシンで、ソースからコンパイルすると早くなるとの警告みたい。

環境変数で以下を設定すると、警告が出なくなる。

```
export TF_CPP_MIN_LOG_LEVEL=2
```

## how to

- [ref] Python: Keras/TensorFlow の学習を CPU の拡張命令で高速化する (Mac OS X)  
<http://blog.amedama.jp/entry/2017/03/08/223308>

- Installing TensorFlow from Sources  
<https://www.tensorflow.org/install/install_sources>

## 効果

mnistの学習

- source build前：280sec
- source build後：170sec


# ROSと一緒に使用するための、TensorFlow install 

rosと一緒に使用するため、結局systemにinstall

## PC ubuntu(x86)

- [ref] Installing TensorFlow  
<https://www.tensorflow.org/versions/master/get_started/os_setup.html>

```
# Ubuntu/Linux 64-bit
$ sudo apt-get install python-pip python-dev

# Ubuntu/Linux 64-bit, CPU only, Python 2.7
$ export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/linux/cpu/tensorflow-0.11.0-cp27-none-linux_x86_64.whl

# Python 2
$ sudo pip install --upgrade $TF_BINARY_URL
```

libraries install
```
$ pip install matplotlib
$ pip install pandas
```


## RaspberryPi ubuntu(ARM)

### tensorflow build済みbinary使用する方法。

これだと、rpi2 + ubuntu14.04の環境では動かなかった。

- [ref] TensorFlowをRaspberryPIにインストールする手順  
<http://qiita.com/mix_dvd/items/6b38859148a988c3fe06>

- [ref] GitHub - TensorFlow for Raspberry Pi  
<https://github.com/samjabrahams/tensorflow-on-raspberry-pi>


```
# Ubuntu/Linux 64-bit
$ sudo apt-get install python-pip python-dev

# For Python 2.7
$ wget https://github.com/samjabrahams/tensorflow-on-raspberry-pi/releases/download/v0.11.0/tensorflow-0.11.0-cp27-none-linux_armv7l.whl
$ sudo pip install tensorflow-0.11.0-cp27-none-linux_armv7l.whl
```




### tensorflow ソースからbuildする方法

https://github.com/samjabrahams/tensorflow-on-raspberry-pi/blob/master/GUIDE.md

https://github.com/tensorflow/tensorflow/issues/445#issuecomment-196021885

errorが出てうまくいかない。

```
$ sudo apt-get update

# 必要なtoolをinstall
$ sudo apt-get install autoconf automake libtool maven

# java JDK
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get update
# Select the java-7-oracle
$ sudo update-alternatives --config java

$ sudo apt-get install pkg-config zip g++ zlib1g-dev unzip

# For Python 2.7
$ sudo apt-get install python-pip python-numpy swig python-dev
$ sudo pip install wheel


$ sudo apt-get install gcc-4.8 g++-4.8
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 100
$ sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 100


# 2. Build Protobuf

$ git clone https://github.com/google/protobuf.git
$ sudo apt-get install protobuf-compiler
$ cd protobuf/java
$ mvn package

...
```
errorがでてうまくいかない。



### tensorlow 以外の、python libraries install


http://www.cl.cam.ac.uk/projects/raspberrypi/tutorials/robot/downloads/

http://wyolum.com/numpyscipymatplotlib-on-raspberry-pi/


```
$ sudo apt-get install libblas-dev
$ sudo apt-get install liblapack-dev
$ sudo apt-get install python-dev
$ sudo apt-get install libatlas-base-dev
$ sudo apt-get install gfortran
$ sudo apt-get install python-setuptools

# need 2-3 hours
$ sudo easy_install scipy                 
$ sudo apt-get install python-matplotlib
```








# 以下、ROSと一緒に使わない場合

pyenv + anacondaの環境で、condaを使ってtensorflowの環境作成  
pythonは2.7を使用.

# python 環境


## pyenv install

### pyenv install - macの場合

homebrew install

http://brew.sh/index_ja.html
のHPにある、install cmd実行

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```


pythonのversion管理ツール

```
$ brew install pyenv
$ brew install pyenv-virtualenv
```


pyenvにpathを通す

[.bashrc]
```
PYENV_ROOT=~/.pyenv
export PATH=$PATH:$PYENV_ROOT/bin
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

### pyenv install - ubuntuの場合

[reference]  
- http://qiita.com/y__sama/items/5b62d31cb7e6ed50f02c
- http://qiita.com/akito1986/items/be5dcd1a502aaf22010b


pyenv
```
$ git clone https://github.com/yyuu/pyenv.git ~/.pyenv
$ echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
$ echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(pyenv init -)"' >> ~/.bashrc
$ source ~/.bashrc
```

pyenv-virtualenv
```
$ cd ~/.pyenv/plugins/
$ sudo git clone git://github.com/yyuu/pyenv-virtualenv.git
$ echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bashrc
```

## anaconda install(mac/ubuntu 共通)

### install

[reference]  
http://qiita.com/oct_itmt/items/2d066801a7464a676994

install list確認

```
$ pyenv install -l | grep ana
```

anaconda2が、python2系、anaonda3がpython3系。

python2系の場合
```
$ pyenv install anaconda2-4.1.1
# 時間がかかります。待ちましょう。

# source activateが、pyenvtと競合するので明記
$ echo 'export PATH="$PYENV_ROOT/versions/anaconda2-4.1.1/bin/:$PATH"' >> ~/.bashrc
```

### 実行環境の変更
```
$ pyenv versions
```
systemは、mac or ubuntu標準で入っているpython(2.7).

anacondaに切り替えたいときは、
```
$ pyenv global anaconda2-4.1.1
```

### update
package update
```
$ conda update conda
$ conda update python
$ conda update --all
```



# Tensorflow

## install

[reference]  
https://www.tensorflow.org/versions/master/get_started/os_setup.html  
-> Anaconda install: 


### conda environment作成

```
# Python 2.7
$ conda create -n tensorflow python=2.7
```

### Tensorflow install on conda

```
$ source activate tensorflow
(tensorflow)$  # Your prompt should change

# Linux/Mac OS X, Python 2.7/3.4/3.5, CPU only:
(tensorflow)$ conda install -c conda-forge tensorflow
```

## 使い方
```
$ source activate tensorflow
(tensorflow)$  # Your prompt should change.
# Run Python programs that use TensorFlow.
...
# When you are done using TensorFlow, deactivate the environment.
(tensorflow)$ source deactivate
```


## 動作確認

ファイル.pyに以下を記載し、

``` python
import tensorflow as tf
import multiprocessing as mp
 
core_num = mp.cpu_count()
config = tf.ConfigProto(
    inter_op_parallelism_threads=core_num,
    intra_op_parallelism_threads=core_num )
sess = tf.Session(config=config)
 
hello = tf.constant('hello, tensorflow!')
print sess.run(hello)
```

実行

```
(tensorflow)$ python {ファイル名}.py
```

実行結果：
```
I tensorflow/core/common_runtime/local_device.cc:25] Local device intra op parallelism threads: 4
I tensorflow/core/common_runtime/local_session.cc:45] Local session inter op parallelism threads: 4
hello, tensorflow!
```

## python package install

### matlibplot

```
(tensorflow)$ conda install matlibplot 
```

動作確認
```
(tensorflow)$ python -c 'import matplotlib.pyplot as pyplot; pyplot.pie([1,2,3]); pyplot.show()'
```

表示にはjupyterではいらなかった、`pyplot.show()`がいることに注意。




以下、いらないかも

macでは、xcode command line toolのinstall

```
$ xcode-select --install
```
[reference]  
http://qiita.com/saj_kz/items/40dbfbb84dabcd2a9b46






### pandas

```
(tensorflow)$ conda install pandas
```


