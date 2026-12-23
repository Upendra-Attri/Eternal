user 1 -> takshap
user 2 -> takshap+1


`Authorization: Hmac username="60b042fa1dcf9253a4cc5bb877da741fd9bb7d11cdb42ffdc9b9c584a8939b37",algorithm="hmac-sha1",headers="x-date",signature="SQXTq1HSPdhEzhoqwFNFO8MN5uA="`

We have 2 identifier there 
API key ( username in the Auth header) and Secret (used for signature with X-Date: Mon, 14 Dec 2026 12:46:14 GMT) :- 

i think the otp and email is attached to the api key and then after making verify they are attaching that email with the api key and api key has a secret attached to itself 





**Testing** : -

1. POST /mgw/events/v1/user/sendOTP (user1) + POST /mgw/events/v1/user/sendOTP (user2) ->  tried (user1email+user2otp) -> HTTP/2 400 Bad Request ("message":"Wrong OTP. 2 attempts left.")
2. POST /mgw/events/v1/user/sendOTP (user1) + POST /mgw/events/v1/user/sendOTP (user2) ->  tried (user1email+user2otp) -> HTTP/2 400 Bad Request ("message":"Wrong OTP. 2 attempts left.")
3. POST /mgw/events/v1/user/sendOTP (user1) + POST /mgw/events/v1/user/sendOTP (user2) ->  tried (user1email+user2otp) -> HTTP/2 400 Bad Request ("message":"Wrong OTP. 2 attempts left.")


**observed behaviour** :- 


After making request with one api key to 2 differnt email bith are working fine with their associated OTP . So there is no OTP Collision between them . It means  no endpoint race condition. 
