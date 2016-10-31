The load/capacity testing results for all the microservices are shown below:

**API Gateway:**

We've tested the gateway service with
* no. of threads(users): 1000
* Ramp-up period: 100
* Loop count: 10

So overall 1000 requests were sent to the gateway service with a ramp-up period of 100 seconds and this is repeated 10 times.

The load testing results are as follows:

**Summary Report:**

| Label         | #Samples      | Average  | Min  | Max    | Std.Dev.  | Error%  | Throughput | KB/sec | Avg.Bytes |
| ------------- |:-------------:| --------:| ----:| ------:| ---------:| -------:| ----------:| ------:| ---------:|
| HTTP Request  | 9987          | 76541    | 288  | 110720 | 21115.8   | 0.33%   | 11/sec     | 8.99   | 838.2     |
| TOTAL         | 9987          | 76541    | 288  | 110720 | 21115.8   | 0.33%   | 11/sec     | 8.99   | 838.2     |

![Summary](https://cloud.githubusercontent.com/assets/15989075/19635331/71f08fde-998f-11e6-9e97-22bae227f2ec.png)


from the above table, we can observe 
* minimum response time taken by the sample: 288 ms
* maximum response time taken by the sample: 110720 ms 
* throughput: 11 requests/sec

**The response time graph for the above test is shown below:**

![Response time graph](https://cloud.githubusercontent.com/assets/15989075/19635312/5822b55a-998f-11e6-8afb-611499d1f607.png)

From the above graph we can observe:
* average response time is: 76541 ms


**Results tree of the above load test:**

![Results tree](https://cloud.githubusercontent.com/assets/15989075/19635287/2e3e198c-998f-11e6-8c6b-3f246337e90a.png)

* The first sample which failed to get a response: 4751

After this sample, the API gateway was not able to serve requests for a brief amount of time. 





