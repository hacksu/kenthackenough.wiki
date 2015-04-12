**NOT YET IMPLEMENTED**

#### Number of people registered each month
```javascript
GET /stats/registrations

HTTP/1.1 200 OK
{
  "months": [
    {
      "name": String,  // the name of the month
      "count": Number  // the number of registrations in that month
    }
  ]
}
```

#### Get the t-shirt size distribution
```javascript
GET /stats/shirts

HTTP/1.1 200 OK
{
  "small": Number,
  "medium": Number,
  "large": Number,
  "xlarge": Number 
}
```