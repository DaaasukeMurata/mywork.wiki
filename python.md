- [exe化](#exe化)
  - [install pyinstaller](#install-pyinstaller)
  - [run pyinstaller](#run-pyinstaller)
  - [1ファイル化（外部バイナリも取り込み）](#1ファイル化外部バイナリも取り込み)
- [Selenium](#selenium)
  - [install chrome driver](#install-chrome-driver)
  - [instal edge driver](#instal-edge-driver)
- [実行時、Proxyでエラー](#実行時proxyでエラー)
  - [要求されたURLからデータを取り出せませんでした。のエラー（proxy）](#要求されたurlからデータを取り出せませんでしたのエラーproxy)
- [windowsでの開発環境(WSLではなく)](#windowsでの開発環境wslではなく)
  - [install](#install)
- [unittest](#unittest)
  - [sample code](#sample-code)
  - [テストしたいModuleが（上位の）他のディレクトリにある](#テストしたいmoduleが上位の他のディレクトリにある)
  - [複数testを一度に動作させる](#複数testを一度に動作させる)
  - [coverage取得](#coverage取得)
- [proxy環境下で、sudo pip install hogehoge](#proxy環境下でsudo-pip-install-hogehoge)
- [macで、matplotlibを動かす](#macでmatplotlibを動かす)
- [version共存](#version共存)
  - [pyenv, pyenv-virtualenv, virtualenv](#pyenv-pyenv-virtualenv-virtualenv)
  - [virtualenv](#virtualenv)
    - [intall](#intall)
    - [使い方](#使い方)
- [macでpipに失敗](#macでpipに失敗)

# exe化

Pyinstallerを使用

## install pyinstaller

```sh
pip install pyinstaller
```

## run pyinstaller

```sh
# --onefileは1つのファイルにまとめる
pyinstaller test_winexe.py --onefile
```

## 1ファイル化（外部バイナリも取り込み）

https://www.zacoding.com/post/python-selenium-to-exe/

- --add-binary オプションを使用

- 相対パスは記載を工夫


# Selenium

## install chrome driver

selenium 本体

```sh
pip install selenium
```

chrome driver install。chromeのversionに合わせたDLが必要らしい。pipでinstallした後にchromeのupdateをした場合どうなるか不明。

```sh
pip install chromedriver-binary-auto
```

を実行した後、ソースに`import chromedriver_binary`を記載
```py
from selenium import webdriver
import chromedriver_binary
```

参考URL

https://watlab-blog.com/2019/08/10/chromedriver-path/#chromedriver123981249712473124343689012377124671254012489

## instal edge driver

windowsの設定からinstall →　会社PCでは失敗する

https://arakan-pgm-ai.hatenablog.com/entry/2018/01/10/080000

↑は会社PCでは失敗するため、手動DLして実行

https://qiita.com/uguisuheiankyo/items/e331ab59b881613908f3


# 実行時、Proxyでエラー

http_proxy、https_proxyの設定があると失敗する。

```py
import os

# OSの環境変数に、http_proxy, https_proxyがあるとselenium起動に失敗するため無効化
# localhostへのアクセスに失敗している？
os.environ['http_proxy'] = ''
os.environ['https_proxy'] = ''
```

[参考]

https://dev.classmethod.jp/articles/python-script-proxy/


## 要求されたURLからデータを取り出せませんでした。のエラー（proxy）

https://atc.hateblo.jp/entry/2018/07/24/PythonでSeleniumを使い毎朝の業務を自動化させたらストレス






# windowsでの開発環境(WSLではなく)

## install 

https://pythonlinks.python.jp/en/index.html

からDLしてinstall

- install時、「Add python to PATH」にチェックを入れる必要あり

- WSLでdefault installされているversionがpython 3.8.10のため同じversionをinstalll(2022/3/4時点)

# unittest

## sample code

```python
import sys
import os
import unittest
path = os.path.join(os.path.dirname(__file__), '../../../func_format/subfunc')
sys.path.append(path)
import parse_afw


class Test_AppMngAnalyzer(unittest.TestCase):

    def test_get_info(self):
        data = 'XXXXXXXXXXXXX:[APPM][I]   Active View to [opening] reason[0] appFuncId[0x9D] statChgType[1]'
        expected = 'Active View to [opening]'

        self.analyzer = parse_afw._AppMngAnalyzer()
        self.analyzer.init(data)

        actual = self.analyzer.get_info()
        self.assertEqual(expected, actual)
        self.assertEqual(expected, 'hoge hoge')


if __name__ == '__main__':
    unittest.main()
```

## テストしたいModuleが（上位の）他のディレクトリにある

```python
path = os.path.join(os.path.dirname(__file__), '../../../func_format/subfunc')
sys.path.append(path)
```
で、読込先のpathを追加。


## 複数testを一度に動作させる

unittestのdiscover機能を利用

'test' で始まり '.py'で終わるファイルが対象となる。 

```sh
# -m mod : run library module as a script (terminates option list)
$ python -m unittest discover
.
----------------------------------------------------------------------
Ran 1 test in 0.000s

OK
```

または、下記実行scriptを実行。
coverageを使用する場合は、scriptが必要。

```python
import unittest


def main():
    loader = unittest.TestLoader()
    tests = loader.discover('./')
    runner = unittest.TextTestRunner()
    runner.run(tests)


if __name__ == '__main__':
    main()
```

## coverage取得

'coverage'というtoolを利用。

```sh
$ pip install coverage
```

```sh
$ coverage run test_suite.py
   .
   .
# test結果が出力され、.coverageに結果が格納される

# html化
$ coverage html
```


# proxy環境下で、sudo pip install hogehoge

```sh
pip install hogehoge --proxy=user@proxy.hoge.jp:port/
```


# macで、matplotlibを動かす

https://qiita.com/itoru257/items/c52cab383eaae4a242d4

# version共存

## pyenv, pyenv-virtualenv, virtualenv

- pyenv : 複数のPython verを共存、選択できる

- pyenv-virtualenv : pyenvの1機能。複数環境(libなど)を共存、選択できる

- virutlenv : 上のpyenv-virutlenvとは別物。複数のPython ver, 複数環境(libなど)を共存、選択できる

- venv : python3.3から導入。複数環境を共存、選択できる

環境は、pyenv + pyenv-virtualenv、virtualenv、venv(python3.3以降のみ使用する場合)のどれか。

- [ref] Pythonの仮想環境構築(2017年版) pyenvとpyenv-virtualenvとvirtualenvとvirtualenvwrapperとpyvenvとvenv  
<http://qiita.com/maskedw/items/aaa2fd7abfd493cf2820>

- [ref] Pythonの仮想環境構築 2017.01版  
<http://ymotongpoo.hatenablog.com/entry/2017/01/29/002039>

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

- [ref] macOS SierraでPythonのパッケージマネージャ「pip」でインストールできない時の対処法  
<http://ottan.xyz/macos-sip-python-pip-5264/>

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

