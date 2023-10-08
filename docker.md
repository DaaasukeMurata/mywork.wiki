
# 環境設定 for windows

## WSL2 install

省略

### Docker Desktop for Windowsのinstall

https://www.docker.com/ からDL

### Docker Desktop for Windowsの設定

- Start Docker Desktop when you log in : Window起動時に自動起動。default OFF。よく使う場合はONに。

- Use the WSL2 base engine : ONに。defaultもON


# docker コマンド

dockerコマンドは「何を」「どうする」「具体的な名前」の命名規則で成り立っている。

```docker run```も、```docker container run [イメージ名]```を省略した形。

```docker container run [イメージ名]```

## docker run error [ocker: Error response from daemon: Ports are not available: exposing port TCP 0.0.0.0:80 -> 0.0.0.0:0: ]

portが別のプロセスで使われている。上の例だと80番。

以下のように81など使われていないportを指定すればOK

```docker run --name tutorial -d -p 81:80 docker/getting-started```

hostの81番を、コンテナの80番に割り当て。これを実行後、```http://localhost:81``` でアクセス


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

# イメージ一覧

```
$ docker images
REPOSITORY                           TAG                 IMAGE ID            CREATED             SIZE
21mm-docker.dndev.net/integ/aditpf   latest              58cbf3d43318        8 days ago          4.97GB
21mm-docker.dndev.net/integ/aditpf   <none>              8ef18c23fcab        3 months ago        3.26GB
```


# コンテナ

## コンテナ一覧

```
# 全コンテナ
$ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
4546b6a2908a        8ef18c23fcab        "/bin/bash"         4 weeks ago         Exited (0) 8 minutes ago                       aditpf

# 動作中のコンテナ
$ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

## コンテナ削除

```
$ docker rm &{CONTAINER ID}
```

## コンテナ起動・停止

```
# 起動
$ docker start &{CONTAINER ID}

# 停止
$ docker stop &{CONTAINER ID}
```

