# install

## Global install

apt installで実施。Ubuntu16以前だと、古いverが入るらしい。

```
# Ubuntu 18.04
$ sudo apt install global
   ・
   ・

$ global --version
global (GNU GLOBAL) 6.6.2
```

## Setting for vim

- gtags.vimを、~/.vim/plugin/にコピー

```
$ mkdir -p ~/.vim/plugin
$ cp /usr/share/vim/addons/plugin/gtags.vim ~/.vim/plugin/
```


- ~/.vimrc への設定記載

```
$ cat ~/.vimrc

"global shortcut
map <C-g> :Gtags
map <C-h> :Gtags -f %<CR>
map <C-j> :GtagsCursor<CR>
map <C-n> :cn<CR>
map <C-p> :cp<CR>
```

