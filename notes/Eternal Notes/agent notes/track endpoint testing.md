# POST /mgw/events/v1/track — testing notes

Baseline: `{"device_id":"x"}` -> 200, creates record, returns fresh `api_key` (64 hex), `secret` (32 hex), `_id`, reflects `device_id`. Every call creates a new record (same device_id returns new key each time -> no lookup/upsert by device_id).

- JSON injection in device_id (`"`, `\u0022`, `\n`): input reflected JSON-escaped (`\"`), no breakout. Tried to inject extra JSON fields / break response -> failed.
- Malformed JSON / form-urlencoded body: 502 Bad Gateway generic. Tried error-based info leak -> nothing.
- Duplicate key HPP (`{"device_id":"first","device_id":"second"}`): last wins -> `"second"`. Tried gateway/backend parser mismatch -> no mismatch.
- Bracket/query HPP (`device_id[]=`, `?device_id=`): ignored, body only. No effect.
- Mass assignment (`api_key`, `secret`, `is_active:false`, `_id`, `user_id`, `email`, `acl_role_id`, nested `user`, `id`): all ignored; server-generated values returned, `is_active:true`, new `_id`. Tried to override record / bind key to victim -> failed.
- `_id` overwrite with existing track `_id` / `{"$oid":...}`: ignored, new `_id` created. Tried to overwrite existing track doc and read/rotate someone's key -> failed.
- NoSQL operators in device_id (`$ne`,`$exists`,`$regex`,`$gt`, `{}`): all 500 "Something went wrong" (even `{}` -> likely cast error, not operator injection). Tried to match another record and get its key/secret -> failed.
- `__proto__` / `constructor.prototype` pollution: 200, no visible change, later requests unaffected. Tried global pollution -> failed.
- SSTI payloads (`{{7*7}}`, `${7*7}`, `<%= %>`, `#{}`): 403 Akamai WAF before app. No eval observed.
- Other methods: GET 404, DELETE 501, OPTIONS 200. No alternative read path found.
- Missing device_id: 401 "Need device id to track". Empty string `""` accepted, creates record (low value).
- Result: could not leak or influence another user's api_key/secret via /track.
