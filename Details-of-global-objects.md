# jsrequest

jsrequest object have many method for user to hook to request before it will be send.

### bodyToString() - return a string of request's body
Request:
```
POST / HTTP/1.1
Host: localhost:3000
User-Agent: test
Accept: */*
Accept-Language: vi-VN,vi;q=0.8,en-US;q=0.5,en;q=0.3
Accept-Encoding: gzip, deflate, br
Content-Type: application/json
Content-Length: 7

{"a":1}
```
method will return 
```
{"a":1}
```
