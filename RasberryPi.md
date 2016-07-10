# index

<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [index](#index)
	- [vimの設定](#vim設定)
	- [lsのエイリアス設定](#ls設定)

<!-- /TOC -->

## vimの設定

vimインストール

    sudo apt-get install vim

.vimrc作成

    $ cp /usr/share/vim/vimrc ~/.vimrc


set nocompatible設定

    " Uncomment the next line to make Vim more Vi-compatible
    " NOTE: debian.vim sets 'nocompatible'.  Setting 'compatible' changes numerous
    " options, so any other options should be set AFTER setting 'compatible'.
    set nocompatible



## lsのエイリアス設定

~/.bash_aliases作成

[.bash_aliases]

    alias la='ls -a'
    alias ll='ls -la'
    alias l='ls'
    # export LSCOLORS=gxfxcxdxbxegedabagacad


