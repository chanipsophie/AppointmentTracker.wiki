# Backend API Doc

This web app is about Appointment tracking, we provide the back-end REST API (Node.js) doc here. Basically, the APIs are for CRUD (Create, Read, Update, Delete). The APIs are listed as below:
## GET /api/v1/appointments?date=YYYYMMDD
### query string: date, val: a specific date with the format of YYYYMMDD (e.g. 20211116). 
###  Note: if not provided, a default query string will be included in the request, which will be the current date. 
###  response
> status code: 200
> body:
> > `{
  "date": YYYYMMDD,
  "appointments": [
    { 
      "id" : 123,
      "title" : "XXXXXXXX",
      "desc" : "XXXXXXXXXXXXXXXXX"
    },
    { 
      "id" : 456,
      "title": "*********",
      "desc" : "*****************"
    }
  ],
}`
## GET /api/v1/appointments/{date}/{id}
* response
> status code: 200
> body
> > ` { 
      "id" : 123,
      "title" : "XXXXXXXX",
      "desc" : "XXXXXXXXXXXXXXXXX"
    }`
## POST /api/v1/appointments?date=YYYYMMDD
* Note: if date is missing, default of current date will be used in the request
* request body
> `{      
    "title": "*********",
    "desc" : "*****************"
  }`
* response
> status code: 200
> body
> > `{   
    "id": 666,   
    "title": "*********",
    "desc" : "*****************"
  }`
## PUT /api/v1/appointments/{date}/{id}
* request body
> ` {      
    "title": "*********",
    "desc" : "*****************"
  }`
* response
> status code: 200
> body
> > `{   
    "id": {id},   
    "title": "*********",
    "desc" : "*****************"
  }`
## DELETE /api/v1/appointments/{date}/{id}
* response
> status code: 200