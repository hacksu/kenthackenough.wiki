#### *Add a new event
```javascript
POST /events
Auth -> admin, staff
{
  "name": String,
  "start": Date,
  "end": Date,
  "group": String,
  "notify": Boolean
}

HTTP/1.1 200 OK
{
  "_id": String,
  "name": String,
  "start": Date,
  "end": Date,
  "group": String,
  "notify": Boolean
}
```

#### Get an event by ID
```javascript
GET /events/:id

HTTP/1.1 200 OK
{
  "_id": String,
  "name": String,
  "start": Date,
  "end": Date,
  "group": String,
  "notify": Boolean
}
```

#### Get a list of events
```javascript
GET /events

HTTP/1.1 200 OK
{
  "events": [{
    "_id": String,
    "name": String,
    "start": Date,
    "end": Date,
    "group": String,
    "notify": Boolean
  }]
}
```

#### *Update an event
```javascript
PUT /events/:id
Auth -> admin, staff
{
  "name": String,
  "start": Date,
  "end": Date,
  "group": String,
  "notify": Boolean
}

HTTP/1.1 200 OK
{
    "_id": String,
    "name": String,
    "start": Date,
    "end": Date,
    "group": String,
    "notify": Boolean
}
```

#### *Partially update an event
```javascript
PATCH /events/:id
Auth -> admin, staff
{ // all fields optional
  "name": String,
  "start": Date,
  "end": Date,
  "group": String,
  "notify": Boolean
}

HTTP/1.1 200 OK
{
  "_id": String,
  "name": String,
  "start": Date,
  "end": Date,
  "group": String,
  "notify": Boolean
}
```

#### *Delete an event
```javascript
DELETE /events/:id
Auth -> admin, staff

HTTP/1.1 200 OK
{
  "_id": String
}
```