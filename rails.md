<!-- TOC -->

- [Ruby環境](#ruby%E7%92%B0%E5%A2%83)
  - [rbenv install](#rbenv-install)
  - [ruby install](#ruby-install)
  - [bundler install](#bundler-install)
  - [My SQL install](#my-sql-install)
- [Rails](#rails)
  - [Rails環境作成](#rails%E7%92%B0%E5%A2%83%E4%BD%9C%E6%88%90)
  - [Railsアプリ起動](#rails%E3%82%A2%E3%83%97%E3%83%AA%E8%B5%B7%E5%8B%95)
- [UseMemo](#usememo)
  - [config/routes.rbの"match"は、"get"になったみたい ver5.1](#configroutesrb%E3%81%AE%22match%22%E3%81%AF%22get%22%E3%81%AB%E3%81%AA%E3%81%A3%E3%81%9F%E3%81%BF%E3%81%9F%E3%81%84-ver51)
  - [cloud9で、rails s をするとき](#cloud9%E3%81%A7rails-s-%E3%82%92%E3%81%99%E3%82%8B%E3%81%A8%E3%81%8D)
  - [Git管理](#git%E7%AE%A1%E7%90%86)
  - [HEROKUにデプロイする時](#heroku%E3%81%AB%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E3%81%99%E3%82%8B%E6%99%82)

<!-- /TOC -->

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

- [ref] rbenv で ruby の環境を整える  
<http://qiita.com/ringo/items/4351c6aee70ed6f346c8>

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

- [ref] RailsInstaller on Windows 8.1 検証メモ  
<http://qiita.com/falcon8823/items/f4dc2b5a474869dff449>


## Railsアプリ起動

``` sh
$ bundle exec rails s
```

http://localhost:3000/
にアクセスして、下記が表示されればOK

![img](https://raw.githubusercontent.com/DaaasukeMurata/mywk/images/rails_top.png)


# UseMemo

## config/routes.rbの"match"は、"get"になったみたい ver5.1

```
If you want to expose your action to both GET and POST, add `via: [:get, :post]` option.
If you want to expose your action to GET, use `get` in the router:
  Instead of: match "controller#action"
  Do: get "controller#action"
```

## cloud9で、rails s をするとき

```sh
$ rails server -b $IP -p $PORT
```

previewは、Preview -> Preview Runnning Application


## Git管理

- [ref] Ruby on Rails Tutorial  
<https://railstutorial.jp/chapters/beginning?version=5.1#cha-beginning>  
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

## HEROKUにデプロイする時


- HEROKUは、sqliteが使えない。代わりに、postgresqlを使う  
<https://devcenter.heroku.com/articles/sqlite3>

- "pg"というpackageが、必要

production環境（HEROKUの環境）で、それらを行うよう、Gemfileと、config/database.ymlを編集


[Gemfile]

```Gemfile
group :development, :test do
  gem 'sqlite3', '1.3.13'
  gem 'byebug',  '9.0.6', platform: :mri
end

group :production do
  gem 'pg', '0.20.0'
end
```

[config/database.yml]

```yml
# production:
#   <<: *default
#   database: db/production.sqlite3

production:
  adapter: postgresql
  database: my_database_production
  pool: 5
  timeout: 5000
```








