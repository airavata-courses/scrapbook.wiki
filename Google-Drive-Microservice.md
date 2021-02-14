## Google Drive Service

This microservice is responsible for interacting with Google Drive. It exposes APIs for upload/download images, create album.

Technologies used:
- **Framework**: SpringBoot
- **Language**: Java (15)
- **Database**: Google Drive APIs for storing image
- **Dev server**: `http://localhost:9090`

## APIs

# APIs related to Album

|Method|URL|Description|Request Body|Request param|Response Status|Response Body|
| ------------- | ------------- |---------------|----------|--------|-------|----|
| POST| album/{name}|-|key: user, value as userId| Create an album on google drive with given name <Path vaiable>| 201: if album is created else 500 | Object Album|




# APIs related to Image

|Method|URL|Description|Response Status|Request Body|Response Body|
| ------------- | ------------- |---------------|----------|--------|-------|