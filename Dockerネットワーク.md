Dockerネットワーク準備
```
# Dockerネットワーク作成
$ docker network create [network名]

# Dockerネットワーク確認
$ docker network ls

# Dockerネットワークの詳細確認
$ docker network inspect [network名]
```

ネットワークを指定してコンテナを起動する
```
# docker run --name [Docker名] --network [network名] 
```

[参考サイト](https://knowledge.sakura.ad.jp/16082/)にある例
```
# docker run --name mysql --network wordpress-network -e MYSQL_ROOT_PASSWORD=my-secret-pw -d mysql:5.7
# docker run --name wordpress --network wordpress-network -e WORDPRESS_DB_PASSWORD=my-secret-pw -p 8080:80 -d wordpress
```

[オプションはこっちに書いてある](https://github.com/noumi0k/docker-compose-test/wiki/DockerFile%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9)
