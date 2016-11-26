<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [python 環境](#python-%E7%92%B0%E5%A2%83)
    - [homebrew install](#homebrew-install)
    - [pyenv, pyenv-virtualenv install](#pyenv-pyenv-virtualenv-install)
    - [pyenvにpathを通す](#pyenv%E3%81%ABpath%E3%82%92%E9%80%9A%E3%81%99)
    - [anaconda install](#anaconda-install)
    - [実行環境の変更](#%E5%AE%9F%E8%A1%8C%E7%92%B0%E5%A2%83%E3%81%AE%E5%A4%89%E6%9B%B4)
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

# python 環境

## homebrew install

http://brew.sh/index_ja.html
のHPにある、install cmd実行

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## pyenv, pyenv-virtualenv install

pythonのversion管理ツール

```
$ brew install pyenv
$ brew install pyenv-virtualenv
```


## pyenvにpathを通す

[.bashrc]
```
PYENV_ROOT=~/.pyenv
export PATH=$PATH:$PYENV_ROOT/bin
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```

## anaconda install

[reference]  
http://qiita.com/oct_itmt/items/2d066801a7464a676994

install list確認

```
$ pyenv install -l
```

anaconda2が、python2系、anaonda3がpython3系。

python2系の場合
```
$ pyenv install anaconda2-4.1.1
```

## 実行環境の変更
```
$ pyenv versions
```
systemは、mac標準で入っているpython 2.7

anacondaに切り替えたいときは、
```
$ pyenv global anaconda2-4.1.1
```

# Tensorflow

## install

[reference]  
https://www.tensorflow.org/versions/master/get_started/os_setup.html  
-> Virtualenv install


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


