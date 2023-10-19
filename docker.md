
# 環境設定 for windows

## WSL2 install

省略

### Docker Desktop for Windowsのinstall

https://www.docker.com/ からDL

### Docker Desktop for Windowsの設定

- Start Docker Desktop when you log in : Window起動時に自動起動。default OFF。よく使う場合はONに。

- Use the WSL2 base engine : ONに。defaultもON

# ユースケースごとコマンド

## python + selenium 実行環境

https://qiita.com/ryoheiszk/items/93b2d52eec370c09a22e

毎回起動時

```sh
docker-compose up -d
docker-compose exec app bash
```

環境の、python libs

```sh
root@ff8f06561b2c:/app# pip list
Package     Version
----------- -------
autopep8    1.5.7
pip         23.0.1
pycodestyle 2.7.0
selenium    3.141.0
setuptools  57.5.0
toml        0.10.2
urllib3     1.26.5
wheel       0.40.0

[notice] A new release of pip is available: 23.0.1 -> 23.3
[notice] To update, run: pip install --upgrade pip
```



## Dockerfileからbuildして実行

``` sh
# Dockerfileがある場所で実行
docker build ./ -t &{任意のimage名}

# コンテナ起動 -dは裏で実行
docker run -d -p 8001:80 &{image名}

# コンテナ停止
docker ps -a  # コンテナ名確認
docker stop &{コンテナ名}

# image削除（もう使わないとき）
docker rm &{コンテナ名}
docker image rm &{image名}
```

## docker-compose.ymlファイルから実行
``` sh
# docker-compose.yml ファイルがある場所で実行

# コンテナ起動 -dは裏で実行
docker compose up -d

# image削除
docker compose down
```


# docker コマンド

dockerコマンドは「何を」「どうする」「具体的な名前」の命名規則。```docker image ls```、```docker image rm``` とか。

省略されている場合、```docker run```も、```docker container run [イメージ名]```を省略した形。

```docker container run [イメージ名]```

## docker run error [ocker: Error response from daemon: Ports are not available: exposing port TCP 0.0.0.0:80 -> 0.0.0.0:0: ]

portが別のプロセスで使われている。上の例だと80番。

以下のように81など使われていないportを指定すればOK

```docker run --name tutorial -d -p 81:80 docker/getting-started```

hostの81番を、コンテナの80番に割り当て。これを実行後、```http://localhost:81``` でアクセス

## 名前をつけてimageをビルド

ここで付けた名前が、```docker image ls```でも表示される

```docker build &{Dockerファイルがあるpath} -t &{命名}```


# docker composeとは

xxxx.ymlで記載されたコマンドをまとめて実行するもの

例

``` yml
version: '3'
services:
  httpd:
    image: httpd
    ports:
      - '81:80'
    volumes:
      - ./htdocs:/usr/local/apache2/htdocs
```

| 項目      | 内容                 |
| --------- | -------------------- |
| version:  | 書き方のversion      |
| services: | コンテナの情報、定義 |



## docker compose コマンド

xxx.ymlがあるディレクトリで、```docker compose up``` で実行```docker compose down ``` で終了

## docker compose内の、外のコンテナの指定

Docker Composeで環境を構築すると、各Dockerが自動的に接続する「共通ネットワーク」が自動で生成される。

そのネットワーク内では、各コンテナ名を指定することでIPアドレスやドメインの概念を必要とせず、接続可能。

例：下記の、```host=mysql```　のところは、mysqlという別のコンテナを示している。
```php
<?php
try{
    $db = new PDO('mysql:host=mysql;dbname=mysql', 'root', '12345678');
    $msg = 'Connection successfull';
```


# Dockerfile

イメージをinstallするときの設定ファイル

``` docker
FROM ubuntu:latestad
RUN apt-get update && apt-get install -y nginx
ADD index.html /var/www/html/
CMD [ "nginx", "-g", "daemon off;" ]
```

### Dockerfileコマンド

