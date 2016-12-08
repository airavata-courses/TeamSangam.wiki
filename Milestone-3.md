# Load Balancing and Fault Tolerance

## Application Architecture:

![Architecture](https://github.com/airavata-courses/TeamSangam/blob/master/Milestone3-architecture.jpg)
## Load balancing and Fault tolerance:


### Technologies used: 

1. Zookeeper
2. Kafka

### Deployment Steps:

**Requirements:** Zookeeper and Kafka installed on EC2 instances.
**Zookeeper Installation**

`wget http://www-eu.apache.org/dist/zookeeper/zookeeper-3.4.9/zookeeper-3.4.9.tar.gz`
 
`tar -xvf zookeeper-3.4.9.tar.gz`

`mv zookeeper-3.4.9 zookeeper`

`rm -rf zookeeper-3.4.9.tar.gz`

`cd zookeeper`

`cp conf/zoo_sample.cfg conf/zoo.cfg`
 
`cd /opt`

`sudo mkdir zookeeper`
 
`cd zookeeper/`

The following steps have to be followed for deploying the application.
* **step-1:** Deploy the milestone3-mongo-replication branch first.
* **step-2:** Deploy the milestone3-login and milestone3-homepage branches.
* **step-3:** Deploy the milestone3-gateway branch
* **step-4:** Deploy the other microservices branches.(milestone3-registry, milestone3-dataingest, milestone3-stormclustering, milestone3-stromdetection, milestone3-forecast) 

### Application URL:
[http://ec2-54-193-113-156.us-west-1.compute.amazonaws.com:8080/login.html](http://ec2-54-193-113-156.us-west-1.compute.amazonaws.com:8080/login.html)

