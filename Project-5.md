## Cloud Native Compliant System

For this project, we scaled the infrastructure to handle user requests even if the IU VMs were down. We did this by deploying our application on the TACC cloud, and then used a sidecar mechanism to re-route the requests to the TACC servers in the event that the IU cloud was down. **HAProxy**, that handles the re-routing, is hosted on a VM in the IU cloud therefore, we have made an assumption here that this VM never goes down.

### Infrastructure

This is an overview of the infrastructure

![infra](https://github.com/airavata-courses/scrapbook/blob/assets/assets/infra.png)
