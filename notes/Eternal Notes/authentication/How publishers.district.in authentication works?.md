



**This is written by an ai agent by analysing the javascript files so dont treat everything as a boundry and 100

# District Publisher: HMAC `Authorization` Generation and Exact Auth Flow

Base URLs from `index-BmTbBvTv.js` (production):

- `gateway` = `https://api.edition.in/mgw/events/v1/`
- `editionBaseUrl` = `https://api.edition.in/`

Credential storage (`SavedStateGate-CdDkjWjl.js`, class `bO` / instance `Gc`):

- `localStorage["API_KEY"]`
- `localStorage["SECRET"]`
- `localStorage["SP_GUEST_API_KEY"]` (marker set/removed by `index-CNywobzn.js`)
- `Gc` reads/writes `localStorage` directly; `API_KEY` and `SECRET` are not AES-encrypted.

---

## 1. Exact call order

```text
Request OTP / Resend OTP
  1. POST {gateway}track                         [unsigned]
       -> returns data.api_key + data.secret
       -> saves API_KEY, SECRET, SP_GUEST_API_KEY
  2. POST {gateway}user/sendOTP                  [HMAC signed]
       -> returns data.resendTTL (optional)

Submit OTP
  3. POST {gateway}user/loginViaOTP              [HMAC signed]
       -> returns user + user_id
       -> removes SP_GUEST_API_KEY
       -> keeps the same API_KEY + SECRET
  4. GET  {gateway}permission/getActionsForSelf  [HMAC signed]
       -> returns data.permittedActions[]
       (skipped when deferPermissionFetch is true)

Authenticated use
  5. SDK requests and stats requests             [new x-date + HMAC per request]

Logout / session expiry
  6. POST {gateway}user/logout                   [HMAC signed + API-KEY header]
       -> removes API_KEY + SECRET on success or 401
     Any other axios 401 (outside /login):
       -> removes API_KEY + SECRET and redirects to /login
```

Note: `APIClient` unwraps axios once with `.then(res => res.data)`. The response shapes below are the **JSON body fields** read by the client after that unwrap (the server may include additional fields).

---

## 2. Endpoint-by-endpoint flow

### Step 1 — Get HMAC credentials: `track`

Caller chain: `AuthPanel-D5Nga541.js` -> `OtpInputBoxes-BfC3pRKv.js` (`Y`) -> `authApi-BCH11vcN.js` (`t`) -> `UserAPIClient.trackRequest`.

- **Request:** `POST https://api.edition.in/mgw/events/v1/track`
- **Signing:** None (`getRequest`, not `getSignedRequest`).
- **Body:**

```json
{
  "device_id": "InsiderSelfPubClient"
}
```

- **Response fields read:**

```json
{
  "data": {
    "api_key": "<issued API key>",
    "secret": "<issued HMAC secret>"
  }
}
```

- **Client side effects:**
  1. `UserAPIClient.trackRequest` saves `API_KEY = body.data.api_key` and `SECRET = body.data.secret`, and returns `{ api_key, secret }`.
  2. `OtpInputBoxes.Y` saves `SP_GUEST_API_KEY = api_key`.
  3. Only after `track` succeeds does it call `sendOTP`. Requesting/resending OTP runs this `track` call first and overwrites `API_KEY` / `SECRET`.

### Step 2 — Send OTP: `user/sendOTP`

Caller chain: `OtpInputBoxes.R` -> `authApi` (`g`) -> `UserAPIClient.generateOTP`.

- **Request:** `POST https://api.edition.in/mgw/events/v1/user/sendOTP`
- **Signing:** HMAC signed with current `API_KEY` + `SECRET`.
- **Body (phone):**

```json
{
  "key": "phone_number",
  "value": "<validated phone number>",
  "delivery_channel": "sms"
}
```

`delivery_channel` is the selected phone delivery channel (default `"sms"`).

- **Body (email):**

```json
{
  "key": "email",
  "value": "<trimmed email>"
}
```

- **Resend body:** stored `{ key, value, ... }` contact request, with `delivery_channel` overridden if a channel was selected.
- **Response fields read on success:**

```json
{
  "data": {
    "resendTTL": 30
  }
}
```

`data.resendTTL` is optional; UI falls back to `30` seconds if it is missing or `<= 0`.

- **Error field read:** `error.data.message` (also checked for `resend ... <N> seconds` cooldown text).

### Step 3 — Verify OTP: `user/loginViaOTP`

Caller chain: `AuthPanel.Le` (`H`) -> `loginActions-Xr-si6xP.js` (`y`) -> `authApi` (`l`) -> `UserAPIClient.loginViaOtp`.

