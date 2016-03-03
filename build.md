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
>**注：**在使用sudo命令时遇到``[username] is not in the sudoers file``，可参考[这里](http://www.linuxidc.com/Linux/2010-12/30386.htm)

- 1.5 安装ssh并开启ssh服务
```
sudo apt-get install openssh-server
sudo /etc/init.d/ssh start
```
设置在容器启动时SSH服务自动启动，在/root/.bashrc后追加：
```
/usr/sbin/sshd
```
修改/etc/ssh/ssh_config
```
StrictHostKeyChecking no
UserKnownHostsFile /dev/null
```

>**注：**至此，可以利用secureCRT连接容器，注意连接主机名为虚拟机IP，连接端口为之前设置的50001，用户为linshangzhen，密码为linshangzhen


- 1.6 安装wget,vim,lrzsz
```
sudo apt-get update
sudo apt-get install wget
sudo apt-get install vim
sudo apt-get install lrzsz
```
>**注：**嫌JDK和Hadoop下载慢的话，可以在windows下下好后再``rz``到容器里

- 1.7 下载JDK安装包并解压
```
cd /usr/lib
wget http://download.oracle.com/otn-pub/java/jdk/7u79-b15/jdk-7u79-linux-x64.tar.gz
tar xvzf jdk-7u79-linux-x64.tar.gz
```

- 1.8 下载hadoop安装包并解压
```
cd ~
mkdir hadoop 
wget http://archive.cloudera.com/cdh5/cdh/5/hadoop-2.6.0-cdh5.4.8.tar.gz
tar xvzf hadoop-2.6.0-cdh5.4.8.tar.gz
```

- 1.9 配置环境变量
修改~/.bashrc文件。在文件末尾加入下面配置信息：
```
export JAVA_HOME=/usr/lib/jdk1.7.0_67
export HADOOP_HOME=/home/linshangzhen/hadoop/hadoop-2.6.0-cdh5.4.8
export HADOOP_CONFIG_HOME=$HADOOP_HOME/etc/hadoop
export PATH=$PATH:$HADOOP_HOME/bin
export PATH=$PATH:$HADOOP_HOME/sbin
export PATH=$PATH:$JAVA_HOME/bin
```
使bashrc得修改生效：
```
source ~/.bashrc
```


- 1.10 保存为临时镜像（docker终端）
```
docker ps   //查看容器ID
docker commit [当前容器id] ubuntu:temp
```


#### 2.配置hadoop

 - 2.0 启动master和slave
```
docker run -ti -d -p 50001:22 -h master ubuntu:temp
docker run -ti -d -p 50002:22 -h slave1 ubuntu:temp
```

 - 2.1 修改 /etc/hosts（master，slave）
```
172.17.0.2      master
172.17.0.3      slave
```
>**注：**此处设置hosts只是为了配置方便，并不是集群运行时的配置

 - 2.2 ssh连接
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

- 2.3 hadoop-env.sh配置
```
# The java implementation to use.
export JAVA_HOME=/usr/lib/jdk1.7.0_67
```

- 2.4 core-site.xml配置
```
<configuration>
<property>
  <name>fs.defaultFS</name>
  <value>hdfs://master:9000</value>
</property>
</configuration>
```

- 2.5 hdfs-site.xml配置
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

    <property>
        <name>dfs.datanode.data.dir</name>
        <value>/home/linshangzhen/hadoop/dfs/data</value>
    </property>
</configuration>
```
>**注：**之前要新建文件夹/home/linshangzhen/hadoop/dfs/name[data]

- 2.6 mapred-site.xml配置
```
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```

- 2.7 yarn-site.xml配置
```
<configuration>
  <property>
    <description>The hostname of the RM.</description>
    <name>yarn.resourcemanager.hostname</name>
    <value>master</value>
  </property>  

  <property>
    <name>yarn.nodemanager.local-dirs</name>
    <value>/home/linshangzhen/hadoop/yarn/local</value>
  </property>

  <property>
    <description>the valid service name should only contain a-zA-Z0-9_ and can not start with numbers</description>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
</configuration>
```

- 2.8 将配置文件拷贝到slave节点
```
scp ~/hadoop/hadoop-2.6.0/etc/hadoop/* linshangzhen@slave:~/hadoop/hadoop-2.6.0/etc/hadoop/
```

- 2.9 slaves配置（master）
```
slave1
salve2
salve3
```
>**注：**假设集群中有3台slave，slaves文件可以在集群运行添加节点时修改

- 2.10 格式化 namenode（master）
```
hadoop namenode -format
```

- 2.11 保存镜像（docker终端）
```
docker commit [master的id] ubuntu:master
docker commit [slave的id] ubuntu:slave
```

#### 3.运行

- 3.0 启动容器
```
#### master ####
docker run -ti -d -p 50001:22 -p 9000:9000 -p 9001:9001 -p 8088:8088 -p 50070:50070 -h master ubuntu:master

#### slave1 ####
docker run -ti -d -p 50002:22 -h slave1 ubuntu:slave

#### slave2 ####
docker run -ti -d -p 50003:22 -h slave2 ubuntu:slave

#### slave3 ####
docker run -ti -d -p 50004:22 -h slave3 ubuntu:slave

```

- 3.1 修改/etc/hosts文件
```
172.17.0.2      master
172.17.0.3      slave1
172.17.0.4      slave2
172.17.0.5      slave3
172.17.0.6      slave4
172.17.0.7      slave5
172.17.0.8      slave6
172.17.0.9      slave7
172.17.0.10     slave8
172.17.0.11     slave9
172.17.0.12     slave10
172.17.0.13     slave11
172.17.0.14     slave12
172.17.0.15     slave13
172.17.0.16     slave14
172.17.0.17     slave15
```
>**注：**此处需谨慎，每次开启容器时ip就分配好了且不能修改，``172.17.0.2``为第一个运行的容器分配的IP

- 3.2 启动hdfs（在master节点）
```
sbin/start-dfs.sh
```
- 3.3 启动yarn
```
sbin/start-yarn.sh
```