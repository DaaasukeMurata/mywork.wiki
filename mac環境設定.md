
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



