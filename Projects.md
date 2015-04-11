**NOT YET IMPLEMENTED**

#### *Add a new project
```javascript
POST /projects
{
  "name": String
}

HTTP/1.1 200 OK
{
  "_id": String,
  "name": String,
  "rating": Number
}
```

#### Get a project by ID
```javascript
GET /projects/:id

HTTP/1.1 200 OK
{
  "_id": String,
  "name": String,
  "rating": Number
}
```

#### Get a list of projects
```javascript
GET /projects

HTTP/1.1 200 OK
{
  "projects": [{
    "_id": String,
    "name": String,
    "rating": Number
  }]
}
```

#### *Update a project by ID
```javascript
PATCH /projects/:id
{
  "name": String
}

HTTP/1.1 200 OK
{
  "_id": String,
  "name": String,
  "rating": Number
}
```

#### *Delete a project by ID
```javascript
DELETE /projects/:id

HTTP/1.1 200 OK
{
  "_id": String
}
```

#### Get a pair of projects to vote on
```javascript
GET /projects/pair

HTTP/1.1 200 OK
{
  "projects": [
    {
      "_id": String,
      "name": String,
      "rating": Number
    },
    {
      "_id": String,
      "name": String,
      "rating": Number
    }
  ]
}
```

#### Choose a winner from a pair
```javascript
PUT /projects/vote
{
  "winner": String,  // the ID of the winner
  "loser": String    // the ID of the loser
}

HTTP/1.1 200 OK
{
  "projects": [
    {
      "_id": String,
      "name": String,
      "rating": Number
    },
    {
      "_id": String,
      "name": String,
      "rating": Number
    }
  ]
}
```