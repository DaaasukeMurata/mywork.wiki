<!-- TOC -->

- [version共存](#version共存)
    - [pyenv, pyenv-virtualenv, virtualenv](#pyenv-pyenv-virtualenv-virtualenv)
    - [pyenv](#pyenv)

<!-- /TOC -->

# version共存

## pyenv, pyenv-virtualenv, virtualenv

- pyenv : 複数のPython verを共存、選択できる

- pyenv-virtualenv : pyenvの1機能。複数環境(libなど)を共存、選択できる

- virutlenv : 上のpyenv-virutlenvとは別物。複数環境(libなど)を共存、選択できる

環境は、pyenv + pyenv-virtualenv か、　pyenv + virtualenvのどちらか。

pyenv + pyenv-virtualenvを使ってみる。

http://dackdive.hateblo.jp/entry/2015/12/12/163400

<script type="text/javascript" src="https://ssl.gstatic.com/trends_nrtr/1127_RC02/embed_loader.js"></script> <script type="text/javascript"> trends.embed.renderExploreWidget("TIMESERIES", {"comparisonItem":[{"keyword":"pyenv","geo":"","time":"today 5-y"},{"keyword":"virtualenv","geo":"","time":"today 5-y"},{"keyword":"venv","geo":"","time":"today 5-y"}],"category":0,"property":""}, {"exploreQuery":"date=today 5-y&q=pyenv,virtualenv,venv","guestPath":"https://trends.google.co.jp:443/trends/embed/"}); </script> 




## pyenv

installは省略。

``` sh
# install可能なversion一覧
# anacondaは、2がpython2、anaconda3がpython3
$ pyenv install -l
Available versions:
  　・
  　・
  anaconda2-4.4.0
  anaconda3-2.0.0
  　・
  　・

# python install
# 結構時間かかります。
$ pyenv install anaconda3-4.4.0


# installされているversion一覧表示
# *がついているものが選択されている
$ pyenv versions
  system
* anaconda2-4.1.1 (set by /Users/murata/.pyenv/version)
  anaconda3-4.4.0


# version選択
$ pyenv global anaconda3-4.4.0
$ pyenv versions
  system
  anaconda2-4.1.1
* anaconda3-4.4.0 (set by /Users/murata/.pyenv/version)
```

http://qiita.com/griffin3104/items/490a5d44a50fc4741f88

http://qiita.com/kei_mctt/items/6d4485a8ca52b3bd8c71

http://qiita.com/clutter/items/67709680660c07fd0f62

