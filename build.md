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
wget -4 http://archive.cloudera.com/cdh5/cdh/5/hadoop-2.6.0-cdh5.5.1.tar.gz
tar xvzf hadoop-2.6.0-cdh5.5.1.tar.gz
```

- 1.9 配置环境变量
修改~/.bashrc文件。在文件末尾加入下面配置信息：
```
export JAVA_HOME=/usr/lib/jvm/java-7-oracle
export HADOOP_HOME=/home/linshangzhen/hadoop/hadoop-2.6.0-cdh5.5.1
export HADOOP_CONFIG_HOME=$HADOOP_HOME/etc/hadoop
export PATH=$PATH:$HADOOP_HOME/bin
export PATH=$PATH:$HADOOP_HOME/sbin
```

- 1.10 修改etc/hosts
```

```
- 1.11 保存为临时镜像（docker终端）
```
docker ps   //查看容器ID
docker commit [当前容器id] ubuntu:temp
```


>**注：**至此，安装环境已准备好，接下来对master和slave分别进行配置

#### 2.配置master（NameNode+ResourceManager）

 - 2.0 启动master和slave
```
docker run -ti -d -p 50001:22 -h master ubuntu:temp
docker run -ti -d -p 50002:22 -h slave ubuntu:temp
```

 - 2.1 ssh连接
```
//第一步：产生密钥（master，slave）
$ ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa

//第二步：导入authorized_keys，实现local免密码登陆（master）
$ cat ~/.ssh/id_dsa.pub >> ~/.ssh/authorized_keys

//第三步：进入master的.ssh目录，将master的authorized_keys拷贝到slave上（master）
scp authorized_keys linshangzhen@slave:~/.ssh/authorized_keys_from_master

//第四步：进入slave的.ssh目录，将master的公钥添加到authorized_keys中，实现master到slave的免密码登陆（slave）
cat authorized_keys_from_master  >>  authorized_keys
```

- 2.2 hadoop-env.sh配置
```
# The java implementation to use.
export JAVA_HOME=/usr/lib/jvm/java-7-oracle
```

- 2.3 core-site.xml配置
```
<property>
  <name>fs.defaultFS</name>
  <value>hdfs://master:9000</value>
</property>
```

- 2.4 hdfs-site.xml配置
```
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>2</value>
        <final>true</final>
    </property>

    <property>
        <name>dfs.namenode.name.dir</name>
        <value>/home/linshangzhen/hadoop/dfs/name</value>
        <final>true</final>
    </property>
</configuration>
```
>**注：**之前要新建文件夹/home/linshangzhen/hadoop/dfs/name

- 2.5 mapred-site.xml配置
```
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```

- 2.6 yarn-site.xml配置
```
```

- 2.7 格式化 namenode
```
hadoop namenode -format
```













#### 3.配置slave（DataNode+NodeManager）
- 2.2 core-site.xml配置
```
<property>
  <name>fs.defaultFS</name>
  <value>hdfs://master:9000</value>
</property>
```

- 2.3 hdfs-site.xml配置
```
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>2</value>
        <final>true</final>
    </property>

    <property>
        <name>dfs.datanode.data.dir</name>
        <value>/home/linshangzhen/hadoop/dfs/data</value>
    </property>
</configuration>
```

- 2.4 mapred-site.xml配置
```
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```

