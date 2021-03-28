### Improvements

Below are the updates to the application from Milestone 2:

1. Added metadata extractor service to extract metadata from an image and store them in a database.
2. Integrated kafka between the google drive service and the metadata service to establish a producer-consumer, asynchronous communication medium between the 2 services. 
3. Implemented a custom sign in and sign up feature for authentication due to the lack of a domain name. Google OAuth only accepts top-level domain names.
4. Revamped the session service to also store the user's history and keep track of their actions on the website. These actions can be seen on the UI.
5. Added the ability for the user to see their shared albums on the UI.
6. Switched to MongoAtlas and Redis Cloud for persistent storages.
7. Changed and improved the git workflow. Each service now has its own dev and main branch. The CI/CD are linked to these branches to deploy on the production or staging environments.
8. Updated the overall architecture of the system to incorporate Kubernetes, Jenkins, and Jetstream.

#### Updated Workflow

We updated our github workflow to have separate main and dev branches for each service. A push to any of these branches triggers a build on our Jenkins where the the docker image is built after running unit tests and then the updated image is pushed to Docker Hub. Jenkins also deploys the kubernetes configuration on the master node of the Kubernetes cluster. Kubernetes uses the updated image from docker hub to create its pod.

![Updated Workflow](https://github.com/airavata-courses/scrapbook/blob/main/assets/updated-workflow.png)

#### Updated Architecture

The main changes to the architecture includes the addition of internal and external ports, Kubernetes and deployment on a cloud (jetstream). We have also used MongoAtlas and Redis for persistent storages.

![Updated Architecture](https://github.com/airavata-courses/scrapbook/blob/main/assets/updated-architecture.png)


### Containerizing Micro-services

All the micro-services have been containerized using Docker. These images are then uploaded to Docker Hub. Below are the links to the service's docker hub images

- [Auth Service](https://hub.docker.com/repository/docker/hrishikeshpaul/scrapbook-auth-service)
- [Google Drive Service](https://hub.docker.com/repository/docker/hrishikeshpaul/scrapbook-googledrive-service)
- [Image Service](https://hub.docker.com/repository/docker/hrishikeshpaul/scrapbook-image-service)
- [Metadata Service](https://hub.docker.com/repository/docker/hrishikeshpaul/scrapbook-metadata-service)
- [Metadata S](https://hub.docker.com/repository/docker/hrishikeshpaul/scrapbook-session-service)
- [Gateway](https://hub.docker.com/repository/docker/hrishikeshpaul/scrapbook-gateway-service)
- [User Service](https://hub.docker.com/repository/docker/hrishikeshpaul/scrapbook-user-service)
- [UI](https://hub.docker.com/repository/docker/hrishikeshpaul/scrapbook-ui)


### Establishing CI/CD

We have used Jenkins for our CI/CD that is deployed on a VM on jetstream.  We have also set up a github webhook to automatically trigger builds when a push is made to specific branches. Each micro-service has its own Jenkinsfile. Below are the steps in our jenkins pipeline,

1. **Clone repository** - getting the repository from github
2. **Prepare repository** - due to our folder structure (with the files being in a sub-directory), we need to process the folders in order to access the files.
3. **Build repository** - installing the dependencies using `npm`, `mvn` or `pip`.
4. **Test repository** - running the unit tests for the services
5. **Building image** - building the docker image using the Dockerfile
6. **Pushing image** - pushing the built image to Docker Hub
7. **Deleting local image** - cleaning up the local image so that dangling images do not consume space
8. **Deploy on kubernetes** - ssh'ing in the kubernetes master node and applying the deployment/service config files to create a pod/service. 

![Jenkins workflow](https://github.com/airavata-courses/scrapbook/blob/main/assets/jenkins-workflow.png)

- Link: http://149.165.171.239:8080/
- Username: scrapbook_admin
- Password: sb_admin_ads

#### Continuous Deployment

For CD we tried using various plugins on Jenkins for Kubernetes but they were all not compatible with the current version of Jenkins. So we used a plugin called [SSH Agent](https://plugins.jenkins.io/ssh-agent/) to first establish a connection between Jenkins and the Kubernetes cluster and then copying over the config YAML via `scp` and then applying the config so that these pods/services can be deployed on the cloud.


### Unit Tests

Each service has 1-2 unit tests that tests whether the service is up and running. We have tried to keep the unit tests simple, yet effective enough to depict an actual deployment scenario. These unit tests can be found in each of the services. The unit tests need to be passes in order for the services to be deployed. 


