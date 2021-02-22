## Deliverables

1. [Readme](https://github.com/airavata-courses/scrapbook/blob/develop/README.md): The readme file has been updated with commands for all services 
2. [UI](https://github.com/airavata-courses/scrapbook/wiki/Frontend): For the UI we have built it using Angular with Bootstrap and Material Design. 
3. We have implemented following microservices :
    - [scrapbook-auth-service](https://github.com/airavata-courses/scrapbook/wiki/Authentication-Service): Built using Flask and Python, this service validates the token by using the google api.
    - [scrapbook-gateway-service] (https://github.com/airavata-courses/scrapbook/wiki/Gateway-Service): This acts as a sole connector and aggregator of all the requests coming from the client, that are passed to the microservices, whose response is returned to the client through the gateway.  
    - [scrapbook-googledrive-service](https://github.com/airavata-courses/scrapbook/wiki/Google-Drive-Microservice) : This service is responsible for communicating with google drive. All images are being stored in google drive.
    - [scrapbook-image-service](https://github.com/airavata-courses/scrapbook/wiki/Image-Microservice) : This service is responsibe for atoring album and image information in MongoDB and communicating with google drive service. All images are being stored in google drive.
    - [scrapbook-session-service](https://github.com/airavata-courses/scrapbook/wiki/Session-Microservice): This service is built using Nodejs. The database of choice is a fast, in-memory store called Redis.
    - [scrapbook-user-service](https://github.com/airavata-courses/scrapbook/wiki/User-Service): The user service is built using Node and MongoDB that stores and retrieves the users.
4. [PR Reviews](https://github.com/airavata-courses/scrapbook/pulls?q=is%3Apr+is%3Aclosed): It links to the closed PR reviews. 

