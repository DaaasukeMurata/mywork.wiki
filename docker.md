# イメージとコンテナ

イメージから、コンテナを作成。
コンテナを起動/終了。

```
# コンテナ作成
docker run &{REPOSITORY}

# コンテナ削除
docker rm &{CONTAINER NAME}
```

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

