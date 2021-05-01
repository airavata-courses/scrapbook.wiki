## Cloud Native Compliant System

For this project, we scaled the infrastructure to handle user requests even if the IU VMs were down. We did this by deploying our application on the TACC cloud, and then used a sidecar mechanism to re-route the requests to the TACC servers in the event that the IU cloud was down. **HAProxy**, that handles the re-routing, is hosted on a VM in the IU cloud and therefore, we have made an assumption here that this VM never goes down. This also enables us to do blue-green deployment between IU and TACC clouds.

### Infrastructure

This is an overview of the infrastructure

![infra](https://github.com/airavata-courses/scrapbook/blob/assets/assets/infra.png)

### Explored Options

#### Linkerd & Istio:

We wanted to try both the popular options for service meshes. So since we already had two environments, we thought it would be a good experiment to set up Linkerd on prod and Istio on staging. 

The main takeaways that we were able to observe were:-

- Advantages:
   - Both of the service mesh tools provide good tools for monitoring - Grafana and other Dashboards
   - Having tools like Prometheus built in, which complement the provided dashboards.
   - Resiliency 
   - Service Level Traffic Control
- Disadvantages:
   - Additional level of complexity
   - Difficulty in debugging
   - Istio - difficult to set up

Although Istio had a more exhaustive feature set, we decided to go with Linkerd cause we felt it was more beginner-friendly.

To access the live dashboards as well as the Linkerd UI, you can visit HTTP://dashboard.scrapbook.rocks UserID and Password to login is mentioned in the submission document.

![Linkerd UI](https://raw.githubusercontent.com/airavata-courses/scrapbook/assets/assets/linkerd_ui.png)

![grafana](https://raw.githubusercontent.com/airavata-courses/scrapbook/assets/assets/grafana_sb-ui.png)

We are doing Blue-Green deployments on two levels:- 

- Website/Cluster level using HaProxy (explained below)
- Using Linkerd on service level. For this, we use a ```TrafficSplit``` spec.

First, we made sure Linkerd is running on both the IU prod and TACC prod.

Created a new deployment named ```sb-session-v2```, with labels: app: ```sb-session```, version: ```v2```

```
    kind: TrafficSplit
    metadata:
      name: blue-green-session
    spec:
      service: sb-session
      backends:
      - service: sb-session-v2
        weight: 100
      - service: sb-session-v1
        weight: 900
```

Here in the above example, we are traffic splitting 10% to the new v2 version of the session service and 90% of the traffic is still routed to the v1 version.

These metrics can then be monitored in Grafana and then the user would get to decide if he/she wants to route all the traffic to that particular service. In that case: 

```
kind: TrafficSplit
metadata:
  name: sb-session
spec:
  service: sb-session
  backends:
  - service: sb-session-v2
    weight: 1
```

In the case that the user wants to roll back using the below ```TrafficSplit``` spec:

```
kind: TrafficSplit
metadata:
  name: sb-session
spec:
  service: sb-session
  backends:
  - service: sb-session-v1
    weight: 1
```


### HAProxy

We also decided to have an external load balancer, which would increase the security and stability of our system. We decided to go with HaProxy as it is a widely used open-source ELB server. Using this, as mentioned above, we can do blue-green deployments on cluster level traffic. 
It has nice options to configure:

- Active-Passive: where requests are routed TACC server if and only if IU is down.
- Round Robin: it is split 50-50 to have a balanced load.
- Blue Only: all requests are routed to the IU cluster.
- Green Only: all requests are routed to the TACC cluster.

Scripts are all located in the ```haproxy``` branch. Using this we can adjust the traffic setting from our IU prod. The haproxy server SSH keys have been added to the IU prod VM. 
This script ssh's into the haproxy VM, copies the new config file and restarts the haproxy server. 

### Testing

To test the application, we set all the services' replicas to 0 using [this](https://github.com/airavata-courses/scrapbook/blob/main/scale.sh) script that we created. This would simulate a scenario where the IU servers were down. We then ran a few JMeter tests to see how our system was performing.

Landing page
![Landing page graph](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/tacc/ui%20-%203%20rep/ui-10000.png)
![Landing page summary](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/tacc/ui%20-%203%20rep/ui-10000-summary.png)

Login
![Login graph](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/tacc/login%20-%203%20rep/graph.png)
![Login summary](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/tacc/login%20-%203%20rep/summary.png)

Albums
![Getalbums](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/tacc/albums/getalbums-graph.png)
![Getalbums summary](https://github.com/airavata-courses/scrapbook/blob/jmeter/assets/jmeter_tests/tacc/albums/getalbums-summary.png)