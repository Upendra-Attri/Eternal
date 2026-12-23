**False positive**: api_key/secret is not user-bound, it's anonymous till loginViaOTP. Reused same key to login as user2, GUI stayed stale showing user1 while backend writes hit user2. No server bug, just stale UI + key reuse.

**When this could be a real bug**: api_key = main object, email = identifying object, otp = verifying object. If we can set the identifying object (email) to another user's email on our api_key, and the otp only verifies against the api_key (not strictly the email), then our own otp could verify someone else's email attached to our key -> account takeover of the victim email via our own otp.



#### can we Leak someone else api key some how


1. parameter pollution 
2. which http methods alloweds
3.  mass agssinment to check 
4. 