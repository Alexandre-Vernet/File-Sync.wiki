Welcome to the File-Sync documentation !

# API
The API is developped with Node.JS and express listening on port 3000 in local environment.
The public folder contain the build of the front-end and is render on the route '/'.

## Routes list
The router has the suffix '/api' for each routes.
```
POST     C:\files
PUT      C:\files\:uid\:fileId
DELETE   C:\files\:uid\:fileId
POST     C:\files\deleteAll
POST     C:\users
GET      C:\users\:uid
POST     C:\users\verify-email
PUT      C:\users\:uid
DELETE   C:\users\:uid
POST     C:\notifications
```

## Routes
### File
'/files'
- POST '/' : Create a file in database
- PUT '/:uid/:fileId' : Update a file (name, type, date, size or url)
- DELETE '/:uid/:fileId' : Delete a file from database
- POST '/deleteAll' : Delete all files for a user

### Notification
'/notifications'
- POST '/' : Upload notifications endpoint to send notifications to user

### User
'/users'
- POST '/' : Create a user in database
- GET '/:uid' : Sign-in 
- POST '/verify-email' : Send an email to user to verify his email
- PUT '/:uid/' : Update a user (name, email, password)
- DELETE '/:uid' : Delete a user from database



## Middlewares
### Files
* **checkFileSize** : Use to restrict uploaded file size
* **ifFileExists** : Verify that file doesn't exist before uploading
* **calculateTotalUserFilesSize** : Restrict total storage per users (max 5GB)

### Users
* **checkUserFormat** : After register, verify format to displayName, email and password.
* **sendCustomVerificationEmail** : If `checkUserFormat` is ok, the back-end sent an email to the user to verify his identity.

## JWT
* This app use JWT token to authenticate users. This token is sent on all routes `/files` and `/notification` and for edit or delete user. The JWT token is sent via header 'Authorization' with this form `Bearer [token]`. In the middleware, the token is extract from this string and is verify to firebase. At this step, 2 possibilities : 

> Token is valid : we continue the request and access to the next route

> Token is invalid : HTTP 401 is return to the client

## Cronjob
* Every day at 20:00 pm, older files (7 days) are automatically deleted.