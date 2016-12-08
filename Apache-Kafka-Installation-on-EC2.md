### Requirements
* Zookeeper Installed, Configured, Up & Running
* Make Sure Swap space is at least 4gb

### Installation
`wget http://www-us.apache.org/dist/kafka/0.10.1.0/kafka_2.11-0.10.1.0.tgz`

`tar -xzf kafka_2.11-0.10.1.0.tgz`

`mv kafka_2.11-0.10.1.0 kafka`

`rm -rf kafka_2.11-0.10.1.0.tgz`

### Configuration

`cd kafka`

`vi config/server.properties`

> &nbsp; &nbsp; &nbsp;Edit the following server properties.

> &nbsp; &nbsp; &nbsp;broker.id=\<Unique Id number for each server\>

> &nbsp; &nbsp; &nbsp;delete.topic.enable=true

> &nbsp; &nbsp; &nbsp;advertised.host.name=\<Public IP of the Server\>

> &nbsp; &nbsp; &nbsp;advertised.port=9092

> &nbsp; &nbsp; &nbsp;request.timeout.ms=100000

> &nbsp; &nbsp; &nbsp;group.max.session.timeout.ms=400000

> &nbsp; &nbsp; &nbsp;log.dirs=/opt/kafka-logs

> &nbsp; &nbsp; &nbsp;num.partitions=2

> &nbsp; &nbsp; &nbsp;default.replication.factor=3

> &nbsp; &nbsp; &nbsp;log.retention.minutes=60

> &nbsp; &nbsp; &nbsp;zookeeper.connect=\<private IP of server 1\>:2181,\<private IP of server 2\>:2181,\<private IP of server 3\>:2181

 
