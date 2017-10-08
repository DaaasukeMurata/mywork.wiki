
<!-- TOC -->

- [環境設定](#環境設定)
- [初期化](#初期化)
- [remote repository追加](#remote-repository追加)
- [branch](#branch)

<!-- /TOC -->

## 環境設定

```sh
$ git config --global user.name "Daisuke Murata"
$ git config --global user.email daaaaaa.suke@gmail.com
```

## 初期化

```sh
$ cd workspace

# repo作成
$ git init
Initialized empty Git repository in ~/workspace/

# file追加
$ git add -A

# commit
$ git commit -m "Initialize repository"
```

## remote repository追加

```sh
# originとして、remote repository追加
$ git remote add origin git@github.com:DaaasukeMurata/xxxxxx.git
$ git remote -v
origin	git@github.com:DaaasukeMurata/xxxxxx.git (fetch)
origin	git@github.com:DaaasukeMurata/xxxxxx.git (push)

$ git push -u origin --all
```

## branch

```sh
# branch作成
$ git checkout -b modify-README
Switched to a new branch 'modify-README'

# branchの一覧表示
$ git branch
  master
* modify-README

# ・・・README編集・・・

# branchにコミット(-a は、すべての変更を一括でcommit)
$ git commit -a -m "Improve the README file"

# ・・・動作確認・・・

# masterにマージし、branch削除
$ git checkout master
Switched to branch 'master'

$ git merge modify-README
Updating af72946..9dc4f64
Fast-forward
 README.md | 27 +++++----------------------
 1 file changed, 5 insertions(+), 22 deletions(-)


$ git branch -d modify-README
Deleted branch modify-README (was 9dc4f64).
```

