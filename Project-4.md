## Load Testing Results

### Test 1: 3 service replicas

We have used **3** service replicas for Test 1 and varied the number of requests per second.

#### Number of users: 10000

##### User Interface

Services Used:
- UI 

Graph

![ui load test](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/ui%20-%203%20rep/ui-10000.png)

Summary
![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/ui%20-%203%20rep/ui-10000-summary.png)

##### Login
Services Used:
- Gateway
- User
- Session
- Auth 

Graph

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/login%20-%203%20rep/login-10000-summary.png)

Summary

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/login%20-%203%20rep/login-10000.png)


##### Get Albums

Services Used
- Gateway
- Session 
- Image
- Google Drive

Graph

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%203%20rep/album_10000-graph.png)

Summary

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%203%20rep/album_10000-summary.png)

##### Get Images
> Services Used
> plot here
> after killing the image pods


#### Spike Test

##### User Interface
- Max Users: 
- Max Throughput: 
- Fault Rate: 

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/ui%20-%203%20rep/ui-10000-fault-summary.png)

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/ui%20-%203%20rep/ui-10000-fault.png)

##### Login
- Max Users: 
- Max Throughput: 
- Fault Rate: 

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/login%20-%203%20rep/login-10000-fault-summary.png)

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/login%20-%203%20rep/login-10000-fault.png)

##### Get Albums
- Max Users: 
- Max Throughput: 
- Fault Rate: 

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%203%20rep/album_10000-fault-summary.png)

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%203%20rep/album_10000-fault.png)



##### Get Images
- Max Users: 
- Max Throughput: 
- Fault Rate: 
> plot



