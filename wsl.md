# WSL

## wsl-openコマンド

wsl-open

https://github.com/4U6U57/wsl-open

### install

```
# Get npm if you don't have it already
sudo apt-get install -yqq npm

# Install
sudo npm install -g wsl-open
```

npm installでエラーが出る場合、npmにproxyの設定

```
# ERROR 
 .
 .
npm ERR! If you are behind a proxy, please make sure that the
npm ERR! 'proxy' config is set properly.  See: 'npm help config'
 .
 .


# set proxy
sudo npm -g config set proxy http://proxy.local.denso-ten.com:8080
sudo npm -g config set https-proxy http://proxy.local.denso-ten.com:8080

```

npm installがうまくいかない場合、直接ファイルをパスの通ったフォルダにコピー

```sh
curl -o ./wsl-open https://raw.githubusercontent.com/4U6U57/wsl-open/master/wsl-open.sh
sudo mv ./wsl-open /usr/bin
```

## lsの色が見づらい（特にディレクトリ）

https://github.com/seebi/dircolors-solarized

Downloadを、~/.dircolorsに設定

```
git clone https://github.com/seebi/dircolors-solarized.git
ln -s dircolors-solarized-master/dircolors.256dark .dircolors
```

## lsの、windowsのディレクトリの色が見づらい２

Windows側のディレクトリは、`DIR`ではなく、`OTHER_WRITABLE`で設定。

■ 変更方法

- `dircolors -p > ~/.dircolors`を実行して、現在のdircolors設定を.dircolorsファイルに保存します。

- エディタで.dircolorsファイルを開き、`OTHER_WRITABLE`行を編集。


```
OTHER_WRITABLE 34;40 # dir that is other-writable (o+w) and not sticky
```


- .bashrcファイルなどのシェルの起動スクリプトで、次の行を追加して.dircolorsファイルを読み込みます。```eval "$(dircolors -b ~/.dircolors)"```の行追加。



## bash プロンプトを見やすくする

bash 4.0以降であれば、環境変数`PROMPT_DIRTRIM`でプロンプトの階層表示を制限できる。`~/.bashrc`で設定。

```
daisuke@DTEN72198NB:/mnt/c/Users/00008567/OneDrive - デンソーテン/work/21mm_src$ export PROMPT_DIRTRIM=2
daisuke@DTEN72198NB:.../work/21mm_src$
```


## Docker install

http://j-levia.hatenablog.jp/entry/2019/01/02/234032

下記エラーが発生する場合、1度WSLを管理者権限で実行

```
$ docker ps
docker: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?.

# serciceの状態を確認
$sudo service docker status
Docker is not running
```



`docker: failed to register layer: Error processing tar file(exit status 1): invalid argument.`のエラーで動作しない

https://kagasu.hatenablog.com/entry/2019/02/11/200513

Docker 17.09.1 からマウント時に使うようになった MS_SLAVE と言うのをWSLがサポートしていないのが原因らしく、下記のように17.09.0を使用して回避。

```
% curl -O https://download.docker.com/linux/debian/dists/stretch/pool/stable/amd64/docker-ce_17.09.0~ce-0~debian_amd64.deb
% sudo dpkg -i docker-ce_17.09.0\~ce-0\~debian_amd64.deb
% docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
9db2ca6ccae0: Pull complete
Digest: sha256:4b8ff392a12ed9ea17784bd3c9a8b1fa3299cac44aca35a85c90c5e3c7afacdc
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

