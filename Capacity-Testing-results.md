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
| HTTP Request  | 9987          | 76541    | 288  | 110720 | 21115.8   | 0.33%   | 11         | 8.99   | 838.2     |
| TOTAL         | 9987          | 76541    | 288  | 110720 | 21115.8   | 0.33%   | 11         | 8.99   | 838.2     |
| zebra stripes | are neat      |    $1 |

![Summary](https://cloud.githubusercontent.com/assets/15989075/19635331/71f08fde-998f-11e6-9e97-22bae227f2ec.png)

