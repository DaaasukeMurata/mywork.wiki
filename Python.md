<!-- TOC -->

- [macで、matplotlibを動かす](#macでmatplotlibを動かす)
- [version共存](#version共存)
    - [pyenv, pyenv-virtualenv, virtualenv](#pyenv-pyenv-virtualenv-virtualenv)
    - [virtualenv](#virtualenv)
        - [intall](#intall)
        - [使い方](#使い方)
- [macでpipに失敗](#macでpipに失敗)

<!-- /TOC -->

# macで、matplotlibを動かす

https://qiita.com/itoru257/items/c52cab383eaae4a242d4

# version共存

## pyenv, pyenv-virtualenv, virtualenv

- pyenv : 複数のPython verを共存、選択できる

- pyenv-virtualenv : pyenvの1機能。複数環境(libなど)を共存、選択できる

- virutlenv : 上のpyenv-virutlenvとは別物。複数のPython ver, 複数環境(libなど)を共存、選択できる

- venv : python3.3から導入。複数環境を共存、選択できる

環境は、pyenv + pyenv-virtualenv、virtualenv、venv(python3.3以降のみ使用する場合)のどれか。


http://qiita.com/maskedw/items/aaa2fd7abfd493cf2820

http://ymotongpoo.hatenablog.com/entry/2017/01/29/002039

をみると、virtualenvがスタンダードな様子。

検索数で見てもvirutalenvが多い。日本では（解説記事が多いから？）pyenvの方が検索数上位にあるが、virtualenvに関しての記事も十分揃っているため、virtualenvを使用。

![img](https://raw.githubusercontent.com/DaaasukeMurata/mywk/images/python_tool_search.jpg)

![img](https://raw.githubusercontent.com/DaaasukeMurata/mywk/images/python_tool_country.png)


## virtualenv

virtualenv単体でも使用できるが、workonで環境の一覧表示 & 選択が便利なため、virtualenvwrapperを使用。

### intall

``` sh
$ sudo pip install virtualenv
$ sudo pip install virtualenvwrapper
```

ログインシェルに以下追記
``` sh
### Virtualenvwrapper
if [ -f /usr/local/bin/virtualenvwrapper.sh ]; then
    export WORKON_HOME=$HOME/.virtualenvs
    source /usr/local/bin/virtualenvwrapper.sh
fi
```

### 使い方

``` sh
# 環境の作成
$ mkvirtualenv --no-site-package [環境名]
    # --system-site-packages  : systemのインストール済みモジュールを引き継ぐ
    # --no-site-packages      : インストール済みモジュールは外して、まっさらな環境作成(default)

# python3を使う場合
$ python3 -V
Python 3.5.4
$ which python3
/Library/Frameworks/Python.framework/Versions/3.5/bin/python3
$ mkvirtualenv [環境名] --python=/Library/Frameworks/Python.framework/Versions/3.5/bin/python3


# 環境一覧表示
$ workon
my_env1
my_env2

# 環境選択
# 選択されている環境名がかっこ付きで表示される
$ workon my_env1
(my_env1)$

# 環境から抜ける
(my_env1)$ deactivate
$


# 環境削除
$ rmvirtualenv [環境名]
```


# macでpipに失敗

http://ottan.xyz/macos-sip-python-pip-5264/

```sh

# mac標準の/usr/bin/以下。これだとpipが失敗する
$ which python
/usr/bin/python

# brewを使ってinstall
$ brew install python
   .
   .

# 以下のmessageが出るため、PATHを追加
This formula installs a python2 executable to /usr/local/bin.
If you wish to have this formula s python executable in your PATH then add
the following to ~/.bash_profile:
  export PATH="/usr/local/opt/python/libexec/bin:$PATH"

Pip and setuptools have been installed. To update them
  pip2 install --upgrade pip setuptools


# /usr/local/以下を示していればOK
$ which python
/usr/local/opt/python/libexec/bin/python
```

