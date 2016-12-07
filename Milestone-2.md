# Milestone 2: Security, Testing, and Containerization

## Security

We've used Google OAuth2 and OpenID connect to authenticate users. The user can login either by using google credentials or the application specific credentials.

## Testing 

**Technologies Used:** 
* Unit Testing: JUnit(Java services), Nosetests(Python)
* Capacity Testing: Apache JMeter

Unit test cases are written for each microservice. The load/capacity test results can be found in [Capacity test results](https://github.com/airavata-courses/TeamSangam/wiki/Capacity-Testing-results) page.

## Containerization

**Technologies used**: Docker

We've containerised each microservice using docker and deployed multiple services onto a single EC2 instance. 