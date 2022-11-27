
# Git

- [Git](#git)
  - [git管理になっているが、更新したくないファイル](#git管理になっているが更新したくないファイル)
  - [Retrive diff](#retrive-diff)
  - [Regular usage of branch](#regular-usage-of-branch)
  - [Resolve conflict](#resolve-conflict)
  - [Create empty branch on GitHub to upload image for README.md](#create-empty-branch-on-github-to-upload-image-for-readmemd)
  - [Add remote repository(ex. GitHub)](#add-remote-repositoryex-github)
  - [Create repository](#create-repository)
  - [Configuration before use](#configuration-before-use)


## git管理になっているが、更新したくないファイル

.gitignoreに記載していても、すでにgit管理のファイルは変更するとコミット対象になる。


```sh
git update-index --skip-worktree [ファイル名]
```

で対象外に変更可能

設定の確認

```sh
git ls-files -v | grep ^S

```

戻すためのオプションは--no-skip-worktreeです。最初にnoが入っています。


https://qiita.com/usamik26/items/56d0d3ba7a1300625f92





## Retrive diff

- [ref]Gitで差分ファイルを抽出+zipファイル化する方法
  <https://www.granfairs.com/blog/staff/git-archivediff>

```sh
$ git archive {branch/revision} `git diff --name-only {branch/revision}..{branch/revision} --diff-filter=ACMR` -o archive.zip
```

- `git archive`: 指定したrevisionのアーカイブを作成
- `git diff --name-only`: 差分のファイル名を出力
- `git diff --diff-filter=ACMR`: 削除されたファイルが、git archiveでエラーとなるため、A=追加、C=コピー、M=変更、R=リネームを対象に指定


## Regular usage of branch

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

## Resolve conflict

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


## Create empty branch on GitHub to upload image for README.md

GitHubで、画像用に空のbranch作成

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


## Add remote repository(ex. GitHub)

```sh
# originとして、remote repository追加
$ git remote add origin git@github.com:DaaasukeMurata/xxxxxx.git
$ git remote -v
origin	git@github.com:DaaasukeMurata/xxxxxx.git (fetch)
origin	git@github.com:DaaasukeMurata/xxxxxx.git (push)

$ git push -u origin --all
```

## Create repository

```sh
$ cd workspace

# repository作成作成
$ git init
Initialized empty Git repository in ~/workspace/

# file追加
$ git add -A

# commit
$ git commit -m "First commit"
```

## Configuration before use

```sh
$ git config --global user.name "Daisuke Murata"
$ git config --global user.email daaaaaasuke@gmail.com
```
