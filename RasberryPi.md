<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [vimの設定](#vim設定)
	- [vimインストール](#vim)
	- [color変更](#color変更)
	- [.vimrc変更点](#vimrc変更点)
- [lsのエイリアス設定](#ls設定)
- [ソフトupdate](#update)

<!-- /TOC -->

# vimの設定

## vimインストール

    sudo apt-get install vim

.vimrc作成

    $ cp /usr/share/vim/vimrc ~/.vimrc


## color変更

molokai.vimの取得

    $ git clone https://github.com/tomasr/molokai
    $ mv molokai/colors/molokai.vim ~/.vim/colors/


・set nocompatible設定
・color themeをmolokaiに変更

## .vimrc変更点

[~/.vimrc]

    pi@raspberrypi:~ $ diff /usr/share/vim/vimrc ~/.vimrc
    15c15,16
    < "set compatible
    ---
    > set nocompatible
    > 
    19c20,22
    < "syntax on
    ---
    > syntax on
    > colorscheme molokai
    > set t_Co=256



# lsのエイリアス設定

~/.bash_aliases作成

[.bash_aliases]

    alias la='ls -a'
    alias ll='ls -la'
    alias l='ls'
    # export LSCOLORS=gxfxcxdxbxegedabagacad

# ソフトupdate

    sudo apt-get update
    sudo apt-get upgrade
    sudo rip-update
