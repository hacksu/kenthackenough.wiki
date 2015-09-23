#### Add new device registration ID
```javascript
POST /devices
{
  "id": String
}

HTTP/1.1 200 OK
{
  "_id": String,
  "id": String
}
```

#### Remove a device id (if the user unsubscribes)
```javascript
DELETE /devices/:regId

HTTP/1.1 200 OK
{
  "_id": String
}
```