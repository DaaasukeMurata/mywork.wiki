# a variety of

<!-- TOC depthFrom:1 depthTo:6 insertAnchor:false orderedList:false updateOnSave:true withLinks:true -->

- [a variety of](#a-variety-of)
	- [viで矢印キーがBとかになる](#vi矢印b)
	- [sshの自動化](#ssh自動化)

<!-- /TOC -->

## viで矢印キーがBとかになる

vi互換が原因らしい。互換モード解除

    :set nocompatible


## sshの自動化

~/.ssh/config

    # RasberryPi3 
    Host _pi
    HostName 128.247.77.200
    User pi
    Port 22
    # IdentityFile ~/.ssh/[秘密鍵ファイル名]

と書いておくと、

    ssh _pi

で接続できるようになる。