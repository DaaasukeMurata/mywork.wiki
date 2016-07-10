# mac 環境設定

<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [mac 環境設定](#mac-環境設定)
	- [lsに色付け](#ls色付)

<!-- /TOC -->

## lsに色付け

    ls -G

だと色付けされる。
そのため、

.bashrcにaliasを設定する。  
ついでにLSCOLORSで、色変更できる。

[.bashrc]

    alias ls='ls -G'
    alias la='ls -a'
    alias ll='ls -la'
    alias l='ls'
    export LSCOLORS=gxfxcxdxbxegedabagacad

[.bash_profile]

    if [ -f ~/.bashrc ] ; then
    . ~/.bashrc
    fi