| コマンド | 意味                                                   |
| -------- | ------------------------------------------------------ |
| FROM     | イメージの指定                                         |
| RUN      | 実行                                                   |
| ADD      | ファイルのコピー                                       |
| CMD      | こんな実行時に、コンテナ内で自動実行するコマンドの指定 |

# yml(docker compose up)と、Dockerfileの使い分け

docker composeがbaseにあり、
docker composeでは対応できない、詳細な設定をしたい場合、Dockerfileを使う。

docker-compose.yml

```yml
version: '3.8'
volumes:
    mysql_db: {}
    .
    .
    .
  httpd:
    build: ./apache/
    volumes:
      - ./htdocs:/var/www/html
    ports:
      - '8001:80'
```

./apache/Dockerfile
``` Dockerfile
FROM php:7.3-apache
RUN docker-php-ext-install pdo_mysql
```

の、```build: ./apache/ ```で、Dockerfileを使ってビルド時にコマンドを実行している


# イメージとコンテナ

イメージから、コンテナを作成。コンテナを起動/終了。

基本的に様々なイメージを組み合わせて複数のコンテナを作る。

1イメージ = 1コンテナ

## コンテナ種類

### Linux OSのコンテナ

| イメージ | コンテナ |
| -------- | -------- |
| busybox  | BusyBox  |
| ubuntu   | Ubuntu   |
| centos   | CentOS   |

### Webサーバ、データベースのコンテナ

| イメージ | コンテナ |
| -------- | -------- |
| httpd    | Apache   |
| mariadb  | MariaDB  |
| mysql    | MySQL    |

### プログラミング実行環境

| イメージ | コンテナ         |
| -------- | ---------------- |
| gcc      | C, C++コンパイラ |
| python   | Python           |

### その他

| イメージ  | コンテナ  |
| --------- | --------- |
| Node      | Node.js   |
| Redmine   | Redmine   |
| Wordpress | WordPress |

## ライフサイクル

![Alt text](img/docker_lifecycle.png)

| ↑の動作                            | コマンド              |
| ---------------------------------- | --------------------- |
| イメージをDocker Hubから持ってくる | docker compose build  |
| コンテナ構築                       | docker compose create |
| コンテナ起動                       | docker compose start  |
| コンテナ停止                       | docker compose stop   |
| コンテナ破壊                       | docker compose rm     |


# AWSを使ったコンテナ公開

## AWS EC2 インスタンス作成

- Amazon Linuxを選択

- HTTP / HTTPSを有効にする

- キーを作成し、pemファイルをDL

- パブリックIPv4 DNSをメモっておく：例```ec2-xx-xxx-xxx-xx.ap-southeast-2.compute.amazonaws.com```

- 終わったら、インスタンスの停止を忘れないこと。課金される。

## EC2に、docker install

login (local)
``` sh
ssh -i &{pemファイル} ec2-user@ec2-x-xxx-xxxx-xxx.ap-southeast-2.compute.amazonaws.com
```

docker install (EC2)
``` sh
sudo yum install -y docker
```

docker 起動 (EC2)
``` sh
sudo systemctl start docker
```

dockerユーザgroup作成 (EC2)(反映には、一度logout必要)
``` sh
sudo usermod -aG docker ec2-user
```

起動時にdocker起動するよう設定 (EC2)
``` sh
sudo systemctl enable docker
```

## EC2にDockerfine転送 & 実行

Dockerfileの設置先作成 (EC2)
``` sh
sudo mkdir /var/docker
sudo chmod 777 /var/docker
```

ファイルを転送 (local)
``` sh
scp -i &{pemファイル} &{コピー元localファイル ./*} ec2-user@ec2-x-xxx-xxxx-xxx.ap-southeast-2.compute.amazonaws.com:/var/docker
```
dockerの実行。localでやるときと一緒 (EC2)


# Docker Hub

https://hub.docker.com/

imageが公開されているサービス

## 項目

「Supported tags and respective Dockerfile links」：使用できる主要version

![Alt text](img/docker_dockerhub.png)


「Environment Variables」：設定できる環境変数

![Alt text](img/docker_dockerhub2.png)

## image種類

- Official Image : 公式

- Verified Publisher : 比較的安全 
