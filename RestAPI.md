# REST API Documentation

## 1. Creating Report

### URL
``
http://localhost:8080/railage/reports
``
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

## 2.  Retrieving Report

### URL
``
http://railagesite:8080/railage/report/{REPORT_ID}
``

REPORT_ID - id of report which returned as last part of data URL in response for POST request.

### GET Request Example

``
GET http://railagesite:8080/railage/report/{REPORT_ID}
``

### Positive Response Example

``
{"responseForCommand":"getReport","message":"found report","data":{"id":105,"fromDate":"2016-01-01","toDate":"2016-01-10","soldTickets":5,"totalProfit":2500}}
``

### Nevative Response Example
``
{"responseForCommand":"getReport","message":"Report not found","data":null}
``