- **Request:** `POST https://api.edition.in/mgw/events/v1/user/loginViaOTP`
- **Signing:** HMAC signed with the same `API_KEY` + `SECRET` from Step 1.
- **Body:**

```json
{
  "otp": "<6-digit OTP>",
  "key": "phone_number | email",
  "value": "<same phone/email value used for sendOTP>",
  "source": "publisher"
}
```

- **Response fields read:**

```json
{
  "user_id": "<user id>",
  "user": {
    "email": "<email>",
    "first_name": "<first name>",
    "last_name": "<last name>",
    "phone_number": "<phone number>"
  }
}
```

- **Returned to caller:**

```js
{
  user: {
    email: body.user.email ? body.user.email.trim() : "",
    first_name: body.user.first_name,
    last_name: body.user.last_name,
    phone_number: body.user.phone_number ? body.user.phone_number : "",
    _id: body.user_id,
  },
}
```

- **Client side effects:**
  - `loginViaOtp` does **not** write new `API_KEY` / `SECRET` values.
  - On success, `loginActions` deletes `SP_GUEST_API_KEY`.
  - `index-CNywobzn.js` (`I`) now treats the session as logged in because `API_KEY` exists and `API_KEY !== SP_GUEST_API_KEY` (`null` after removal).
  - Unless `deferPermissionFetch` is `true`, `loginActions` next calls `getUserPermission`.

### Step 4 — Fetch permissions: `permission/getActionsForSelf`

Caller chain: `loginActions.w` -> `authApi` (`a`) -> `UserAPIClient.getUserPermission`.

- **Request:** `GET https://api.edition.in/mgw/events/v1/permission/getActionsForSelf`
- **Signing:** HMAC signed with current `API_KEY` + `SECRET`.
- **Body:** None.
- **Response fields read:**

```json
{
  "data": {
    "permittedActions": ["<action>", "..."]
  }
}
```

- **Client side effects:** returns `permittedActions` if it is an array, otherwise `[]`; `loginActions` attaches it as `result.user.actions`.

### Step 5 — Authenticated requests after login

Two paths use the same signing rule:

1. **SDK path (`SavedStateGate` `Re.APIClient.getSignedRequest` / `AppEntry` `pp.APIClient.getSignedRequest`):**
   - Reads `API_KEY` and `SECRET` from storage for each call.
   - Adds `"x-date"` and `"Authorization"` to the axios request headers.
   - Used by `user/*`, `event*`, `asset/*`, `file_upload/*`, and other SDK clients under `gateway`.

2. **Stats `fetch` path (`AppEntry` `N_0` [export `jh`] and `S_0` [export `g`], consumed by `StatsAppContainer-C0VY11bo.js`):**
   - Web: builds `x-date` + `Authorization` from `localStorage.API_KEY` / `SECRET`.
   - Sends `POST {editionBaseUrl}<route>` with `Content-Type: application/json`, `credentials: "include"`, `x-date`, and `Authorization`.
   - Routes in `index-CNywobzn.js`:
     - `merchant-events-gw/events/stats`
     - `merchant-events-gw/events/stats/tickets-sold` — `k_0` reads `body.results[0].has_sold`
     - `merchant-gw/play/stats`
   - `StatsAppContainer` also uses `N_0` headers for:
     - `GET {gateway}configurations?name=event_dashboard_features` — reads `body.stats_section_apis`
     - `POST {gateway}event/statsSearch?query=...&includeTrafficStats=true`
   - Non-2xx stats error field read: `body.error_message`.
   - **Native H5 exception:** when the user agent matches `/AppContainer|ZWebKitContainer/i`, `N_0` gets headers from `window.JSBridge.call("getAppHeaders", {}, callback)` instead of signing from `localStorage`.

### Step 6 — Logout: `user/logout`

Caller chain: `LogoutPage-C6EmZdd5.js` -> `logoutActions-DRvPgh2g.js` -> `authApi` (`b`) -> `UserAPIClient.logout`.

- **Request:** `POST https://api.edition.in/mgw/events/v1/user/logout`
- **Headers:** `x-date`, `Authorization: Hmac ...`, plus `"API-KEY": <API_KEY>`.
- **Body:** None.
- **Response field read:** `body.data`.
- **Client side effects:**
  - On success or `401`: removes `API_KEY` and `SECRET`, returns `{ status: "logout_success", data: body.data }`.
  - On other failures: returns `{ status: "logout_failed", failureStatus }` without clearing keys in `UserAPIClient.logout`.
  - After `logout_success`, `logoutActions` removes `self_publish_session`, resets user state, and purges the persisted store.

