


there is a limit of 3 tries on the entering otp  to POST /mgw/events/v1/user/loginViaOTP so i tried single packet in parallel but it does noty working 


why not work: 

the backend block the mechanism while it processing another otp and respond with this 

```
HTTP/2 400 Bad Request
Content-Type: application/json
Content-Length: 95
Access-Control-Allow-Credentials: true
Access-Control-Allow-Origin: https://publish.district.in
Vary: Origin
X-Amzn-Trace-Id: Root=1-6b1ff281-654143344ba0aa514c6f6695
Expires: Mon, 14 Dec 2026 13:43:29 GMT
Cache-Control: max-age=0, no-cache, no-store
Pragma: no-cache
Date: Mon, 14 Dec 2026 13:43:29 GMT
Server-Timing: cdn-cache; desc=MISS
Server-Timing: edge; dur=299
Server-Timing: origin; dur=9
Alt-Svc: h3=":443"; ma=93600
Server-Timing: ak_p; desc="1797255809628_389084542_1495803442_31029_8906_13_0_15";dur=1

{"result":"error","message":"Another validation is in progress. Please try again in a moment."}
```