### 替换命令
<pre>
jar uf xxx.jar BOOT-INF/classes/application.properties
</pre>
需要注意的是 外面要替换的配置文件目录要跟jar包里的一致。
* 具体jar命令用法请敲 `jar`

### docker镜像jar包启动程序前替换jar包配置文件脚本
1.DockFile
<pre>
#  build image with:
#  docker build -t IMG_NAME:VER .

FROM xxx-images
LABEL maintainer="author"
RUN mkdir -p /app
ADD target/*.jar /app/yyy.jar
ADD entrypoint.sh /app/entrypoint.sh
RUN chmod +x /app/entrypoint.sh
EXPOSE 8080/tcp
WORKDIR /app
ENTRYPOINT ["./entrypoint.sh"]
</pre>

2.entrypoint.sh
<pre>
#!/bin/bash
jar uf cesmart.jar BOOT-INF/classes/application.properties
java -jar -Dserver.port=8080 yyy.jar
</pre>
注意`entrypoint.sh`脚本必须要`#!/bin/bash`开头，不然容器启动不了，替换的源文件不存在的话不会替换成功。