<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [terminalの色設定](#terminalの色設定)
- [.DS_Storeを作成しない](#ds_storeを作成しない)
- [lubuntu settings](#lubuntu-settings)
    - [wifi driver install](#wifi-driver-install)
    - [backlightを暗くしたい](#backlightを暗くしたい)
    - [mozc install](#mozc-install)
- [ssh接続時にterminalの色変更](#ssh接続時にterminalの色変更)
- [raspのsambaショートカット作成](#raspのsambaショートカット作成)
- [viに色付け](#viに色付け)
- [lsに色付け](#lsに色付け)

<!-- /TOC -->

# terminalの色設定

https://qiita.com/kinchiki/items/57e9391128d07819c321

icebergがよい感じ。

# .DS_Storeを作成しない

http://uxmilk.jp/48160

```sh
$ defaults write com.apple.desktopservices DSDontWriteNetworkStores True
```


# lubuntu settings

## wifi driver install

32bit版であることに注意

    ── i386
        ├── bcmwl-kernel-source_6.30.223.248+bdcom-0ubuntu0.2_i386.deb
        ├── dkms_2.2.0.3-1.1ubuntu5.14.04.7_all.deb
        ├── fakeroot_1.20-3ubuntu2_i386.deb
        └── libfakeroot_1.20-3ubuntu2_i386.deb


http://packages.ubuntu.com/trusty/i386/libfakeroot/download

http://packages.ubuntu.com/trusty/i386/fakeroot/download

http://packages.ubuntu.com/trusty-updates/all/dkms/download

http://packages.ubuntu.com/trusty-updates/i386/bcmwl-kernel-source/download


    $dpkg -i xxxx.deb

## backlightを暗くしたい

    $sudo apt-get install xbacklight
    $xbacklight -set 40


## mozc install

    $sudo apt-get -y install ibus-mozc python-appindicator
    $sudo reboot

Menu -> Preference -> Keyboard Input Methods

InputMethodでmozcを設定



# ssh接続時にterminalの色変更

http://labs.septeni.co.jp/entry/20141024/1414120224

・Terminalの色変更は、apple scriptで実施

・Terminalから、apple script実行は、`/usr/bin/osascript -e "command"`で実施

・`alias ssh='ssh-change-theme.sh'`を設定して利用

・"Novel"、"Pro"などの名前は、ターミナル->環境設定->プロファイルの名前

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

    $ df
    Filesystem                       512-blocks      Used Available Capacity  iused    ifree %iused  Mounted on
    //GUEST:@128.247.77.200/rasp_smb   27121168   9038040  18083128    34%  4519018  9041564   33%   /Volumes/rasp_smb

    $ ln -s /Volumes/rasp_smb rasp_smb



# viに色付け

http://hiroki-tkg.com/?p=1261

molokai入手

http://www.vim.org/scripts/script.php?script_id=2340  
(packageの「molokai.vim」)  
`$ git clone https://github.com/tomasr/molokai` でもOK


    mkdir -p ~/.vim/colors
    sudo mv ~/Downloads/molokai.vim ~/.vim/colors/molokai.vim


.vimrcファイル作成

    cp /usr/share/vim/vimrc ~/.vimrc
    vim ~/.vimrc

[.vimrc]

```
colorscheme molokai
syntax on
```

コメントの色が見づらいので、変更

[molokai.vim]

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




# lsに色付け

`ls -G`

だと色付けされる。
そのため、

.bashrcにaliasを設定する。  
ついでにLSCOLORSで、色変更できる。

[.bashrc]
```
alias ls='ls -G'
alias la='ls -a'
alias ll='ls -la'
alias l='ls'
export LSCOLORS=gxfxcxdxbxegedabagacad
```


[.bash_profile]

``` 
if [ -f ~/.bashrc ] ; then
. ~/.bashrc
fi
```
