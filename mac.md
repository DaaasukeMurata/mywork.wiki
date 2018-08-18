<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [terminalの色設定](#terminal%E3%81%AE%E8%89%B2%E8%A8%AD%E5%AE%9A)
- [.DS_Storeを作成しない](#dsstore%E3%82%92%E4%BD%9C%E6%88%90%E3%81%97%E3%81%AA%E3%81%84)
- [lubuntu settings](#lubuntu-settings)
    - [wifi driver install](#wifi-driver-install)
    - [backlightを暗くしたい](#backlight%E3%82%92%E6%9A%97%E3%81%8F%E3%81%97%E3%81%9F%E3%81%84)
    - [mozc install](#mozc-install)
- [ssh接続時にterminalの色変更](#ssh%E6%8E%A5%E7%B6%9A%E6%99%82%E3%81%ABterminal%E3%81%AE%E8%89%B2%E5%A4%89%E6%9B%B4)
- [raspのsambaショートカット作成](#rasp%E3%81%AEsamba%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%AB%E3%83%83%E3%83%88%E4%BD%9C%E6%88%90)
- [viに色付け](#vi%E3%81%AB%E8%89%B2%E4%BB%98%E3%81%91)
- [lsに色付け](#ls%E3%81%AB%E8%89%B2%E4%BB%98%E3%81%91)

<!-- /TOC -->

# terminalの色設定

- [ref] お前らのターミナルはダサい  
<https://qiita.com/kinchiki/items/57e9391128d07819c321>

icebergがよい感じ。

# .DS_Storeを作成しない

- [ref] .DS_Storeの仕組みと削除＆作成しないよう設定する方法  
<http://uxmilk.jp/48160>

```sh
$ defaults write com.apple.desktopservices DSDontWriteNetworkStores True
```


# lubuntu settings

## wifi driver install

32bit版であることに注意

```
── i386
    ├── bcmwl-kernel-source_6.30.223.248+bdcom-0ubuntu0.2_i386.deb
    ├── dkms_2.2.0.3-1.1ubuntu5.14.04.7_all.deb
    ├── fakeroot_1.20-3ubuntu2_i386.deb
    └── libfakeroot_1.20-3ubuntu2_i386.deb
```

<http://packages.ubuntu.com/trusty/i386/libfakeroot/download>

<http://packages.ubuntu.com/trusty/i386/fakeroot/download>

<http://packages.ubuntu.com/trusty-updates/all/dkms/download>

<http://packages.ubuntu.com/trusty-updates/i386/bcmwl-kernel-source/download>

```sh
$ dpkg -i xxxx.deb
```

## backlightを暗くしたい

```sh
$sudo apt-get install xbacklight
$xbacklight -set 40
```

## mozc install

```sh
$sudo apt-get -y install ibus-mozc python-appindicator
$sudo reboot
```

Menu -> Preference -> Keyboard Input Methods

InputMethodでmozcを設定



# ssh接続時にterminalの色変更

- [ref] Macのターミナルで、sshの接続先に応じてテーマ(背景色)を変更する  
<http://labs.septeni.co.jp/entry/20141024/1414120224>

- Terminalの色変更は、apple scriptで実施

- Terminalから、apple script実行は、`/usr/bin/osascript -e "command"`で実施

- `alias ssh='ssh-change-theme.sh'`を設定して利用

- "Novel"、"Pro"などの名前は、ターミナル->環境設定->プロファイルの名前

[ssh-change-theme.sh]

```sh
#!/bin/bash

# /usr/bin/osascript -e はapple scriptの実行
set_profile() {
 /usr/bin/osascript -e "tell application \"Terminal\" to set current settings of first window to settings set \"$1\""
}

# alias ssh='ssh-change-theme.sh' と設定して使う
if [[ "$@" != "" ]]; then
  set_profile "Novel"
  ssh $@
  set_profile "Pro"
else
  ssh $@
fi
```



# raspのsambaショートカット作成

command + kで、

`smb://128.247.77.200`

に接続。

pathを確認して、シンボリックリンク作っておく

```sh
$ df
Filesystem                       512-blocks      Used Available Capacity  iused    ifree %iused  Mounted on
//GUEST:@128.247.77.200/rasp_smb   27121168   9038040  18083128    34%  4519018  9041564   33%   /Volumes/rasp_smb

$ ln -s /Volumes/rasp_smb rasp_smb
```


# viに色付け

- [ref] Mac OSXのvimにカラーリングできるようにしてみた  
<http://hiroki-tkg.com/?p=1261>

molokai入手

<http://www.vim.org/scripts/script.php?script_id=2340>  
(packageの「molokai.vim」)  
`$ git clone https://github.com/tomasr/molokai` でもOK

```sh
mkdir -p ~/.vim/colors
sudo mv ~/Downloads/molokai.vim ~/.vim/colors/molokai.vim
```

.vimrcファイル作成

```sh
cp /usr/share/vim/vimrc ~/.vimrc
vim ~/.vimrc
```

[.vimrc]
```
colorscheme molokai
syntax on
```

コメントの色が見づらいので、変更

[molokai.vim]
```sh
MacbookAir:colors murata$ diff molokai.vim molokai_kai.vim 
21c21
< let g:colors_name="molokai"
---
> let g:colors_name="molokai_kai"
206c206,207
<    hi Comment         ctermfg=59
---
> "   hi Comment         ctermfg=59
>    hi Comment         ctermfg=yellow
```



# lsに色付け

`ls -G`

だと色付けされる。
そのため、

.bashrcにaliasを設定する。  
ついでにLSCOLORSで、色変更できる。

[.bashrc]
```bash
alias ls='ls -G'
alias la='ls -a'
alias ll='ls -la'
alias l='ls'
export LSCOLORS=gxfxcxdxbxegedabagacad
```


[.bash_profile]
```bash
if [ -f ~/.bashrc ] ; then
. ~/.bashrc
fi
```
