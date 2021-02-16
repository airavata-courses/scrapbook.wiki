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