**401 interceptor (`SavedStateGate.installSessionExpiryInterceptor`):** for any axios `401` other than `user/logout` (and when not already under `/login`), it removes `API_KEY` and `SECRET` and runs `window.location.replace("/login")`.

---

## 3. How each `Authorization: Hmac ...` header is generated

Implemented in `SavedStateGate-CdDkjWjl.js` (`kg` / `KI` / `ms.httpSignature`) and duplicated in `AppEntry-BWY2jX47.js` (`Dx` / `OW0` and `pR` / `lR`).

For every signed request:

1. Read `apiKey` (`API_KEY`) and `secret` (`SECRET`).
2. Create **one** `now = new Date()` for the request.
3. Format `x-date` in UTC using hardcoded English day/month names and zero-padded date/time parts:

   ```text
   Ddd, DD Mmm YYYY HH:mm:ss GMT
   Example: Fri, 11 Dec 2026 09:30:00 GMT
   ```

4. Build the exact signing string (one space after `:`, no trailing newline):

   ```text
   x-date: <x-date value>
   ```

5. Compute HMAC-SHA1 and Base64-encode the raw 20-byte digest:

   ```js
   const signingString = `x-date: ${formatDate(now)}`;
   const signature = CryptoJS.enc.Base64.stringify(
     CryptoJS.HmacSHA1(signingString, secret)
   );
   ```

   Because `secret` is passed as a JS string, the bundled CryptoJS `HMAC.init` applies `Utf8.parse(secret)`. Use the literal UTF-8 bytes of `SECRET`, not hex-decoded bytes.

6. Format the header exactly (no spaces after commas; Base64 `+`, `/`, `=` are not URL-encoded):

   ```text
   Hmac username="<apiKey>",algorithm="hmac-sha1",headers="x-date",signature="<signature>"
   ```

7. Send both headers using that same `now`:

   ```http
   x-date: <x-date value>
   Authorization: Hmac username="<apiKey>",algorithm="hmac-sha1",headers="x-date",signature="<signature>"
   ```

Only `x-date` is covered by the signature; HTTP method, URL/path, query parameters, and body are not included in the signing string.

### Mapping to the sample header

```http
Authorization: Hmac username="0348cac5c1e64a1c6b0d14e65bf92f95ed234fe1e0f34d537cfa90a88161dc76",algorithm="hmac-sha1",headers="x-date",signature="hIeRYGI4UPH/FTGQr7D3OjPA0FE="
```

- `username` = `API_KEY` returned in `track` -> `data.api_key`.
- `algorithm="hmac-sha1"` and `headers="x-date"` = hardcoded constants.
- `signature` = `Base64(HMAC-SHA1(UTF8(track -> data.secret), UTF8("x-date: " + request x-date)))`; decodes to 20 bytes (`84879160623850f1ff153190afb0f73a33c0d051`). Reproducing this exact value requires that request's exact `x-date` and its matching `SECRET`.

---

## 4. Bundle reference

| File | Role in this flow |
|---|---|
| `index-BmTbBvTv.js` | Production `gateway` / `editionBaseUrl` config |
| `index-CNywobzn.js` | `SP_GUEST_API_KEY` marker, logged-in check, H5 detection, `getAppHeaders` bridge, stats routes |
| `authApi-BCH11vcN.js` | Re-exports `trackRequest` (`t`), `generateOTP` (`g`), `loginViaOtp` (`l`), `getUserPermission` (`a`), `logout` (`b`) |
| `OtpInputBoxes-BfC3pRKv.js` | Runs `track("InsiderSelfPubClient")` -> saves `SP_GUEST_API_KEY` -> `sendOTP` |
| `AuthPanel-D5Nga541.js` | Builds `sendOTP` and `{ otp, key, value }` login payloads |
| `loginActions-Xr-si6xP.js` | Adds `source: "publisher"`, removes `SP_GUEST_API_KEY`, fetches permissions |
| `SavedStateGate-CdDkjWjl.js` | `localStorage` adapter, `httpSignature`, `APIClient.getSignedRequest`, `UserAPIClient`, 401 interceptor |
| `AppEntry-BWY2jX47.js` | Duplicate signer, `N_0` / `S_0` stats header + `fetch` helpers |
| `StatsAppContainer-C0VY11bo.js` | Consumes `N_0` / `S_0` for stats/config/search calls |
| `logoutActions-DRvPgh2g.js` / `LogoutPage-C6EmZdd5.js` | Signed logout and post-logout local cleanup |
