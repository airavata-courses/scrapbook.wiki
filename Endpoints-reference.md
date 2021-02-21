#### APIs:

### Create an album

(call image service, port : 8080 )

POST localhost:8080/album?userid=jyoti

_RequestBody:_ 
{
"name":`<abumName>`,
"description": `<desc>`
}

_QueryParam :_ 
"userid" : `<userId>`


### Add image inside existing album

(call googleDriveService PORT: 9090)

POST localhost:9090/image/upload/`<albumGoogleDriveId>`

_Path variable_ :  `<albumGoogleDriveId>`

_QueryParam :_ 
"userid" : `<userId>`
"file": `<attach file>`

### Get all albums in the database

(call imageService PORT: 8080)

Get all albums for given userId

GET localhost:8080/album?userid=jyoti

_QueryParam :_ 
"userid" : `<userId>`

### Get all active albums

GET localhost:8080/all

### Get all Images for a particular album

(call imageService PORT: 8080)

GET localhost:8080/album/`<albumGoogleId>`/image


### Get an image that user can see (download)

(call googleDriveService PORT: 9090)

GET localhost:9090/image/`<imageGoogleId>`


### Update album <name / description>

(call imageService PORT: 8080)

PUT localhost:8080/album/`<albumGoogleId>`/image
_QueryParam :_ 
"userid" : `<userId>`

_RequestBody:_ 
{
"name":`<abumName>`,
"description": `<desc>`
}


### Update image

(call imageService PORT: 8080)

PUT localhost:8080/image/`<imageGoogleId>`/image
_QueryParam :_ 
"userid" : `<userId>`

_RequestBody:_ 
{
"name":`<imageName>`,
}

### Add a Collaborator to Album

(call imageService PORT: 8080)

PUT localhost:8080/album/`<albumGoogleId>`/collaborator/`<collaboratorid>`

_QueryParam :_ 
"userid" : `<userId>`


### Add multiple Collaborators to Album

(call imageService PORT: 8080)

PUT localhost:8080/album/`<albumGoogleId>`/collaborator

_QueryParam :_ 
"userid" : `<userId>`

_RequestBody:_ 
{
"ids":`<collaborator id list>`,
}


### Remove a Collaborator from Album

(call imageService PORT: 8080)

DELETE localhost:8080/album/`<albumGoogleId>`/collaborator/`<collaboratorid>`

_QueryParam :_ 
"userid" : `<userId>`



### Remove multiple Collaborators from Album

(call imageService PORT: 8080)

DELETE localhost:8080/album/`<albumGoogleId>`/collaborator

_QueryParam :_ 
"userid" : `<userId>`

_RequestBody:_ 
{
"ids":`<collaborator id list>`,
}


### Add a Collaborator to Album

(call imageService PORT: 8080)

PUT localhost:8080/album/`<albumGoogleId>`/collaborator/`<collaboratorid>`

_QueryParam :_ 
"userid" : `<userId>`


### Add multiple Collaborators to Album

(call imageService PORT: 8080)

PUT localhost:8080/album/`<albumGoogleId>`/collaborator

_QueryParam :_ 
"userid" : `<userId>`    -> logged in User : used to update modifiedBy field

_RequestBody:_ 
{
"ids":`<collaborator id list>`,
}


### Remove a Collaborator from Album

(call imageService PORT: 8080)

DELETE localhost:8080/album/`<albumGoogleId>`/collaborator/`<collaboratorid>`

_QueryParam :_ 
"userid" : `<userId>`  logged in User : used to update modifiedBy field


### Remove multiple Collaborators from Album

(call imageService PORT: 8080)

DELETE localhost:8080/album/`<albumGoogleId>`/collaborator

_QueryParam :_ 
"userid" : `<userId>`  logged in User : used to update modifiedBy field

_RequestBody:_ 
{
"ids":`<collaborator id list>`,
}


### Delete album

(call imageService PORT: 8080)

DELETE localhost:8080/album/`<albumGoogleId>`

_QueryParam :_ 
"userid" : `<userId>`  logged in User : used to update modifiedBy field


### Delete all albums for logged in user

(call imageService PORT: 8080)

DELETE localhost:8080/album

_QueryParam :_ 
"userid" : `<userId>`  logged in User : used to update modifiedBy field


