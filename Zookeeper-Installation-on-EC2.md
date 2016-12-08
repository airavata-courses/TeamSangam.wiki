### Installation

`cd /home/ec2-user`

`wget http://www-eu.apache.org/dist/zookeeper/zookeeper-3.4.9/zookeeper-3.4.9.tar.gz`

`tar -xvf zookeeper-3.4.9.tar.gz`

`mv zookeeper-3.4.9 zookeeper`

`rm -rf zookeeper-3.4.9.tar.gz`

### Configuration

`cd zookeeper`

`cp conf/zoo_sample.cfg conf/zoo.cfg`

`cd /opt`

`sudo mkdir zookeeper`

`cd zookeeper/`

`sudo vi myid` --> set a different number for each server

`cd ~/zookeeper`

`vi conf/zoo.cfg`

>&nbsp;&nbsp;&nbsp;Add the below parameters in the file

>&nbsp;&nbsp;&nbsp;dataDir=/opt/zookeeper

>&nbsp;&nbsp;&nbsp;maxClientCnxns=100

>&nbsp;&nbsp;&nbsp;server.1=0.0.0.0:2888:3888 (For the current server)

>&nbsp;&nbsp;&nbsp;server.2=\<Private IP of server 2\>:2888:3888

>&nbsp;&nbsp;&nbsp;server.3=\<Private IP of server 3\>:2888:3888

`sudo bin/zkServer.sh start`
 
`sudo bin/zkServer.sh status`

You should do these steps in at least 3 servers. For one server you will get the status as **_Mode: Leader_** and for the rest you will get **_Mode: follower_**

 