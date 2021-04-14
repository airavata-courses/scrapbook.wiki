## Load Testing Results

### Test 1: 3 service replicas

We have used **3** service replicas for Test 1 and varied the number of requests per second.

#### Number of users: 10000

##### User Interface

Services Used:
- UI 

Graph

![ui load test](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/ui%20-%203%20rep/loadtesting/ui-10000.png)

Summary
![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/ui%20-%203%20rep/loadtesting/ui-10000-summary.png)

##### Login
Services Used:
- Gateway
- User
- Session
- Auth 

Graph

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/login%20-%203%20rep/loadtesting/login-10000-summary.png)

Summary

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/login%20-%203%20rep/loadtesting/login-10000.png)


##### Get Albums

Services Used
- Gateway
- Session 
- Image
- Google Drive

Graph

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%203%20rep/loadtesting/album_10000-graph.png)

Summary

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%203%20rep/loadtesting/album_10000-summary.png)

##### Get Images

Services Used
- Gateway
- Session 
- Image


Graph

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/images%20-%203%20rep/loadtesting/images_10000-graph.png)

Summary

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/images%20-%203%20rep/loadtesting/images_10000-summary.png)


#### Fault Tolerance Test

##### User Interface

Users, throughput and error rate: 

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/ui%20-%203%20rep/loadtesting/ui-10000-fault-summary.png)

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/ui%20-%203%20rep/loadtesting/ui-10000-fault.png)

##### Login

Users, throughput and error rate: 

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/login%20-%203%20rep/loadtesting/login-10000-fault-summary.png)

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/login%20-%203%20rep/loadtesting/login-10000-fault.png)

##### Get Albums

Users, throughput and error rate: 

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%203%20rep/loadtesting/album_10000-fault-summary.png)

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%203%20rep/loadtesting/album_10000-fault.png)



##### Get Images

Users, throughput and error rate: 

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/images%20-%203%20rep/loadtesting/images_10000_fault-summary.png)

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/images%20-%203%20rep/loadtesting/images_10000_fault-graph.png)


### Test 2: 5 service replicas

We have used **5** service replicas for Test 2 and varied the number of requests per second.

#### Number of users: 10000

##### User Interface

Services Used:
- UI 

Graph

![ui load test]()

Summary
![]()

##### Login
Services Used:
- Gateway
- User
- Session
- Auth 

Graph

![]()

Summary

![]()


##### Get Albums

Services Used
- Gateway
- Session 
- Image
- Google Drive

Graph

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%205%20rep/loadtesting/album_10000-graph.png)

Summary

![]()

##### Get Images

Services Used
- Gateway
- Session 
- Image


Graph

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/images%20-%205%20rep/loadtesting/images_10000-graph.png)

Summary

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/images%20-%205%20rep/loadtesting/images_10000-summary.png)

#### Fault Tolerance Test
##### Get Images


Graph
![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/images%20-%205%20rep/loadtesting/images_10000_fault-graph.png)
Summary

![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/images%20-%205%20rep/iloadtesting/mages_10000-summary.png)
##### Get Albums

Graph
![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%205%20rep/loadtesting/album_10000-fault.png)
Summary
![](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/album%20-%205%20rep/loadtesting/album_10000-fault-summary.png)
#### Spike Test

##### User Interface

Users, throughput and error rate: 

![]()

![]()

##### Login

Users, throughput and error rate: 

![]()

![]()

##### Get Albums

Users, throughput and error rate: 

![]()

![]()



##### Get Images

Users, throughput and error rate: 

![]()

![]()



