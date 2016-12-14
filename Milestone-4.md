# Asynchronous Services and Experiment Catalogs

**Background**: Many steps in real science gateways require significant processing that is not directly done by the microservice. The microservice instead submits this work to an external computing cluster, which may be a resource that is shared with other users. This job may take many hours to complete and will go through a number of state changes that need to be tracked.  It is also desirable to allow users to track the progress of their jobs, to cancel them, and to resubmit variants of an earlier job.

## Objective:

In this milestone, we are submitting the user requests to Mesos cluster from runforecast microservice. The jobs on the Mesos cluster are being tracked and the statuses are displayed on the UI for the user. Here we are submitting the jobs to Aurora scheduler which in turn runs jobs on Mesos cluster. We are also providing options for the user to check the status of his submitted jobs and modify his completed jobs and resubmit them.

## Deployment steps:

1. Deploy the mongo-replication branch 
2. Deploy the login branch and then homepage branch
3. Deploy the gateway branch
4. Deploy all the other microservices branches(registry,dataingest,stormclustering,stromdetection,forecast)

**Application URL**: [http://ec2-54-193-116-150.us-west-1.compute.amazonaws.com:8080/login.html](http://ec2-54-193-116-150.us-west-1.compute.amazonaws.com:8080/login.html)

## UI features:

We've included the following features in UI for users to:

1. Check the status of all the submitted requests

2. Resubmit the completed requests with some modifications

We also have an admin page:
* to check all the user statistics
* to pull all the request details for a particular user.

Admin page URL: [http://ec2-54-193-116-150.us-west-1.compute.amazonaws.com:8080/admin.html](http://ec2-54-193-116-150.us-west-1.compute.amazonaws.com:8080/admin.html)
 