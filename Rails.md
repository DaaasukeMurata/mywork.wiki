# Ruby環境

## rbenv install

``` sh
$ brew install rbenv
$ brew install ruby-build
$ rbenv version
rbenv 1.1.1
```

``` sh
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bashrc
$ source ~/.bashrc
```

http://qiita.com/ringo/items/4351c6aee70ed6f346c8

## ruby install

``` sh
$ rbenv install -l
# install可能な一覧表示
$ rbenv install 2.4.1

$ rbenv global 2.4.1
$ rbenv rehash

$ ruby -v
ruby 2.4.1p111 (2017-03-22 revision 58053) [x86_64-darwin16]
$ gem -v
2.6.11
```

## bundler install

``` sh
$ gem install bundler
$ bundler -v
Bundler version 1.15.4
```

## My SQL install
``` sh
$ brew install mysql

# sql server 起動
$ mysql.server start
Starting MySQL
SUCCESS! 
```

# Rails 

## Rails環境作成

``` sh
# workspace作成
$ mkdir ~/rails_app
$ cd ~/rails_app

# bundle init
$ bundle init
Writing new Gemfile to /Users/murata/work/rails_app/Gemfile

# Gemfileのrailsのコメントアウト外す
$ vi Gemfile

[Gemfile]
# frozen_string_literal: true
source "https://rubygems.org"

git_source(:github) {|repo_name| "https://github.com/#{repo_name}" }

gem "rails"

# Railsのinstall. 
# "--path=vendor/bundle"で、ディレクトリ配下のvendor/bundleにinstallされる
# http://qiita.com/osamtimizer/items/3a241f365c85356394a8
$ bundle install --path=vendor/bundle

# Railsアプリ作成
# Gemfileが変更されるので、再度bundle install.
$ bundle exec rails new .
$ bundle install --path=vendor/bundle
```

Windowsの場合、Node.jsのinstallも必要だった

http://qiita.com/falcon8823/items/f4dc2b5a474869dff449


## Railsアプリ起動

``` sh
$ bundle exec rails s
```

http://localhost:3000/
にアクセスして、下記が表示されればOK

![img](https://raw.githubusercontent.com/DaaasukeMurata/mywk/images/rails_top.png)


## UseMemo

### config/routes.rbの"match"は、"get"になったみたい ver5.1

```
If you want to expose your action to both GET and POST, add `via: [:get, :post]` option.
If you want to expose your action to GET, use `get` in the router:
  Instead of: match "controller#action"
  Do: get "controller#action"
```

### cloud9で、rails s をするとき

```sh
$ rails server -b $IP -p $PORT
```

previewは、Preview -> Preview Runnning Application


### Git管理

https://railstutorial.jp/chapters/beginning?version=5.1#cha-beginning
1.4 Gitによるバージョン管理

``` sh
$ cd rails_sample_app
$ git init

# 全ファイル追加
$ git add -A
$ git status
  new file:   .gitignore
  new file:   Gemfile
  .
  .

# remote host追加とプッシュ
$ git remote add origin git@bitbucket.org:<username>/hello_app.git
$ git push -u origin --all
```





