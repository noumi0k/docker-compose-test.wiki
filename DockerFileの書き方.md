[DockerFileドキュメント](http://docs.docker.jp/engine/reference/builder.html)

Dockerfileの書き方サンプル(書いたメモ
```
FROM centos:7
RUN yum install -y java
RUN touch /tmp/test.txt
ADD apache-tomcat-9.0.27.tar.gz /opt/
CMD [ "/opt/apache-tomcat-9.0.27/bin/catalina.sh", "run" ]
```

DockerfileからDockerイメージを作成
```
docker build -t [コンテナ名]:[タグ名] -f [Dockerfile名] .
```
