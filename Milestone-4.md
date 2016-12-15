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

## Usage/Job submission:

We've included the following features in UI for users:

1. User should login/signup to access the home page.
2. On the home page the default view offers the form for a new job submission. The user can check already submitted jobs by clicking the 'Submitted Jobs' button.
3. New jobs can be submitted to the Mesos cluster from the 'Create New' tab. Once the user selects the parameters and clicks 'Submit', a new job will be submitted and the user will be taken to a new view where he/she can check the status of the submitted job. The job status indicates the current status of the job running in the Mesos cluster.
4. The job status can be refreshed by clicking the refresh button.
5. All the previously submitted jobs(including the currently running ones) can be accessed by pressing the 'Submitted jobs' button.
6. In this view, clicking on the 'Edit' button loads the parameters of the corresponding job in a submission form. The user can edit the parameters as necessary and can submit the job.
7. The details of a job can be viewed by clicking the 'Details' button of that particular job.
8. The details view can be accessed anytime from the submitted job view.

We also have an admin page:
* to check all the user statistics
* to pull all the request details for a particular user.

**Admin page URL**: [http://ec2-54-193-116-150.us-west-1.compute.amazonaws.com:8080/admin.html](http://ec2-54-193-116-150.us-west-1.compute.amazonaws.com:8080/admin.html)
 