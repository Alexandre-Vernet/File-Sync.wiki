Welcome to the File-Sync documentation !

# API
## Routes list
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



## Middleware
* checkFileSize : Use to restrict uploaded file size
* ifFileExists : Verify that file doesn't exist before uploading
* calculateTotalUserFilesSize : Restrict total storage per users (max 5GB)


URI '/files' and '/notifications' are protected with a JWT middleware.