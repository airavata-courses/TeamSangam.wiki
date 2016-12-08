`cd /home/ec2-user`

`wget http://www-eu.apache.org/dist/zookeeper/zookeeper-3.4.9/zookeeper-3.4.9.tar.gz`

`tar -xvf zookeeper-3.4.9.tar.gz`

`mv zookeeper-3.4.9 zookeeper`

`rm -rf zookeeper-3.4.9.tar.gz`

`cd zookeeper`

`cp conf/zoo_sample.cfg conf/zoo.cfg`

`cd /opt`

`sudo mkdir zookeeper`

`cd zookeeper/`

`sudo vi myid` --> set a different number for each server

`cd ~/zookeeper`

`vi conf/zoo.cfg`

Add the below parameters in the file

### dataDir=/opt/zookeeper

### maxClientCnxns=100

### server.1=0.0.0.0:2888:3888 (For the current server)

### server.2=<Private IP of server 2>:2888:3888

### server.3=<Private IP of server 3>:2888:3888

`sudo bin/zkServer.sh start`
 
`sudo bin/zkServer.sh status`

 