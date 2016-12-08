# Load Balancing and Fault Tolerance

## Application Logical Architecture:

![Logical Architecture](https://github.com/airavata-courses/TeamSangam/blob/master/Milestone3-architecture.jpg)

## Application Physical Architecture:

![Physical Architecture](https://github.com/airavata-courses/TeamSangam/blob/master/Milestone3-physical%20architecture.jpg)

## Load balancing and Fault tolerance:


### Technologies used: 

1. Zookeeper
2. Kafka

### Deployment Steps:

**Requirements:** Zookeeper and Kafka installed on EC2 instances.

* [Apache Zookeeper Installation & Configuration](https://github.com/airavata-courses/TeamSangam/wiki/Zookeeper-Installation-on-EC2)
* [Apache Kafka Installation & Configuration](https://github.com/airavata-courses/TeamSangam/wiki/Apache-Kafka-Installation-on-EC2)


The following steps have to be followed for deploying the application.
* **step-1:** Deploy the milestone3-mongo-replication branch first.
* **step-2:** Deploy the milestone3-login and milestone3-homepage branches.
* **step-3:** Deploy the milestone3-gateway branch
* **step-4:** Deploy the other microservices branches.(milestone3-registry, milestone3-dataingest, milestone3-stormclustering, milestone3-stromdetection, milestone3-forecast) 

### Application URL:
[http://ec2-54-193-113-156.us-west-1.compute.amazonaws.com:8080/login.html](http://ec2-54-193-113-156.us-west-1.compute.amazonaws.com:8080/login.html)

### Admin URL:
[http://ec2-54-193-113-156.us-west-1.compute.amazonaws.com:8080/admin.html](http://ec2-54-193-113-156.us-west-1.compute.amazonaws.com:8080/admin.html)