
- [差分ファイル取得](#%E5%B7%AE%E5%88%86%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%8F%96%E5%BE%97)
- [branchの通常の使い方](#branch%E3%81%AE%E9%80%9A%E5%B8%B8%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)
- [conflict解消](#conflict%E8%A7%A3%E6%B6%88)
- [GitHubで、画像用に空のbranch作成](#github%E3%81%A7%E7%94%BB%E5%83%8F%E7%94%A8%E3%81%AB%E7%A9%BA%E3%81%AEbranch%E4%BD%9C%E6%88%90)
- [remote repository追加](#remote-repository%E8%BF%BD%E5%8A%A0)
- [環境設定](#%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)
- [初期化](#%E5%88%9D%E6%9C%9F%E5%8C%96)

## 差分ファイル取得

- [ref]Gitで差分ファイルを抽出+zipファイル化する方法
  <https://www.granfairs.com/blog/staff/git-archivediff>

```sh
$ git archive {branch/revision} `git diff --name-only {branch/revision}..{branch/revision} --diff-filter=ACMR` -o archive.zip
```

- `git archive`: 指定したrevisionのアーカイブを作成
- `git diff --name-only`: 差分のファイル名を出力
- `git diff --diff-filter=ACMR`: 削除されたファイルが、git archiveでエラーとなるため、A=追加、C=コピー、M=変更、R=リネームを対象に指定


## branchの通常の使い方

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

## conflict解消

- [ref] Git でのコンフリクトの解消方法
<http://www-creators.com/archives/1938>


`git pull`でmergeに失敗。

```sh
$ git pull
Auto-merging .gitignore
CONFLICT (content): Merge conflict in .gitignore
Automatic merge failed; fix conflicts and then commit the result.

```

`git status`でconflictしているファイルを確認。
下記では、.gitignoreがそう。

```sh
$ git status
On branch master
Your branch and 'origin/master' have diverged,
and have 3 and 1 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)

        both modified:   .gitignore

no changes added to commit (use "git add" and/or "git commit -a")
```

対象ファイルを修正。

修正したファイルをadd & commit

```sh
$ git add .gitignore

# git statusを見ると、"All conflicts fixed"とありconflictが解消されている。
$ git status
On branch master
Your branch and 'origin/master' have diverged,
and have 3 and 1 different commits each, respectively.
  (use "git pull" to merge the remote branch into yours)
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

# commitすることで、mergingが終了する。
$ git commit -m "merge"
```


## GitHubで、画像用に空のbranch作成

```sh
# ファイルを削除するので、作業とは別場所に再取得
$ git clone git@github.com:DaaasukeMurata/play_w_googlehome.git
$ cd play_w_googlehome

# --orphanをつけると、親無しの空のbranchとなる
$ git checkout --orphan images

# git管理、管理外のファイル全削除（.gitだけ残る）
$ git rm -rf .
$ git clean -fdx

# dummyファイル作成し、commit & push
$ echo dummy > dummy_file
$ git add dummy_file
$ git commit -m "create images branch"
[images (root-commit) 8afb4c5] create image branch
 1 file changed, 1 insertion(+)
 create mode 100644 dummy_file

$ git push origin images
```

branch作成後は、GitHubのHPで画像追加を行ったほうがやりやすい。





## remote repository追加

```sh
# originとして、remote repository追加
$ git remote add origin git@github.com:DaaasukeMurata/xxxxxx.git
$ git remote -v
origin	git@github.com:DaaasukeMurata/xxxxxx.git (fetch)
origin	git@github.com:DaaasukeMurata/xxxxxx.git (push)

$ git push -u origin --all
```


## 環境設定

```sh
$ git config --global user.name "Daisuke Murata"
$ git config --global user.email daaaaaasuke@gmail.com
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
