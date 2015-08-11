# REST API Documentation

## Creating Report

### POST Request Example

``
{
	"command": "createReport",
	"fromDate": "2016-01-01",
	"toDate": "2016-01-10"
}
``
### Positive Response Example

``
{"responseForCommand":"createReport","message":"created","data":"http://railagesite:8080/railage/report/107"}
``
### Negative Response Example

``
{"responseForCommand":"createReport","message":"Invalid dates syntax","data":null}
``