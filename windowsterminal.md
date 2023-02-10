# Install

Microsoft Storeからinstall

# 配色設定

![img/windows_terminal_colorsetting.png](img/windows_terminal_colorsetting.png)


# Git Bashが文字化けする

localeに、日本語を設定

■ 設定前
``` sh
00008567@DTEN85533NB MINGW64 ~
$ locale
LANG=
LC_CTYPE="C.UTF-8"
LC_NUMERIC="C.UTF-8"
LC_TIME="C.UTF-8"
LC_COLLATE="C.UTF-8"
LC_MONETARY="C.UTF-8"
LC_MESSAGES="C.UTF-8"
LC_ALL=
```

■ .bashrcに、以下追記
``` sh
export LC_ALL=ja_JP.utf8
export LANG=ja_JP.utf8
export LANGUAGE=ja_JP.utf8
export LC_CTYPE="ja_JP.utf8"
export LC_NUMERIC="ja_JP.utf8"
export LC_TIME="ja_JP.utf8"
export LC_COLLATE="ja_JP.utf8"
export LC_MONETARY="ja_JP.utf8"
export LC_MESSAGES="ja_JP.utf8"
```

### 参考文献

https://ygkb.jp/3494

# Git Bash .bashrc設定

- openコマンド
- ls
- promptの表示ディレクトリ深さを制限

```sh
# open
alias open="explorer"

# 日本語文字化け
export LC_ALL=ja_JP.utf8
export LANG=ja_JP.utf8
export LANGUAGE=ja_JP.utf8
export LC_CTYPE="ja_JP.utf8"
export LC_NUMERIC="ja_JP.utf8"
export LC_TIME="ja_JP.utf8"
export LC_COLLATE="ja_JP.utf8"
export LC_MONETARY="ja_JP.utf8"
export LC_MESSAGES="ja_JP.utf8"

# ls
alias ls='ls --color=auto'
alias la='ls -a'
alias ll='ls -la'
alias l='ls'
#export LSCOLORS=gxfxcxdxbxegedabagacad

# prompt
export PROMPT_DIRTRIM=2
```