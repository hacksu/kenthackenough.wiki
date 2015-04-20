**NOT YET IMPLEMENTED**

#### Number of people registered each month
```javascript
GET /stats/registrations
Auth -> admin, staff

HTTP/1.1 200 OK
{
  "months": [{
    "name": String,  // the name of the month
    "count": Number  // the number of registrations in that month
  }]
}
```

#### Get the t-shirt size distribution
```javascript
GET /stats/shirts
Auth -> admin, staff

HTTP/1.1 200 OK
{
  "small": Number,
  "medium": Number,
  "large": Number,
  "xlarge": Number 
}
```

#### Get the distribution of dietary restrictions
```javascript
GET /stats/dietary
Auth -> admin, staff

HTTP/1.1 200 OK
{
  "restrictions": [{
    "name": String,  // the name of a dietary restriction
    "count": Number  // the number of people with that restriction
  }]
}
```

#### Get a gender comparison
```javascript
GET /stats/gender
Auth -> admin, staff

HTTP/1.1 200 OK
{
  "male": Number,
  "female": Number,
  "other": Number
}
```

#### Get a distribution of schools
```javascript
GET /stats/schools
Auth -> admin, staff

HTTP/1.1 200 OK
{
  "schools": [{
    "name": String,
    "count": Number
  }]
}
```