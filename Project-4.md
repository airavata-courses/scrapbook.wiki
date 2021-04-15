All the images and jmx files can be found here - https://github.com/airavata-courses/scrapbook/tree/jmeter/assets/jmeter_tests

Through load, fault tolerance and spike testing, we could qualitatively define our system limits and behavior towards a large number of users. Below are a few pointers that sum up our testing.

## Testing Results

* [Load Testing](https://github.com/airavata-courses/scrapbook/wiki/Load-Testing)
   * [Landing Page](https://github.com/airavata-courses/scrapbook/wiki/Load-Testing-results-for-Landing-Page)
   * [Login](https://github.com/airavata-courses/scrapbook/wiki/Login)
   * [Get Albums](https://github.com/airavata-courses/scrapbook/wiki/Get-Albums)
   * [Get Images](https://github.com/airavata-courses/scrapbook/wiki/Get-Images)

* [Fault Tolerance Testing](https://github.com/airavata-courses/scrapbook/wiki/Fault-Tolerance-Testing)
   * [Landing Page](https://github.com/airavata-courses/scrapbook/wiki/Fault-Tolerance-Testing-results-for-Landing-Page)
   * [Login](https://github.com/airavata-courses/scrapbook/wiki/Fault-Tolerance-Testing-results-for-Login)
   * [Get Albums](https://github.com/airavata-courses/scrapbook/wiki/Fault-Tolerance-Testing-results-for-Get-Albums)
   * [Get Images](https://github.com/airavata-courses/scrapbook/wiki/Fault-Tolerance-Testing-results-for-Get-Images)

* [Spike Testing](https://github.com/airavata-courses/scrapbook/wiki/Spike-Testing)
   * [Landing Page](https://github.com/airavata-courses/scrapbook/wiki/LandingPage)
   * [Login](https://github.com/airavata-courses/scrapbook/wiki/Login-API)
   * [Get Albums](https://github.com/airavata-courses/scrapbook/wiki/GetAlbums)
   * [Get Images](https://github.com/airavata-courses/scrapbook/wiki/GetImages)

## Summary

### Updated Architecture

We had to make a few tweaks to our architecture and then redeploy. Previously, we were using free tier of 2 cloud services namely,
- redis cloud
- mongo atlas

to handle our persistent storage. These cloud services have various restrictions that hindered our system's capabilities. For example, the throughput and error rates for logging in was about 10req/s and 90% respectively due to the fact that redis cloud rate limits requests. Redis cloud only allows 30 requests per second which is why the cloud would throw an error, bringing down the login. 

We solved this by spinning up a VM on Jetstream for Redis as well as MongoDB. So essentially, our full application is not on Jetstream apart from the ones that use the Google API. This significantly improved the throughput and reduced the error rate. This is our updated architecture diagram:

![update architecture diagram](https://user-images.githubusercontent.com/22999894/114771923-2a1b5e00-9d3b-11eb-9973-b539adc96450.png)

### Better performance for more replicas

Through the load tests, we observed the performance (throughput) was much better when testing with services with 5 replicas than that with 3. Having that said, for all the tested functions we had an average of 50+ requests per second for 3 and 5 replicas. Below are a few graphs that compare the stress test for 3 and 5 replicas by comparing the throughput and error rates.

![results - load test](https://raw.githubusercontent.com/airavata-courses/scrapbook/jmeter/assets/jmeter_tests/load-test.png)


### Effect of fault tolerance testing

Through the testing, we feel that our system is fairly fault tolerant. We manually killed instances on our Kubernetes cluster to test out how our system reacts to failed pods. The errors spike for a brief moment (a few second) spiked but Kubernetes was able pull up new instances immediately. 

![](https://raw.githubusercontent.com/airavata-courses/scrapbook/jmeter/assets/jmeter_tests/fault-results.png)
