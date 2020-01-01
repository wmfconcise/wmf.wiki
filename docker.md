
### 查看容器
    docker ps [OPTIONS]
    列出所有容器：docker ps -a

### 删除容器
    docker rm [OPTIONS] CONTAINER [CONTAINER...]
    删除全部：docker rm $(docker ps -a -q)

### 停止、启动、杀死一个容器
    docker stop <CONTAINER_NAME or ID>
    docker start <CONTAINER_NAME or ID>
    docker kill <CONTAINER_NAME or ID>

### 镜像删除
    docker rmi [image]
    或
    docker image rm [image]
        -f, -force: 强制删除镜像，即便有容器引用该镜像；
        -no-prune: 不要删除未带标签的父镜像；
    或
    通过id删除镜像 docker rmi [imageid]

说明：
    当通过该镜像创建的容器未被销毁时，镜像是无法被删除的。
    建 1.先删除引用这个镜像的容器；2.再删除这个镜像；

### 容器删除
    docker rm 9d59e2278553

### 清理镜像
    Docker在使用一段时间后，系统一般都会残存一些临时的、没有被使用的镜像文件，可以通过以下命令进行清理：
    docker image prune
        它支持的子命令有：
        -a, --all: 删除所有没有用的镜像，而不仅仅是临时文件；
        -f, --force：强制删除镜像文件，无需弹出提示确认；
    执行完 docker image prune 命令后，还是告诉我们释放了多少存储空间。
