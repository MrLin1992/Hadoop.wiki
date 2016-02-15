####1.准备

- 1.1 下载[docker-toolbox](https://www.docker.com/products/docker-toolbox)

- 1.2 打开docker终端，下载Ubuntu镜像
``` 
docker pull ubuntu:14.04 
```

- 1.3 启动容器
``` 
docker run -ti -p 50001:22 ubuntu:14.04
 ```

>**注：**``-p 50001:22``是将容器内的ssh服务端口22映射到虚拟机的50001端口，方便secureCRT连接容器

- 1.4 创建用户
```
adduser linshangzhen
```

- 1.5 安装ssh
```
sudo apt-get install ssh
```

>**注：**至此，可以利用secureCRT连接容器，注意连接主机名为虚拟机IP，连接端口为之前设置的50001，用户为linshangzhen，密码为linshangzhen

- 1.6 安装JDK
```
sudo apt-get install software-properties-common python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sodo apt-get update
apt-get install oracle-java7-installer
```

- 1.7 安装wget
```
sudo apt-get install -y wget
```

- 1.8 下载hadoop安装包并解压
```
cd ~
mkdir hadoop 
wget http://archive.cloudera.com/cdh5/cdh/5/hadoop-2.6.0-cdh5.5.1.tar.gz
tar xvzf hadoop-2.6.0-cdh5.5.1.tar.gz
```

- 1.9 保存为临时镜像
```
exit        //退出容器
docker ps   //查看容器ID
docker commit [当前容器id] ubuntu:temp
```
>**注：**至此，安装环境已准备好，接下来对master和slave分别进行配置

#### 2.配置master（NameNode+ResourceManager）

 - 2.1 ssh连接


#### 3.配置slave（DataNode+NodeManager）
