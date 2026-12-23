# District Publisher — Webhook Endpoints & Notes

Source: static analysis of District Publisher JS bundles (`publish.district.in`) and the webhook UI lazy chunks.

Key files analyzed:

- `assets/SavedStateGate-BUlKBT1M.js` — `APIClient`, `BrandAPIClient`, `EventAPIClient`, `WebhookAPIClient`, `WebhookEventType` enum
- `assets/useWebhookRefetch-D1eQdpC5.js` — webhook UI, forms, validation, save/test flow, payload conversions
- `assets/index-ws_NVROE.js` — `BrandWebhooksPage`
- `assets/index-fTTlEOyG.js` — `EventWebhooksPage`
- `assets/constants-C2gHDl29.js` — webhook enums, options, sample payloads
- `assets/index-CG6e8LQ7.js` — webhook documentation page content
- `assets/index-DGCViKVx.js` — runtime gateway configuration

---

## 1. Gateway / base URL

Production publisher config (`index-DGCViKVx.js`):

```text
gateway = https://api.edition.in/mgw/events/v1/
```

All webhook endpoints below are relative to this prefix.

---

## 2. Authentication / signing

The `/mgw/events/v1/` gateway does **not** use the browser cookies from the publisher site. Requests use HMAC-SHA1 signed headers built from `API_KEY` and `SECRET` stored in `localStorage` (`StorageKeys.API_KEY = "API_KEY"`, `StorageKeys.SECRET = "SECRET"`).

`APIClient.getSignedRequest()` adds:

```text
x-date: <RFC1123 UTC date, e.g. Sun, 20 Dec 2026 17:55:00 GMT>
Authorization: Hmac username="<API_KEY>",algorithm="hmac-sha1",headers="x-date",signature="<base64(HMAC-SHA1('x-date: <x-date>', SECRET))>"
```

Notes:

- Date format: `Sun, 20 Dec 2026 17:55:00 GMT` (UTC).
- Signature input string: `x-date: <formatted date>`.
- HMAC key: `SECRET`.
- Username: `API_KEY`.
- `API_KEY`/`SECRET` are issued by `POST /mgw/events/v1/track` with `{"device_id":"..."}` (see separate `track endpoint testing.md` note).

Python signing helper:

```python
import base64, hashlib, hmac
from email.utils import formatdate

def signed_headers(api_key, secret):
    x_date = formatdate(usegmt=True)
    sig = base64.b64encode(
        hmac.new(secret.encode(), f"x-date: {x_date}".encode(), hashlib.sha1).digest()
    ).decode()
    return {
        "x-date": x_date,
        "Authorization": (
            f'Hmac username="{api_key}",algorithm="hmac-sha1",'
            f'headers="x-date",signature="{sig}"'
        ),
    }
```

---

## 3. Webhook API endpoints

All endpoint paths below are appended to `https://api.edition.in/mgw/events/v1/`.

| Method | Path | Body | Defined in | Purpose |
|---|---|---|---|---|
| GET | `webhook/{entityType}/{entityId}` | — | `WebhookAPIClient.fetchWebhooks` | Fetch webhooks for an event or brand |
| POST | `webhook/{entityType}/{entityId}` | `{"webhooks": [ ... ]}` | `WebhookAPIClient.saveWebhooks` | Save/replace webhook list |
| POST | `brand/testWebhook/{brandId}` | `{"webhookURL": "https://..."}` | `BrandAPIClient.sendTestPayloadToWebhook` | Send test payload to a brand webhook |
| POST | `event/testWebhook/{eventId}` | `{"webhookURL": "https://..."}` | `EventAPIClient.sendTestPayloadToWebhook` | Send test payload to an event webhook |

`entityType` values used by the frontend:

- `event` — event-level webhooks
- `brand` — brand-level webhooks

Both path IDs are passed through `encodeURIComponent` for fetch/save (webhook client) and raw concatenation for `testWebhook`.

### 3.1 Fetch webhooks

```http
GET /mgw/events/v1/webhook/event/{eventId}
GET /mgw/events/v1/webhook/brand/{brandId}
```

Response shapes expected by frontend:

- Event fetch (`fetchWebhooks("event", eventId)`) returns an object with both `event` and `brand` arrays:

```json
{
  "event": [
    { "url": "https://event-webhook.example/hook", "secret": "...", "http_method": "POST", "disabled": false, "verify_ssl": true, "event_details": [ ... ] }
  ],
  "brand": [
    { "url": "https://brand-webhook.example/hook", "secret": "...", "http_method": "POST", "disabled": false, "verify_ssl": true, "event_details": [ ... ] }
  ]
}
```

- Brand fetch (`fetchWebhooks("brand", brandId)`) is read as `response.brand ?? []`:

```json
{
  "brand": [
    { "url": "https://brand-webhook.example/hook", "secret": "...", "http_method": "POST", "disabled": false, "verify_ssl": true, "event_details": [ ... ] }
  ]
}
```

The UI then merges them:

```js
webhooks = [...(response.event ?? []), ...(response.brand ?? [])]
brandWebhookUrls = new Set((response.brand ?? []).map(w => w.url))
```

On the event webhook page, brand webhooks are displayed read-only and identified by URL match via `brandWebhookUrls`. Event-level webhooks whose URL already exists in `brandWebhookUrls` are filtered out before display (`Re()`), so the event page does not duplicate brand-level entries.

### 3.2 Save webhooks

```http
POST /mgw/events/v1/webhook/event/{eventId}
POST /mgw/events/v1/webhook/brand/{brandId}
Content-Type: application/json

{
  "webhooks": [
    {
      "url": "https://example.com/webhook",
      "secret": "optional-min-8-chars",
      "http_method": "POST",
      "disabled": false,
      "verify_ssl": true,
      "event_details": [
        {
          "event_type": "transaction_created",
          "supported_keys": ["events"],
          "payload_type": "api_v3"
        }
      ]
    }
  ]
}
```

`saveWebhooks(entityType, entityId, webhooks)` sends:

```js
data: { webhooks: webhooks }
```

The modal `save()` takes the current list, replaces/upserts the edited entry (`Me()`), and POSTs the entire list. So this is a **replace-list** operation, not a patch of a single webhook.

The field must be an array of **embedded webhook objects**, not an array of URL strings. Sending strings triggers a backend Mongoose cast error (see observed notes below).

### 3.3 Send test payload

```http
POST /mgw/events/v1/brand/testWebhook/{brandId}
Content-Type: application/json

{"webhookURL":"https://example.com/webhook"}
```

```http
POST /mgw/events/v1/event/testWebhook/{eventId}
Content-Type: application/json

{"webhookURL":"https://example.com/webhook"}
```

Frontend behavior:

- On an event webhook page, clicking **Test** on a brand webhook calls `brand/testWebhook/{brandId}`; clicking **Test** on an event webhook calls `event/testWebhook/{eventId}`.
- Brand webhook detection is URL-based: if the webhook URL is in `brandWebhookUrls`, the brand test endpoint is used.
- `Fe` wrapper returns `true` on any resolved response, `false` on error; the frontend discards response data:

```js
Fe = (brandId, url) =>
  brandApiClient.sendTestPayloadToWebhook(brandId, url)
    .then(() => true)
    .catch(() => false)
```

- The event test uses a React Query mutation key `["event", "webhook-test"]`; UI tracks pending/success/error state.
- Slack/Discord URLs skip testing (`testWebhookStatus = "skip"`); API webhook URLs start as `"untested"`.

---

## 4. Webhook object schema (frontend model)

### 4.1 Fetched / raw shape (event_details)

From `qe()` in `useWebhookRefetch-D1eQdpC5.js`:

```json
{
  "url": "https://example.com/webhook",
  "secret": "optional",
  "http_method": "POST",
  "disabled": false,
  "verify_ssl": true,
  "event_details": [
    {
      "event_type": "transaction_created",
      "supported_keys": ["events"],
      "payload_type": "api_v3"
    }
  ]
}
```

### 4.2 Form model -> save payload

The UI form stores:

```js
{
  url,
  secret,
  httpMethod,       // POST | PUT; upper-cased from server http_method
  disabled,         // default false
  eventTypes: [],   // derived from event_details[].event_type
  payloadType: {},  // keyed by event_type
  supportedKeys: {},// keyed by event_type
  itemWhitelist: {},// keyed by event_type
  verifySSL,        // default true
  testWebhookStatus,
  webhookIndex
}
```

`He(t)` converts form state to the API payload:

```js
{
  url: t.url,
  http_method: t.httpMethod,
  disabled: t.disabled,
  event_details: (t.eventTypes ?? []).map(eventType => ({
    event_type: eventType,
    supported_keys: Array.from(new Set([
      ...(t.supportedKeys?.[eventType] ?? []),
      ...(t.itemWhitelist?.[eventType] ?? [])
    ])),
    payload_type: t.payloadType?.[eventType] ?? (isTransaction(eventType) ? "api_v3" : "api_v1")
  })),
  secret: t.secret,
  verify_ssl: t.verifySSL
}
```

Where `isTransaction(eventType)` is true for `transaction_created` and `transaction_refunded`.

### 4.3 Form validation rules

From `Ge()`:

- `url` required and must be a valid URL (`fe(url)` validation).
- `url` must not already exist in the entity's webhook list (duplicate URL rejected).
- `secret`, if provided, must be at least 8 characters.
- `httpMethod` required.
- `eventTypes` required / non-empty.
- `payloadType` required per selected event type.
- Ticket whitelist keys are stored inside `supported_keys` prefixed with `item_whitelist_`:

```text
item_whitelist_<itemId>
```

On load, keys starting with `item_whitelist_` are split back into `itemWhitelist`; other keys go into `supportedKeys`.

---

## 5. Webhook actions / event types

`WebhookEventType` enum in `SavedStateGate.js`:

| Enum key | API value |
|---|---|
| `EVENT_CREATED` | `event_created` |
| `EVENT_UPDATED` | `event_updated` |
| `TRANSACTION_CREATED` | `transaction_created` |
| `TRANSACTION_REFUNDED` | `transaction_refunded` |
| `NGAGE_EVENT_UPDATED` | `ngage_event_updated` |
| `ITEM_SOLD_OUT` | `item_sold_out` |
| `LAST_FEW_ITEMS_LEFT` | `last_few_item_left` |

UI label map in `constants-C2gHDl29.js`:

| API value | UI label |
|---|---|
| `transaction_created` | Sales |
| `item_sold_out` | Ticket Sold Out |
| `transaction_refunded` | Refunds |
| `event_updated` | Event Updated |
| `last_few_items_left` | Few Tickets Left |

Publisher UI selectable options (`we`) — **only these 3 are offered in the webhook setup form**:

| API value              | UI label        | Docs page                         |
| ---------------------- | --------------- | --------------------------------- |
| `transaction_created`  | Sales           | `/documentation/webhooks/sales`   |
| `item_sold_out`        | Ticket Sold Out | `/documentation/webhooks/soldout` |
| `transaction_refunded` | Refunds         | `/documentation/webhooks/refunds` |

The other enum values (`event_created`, `event_updated`, `ngage_event_updated`, `last_few_items_left`) exist in the API enum but are not offered in the publisher webhook modal. The docs page description says: "subscribe to real-time ticket sales, sold out notifications, and refunds on your Slack, Discord, or custom HTTP endpoint" and "You can setup multiple Webhooks per-event".

### 5.1 Payload types

`payloadType` enum:

| Enum key | API value | UI label |
|---|---|---|
| `DISCORD` | `discord` | Discord |
| `SLACK` | `slack` | Slack |
| `APIv1` | `api_v1` | API |
| `APIv2` | `api_v2` | (not exposed in UI) |
| `APIv3` | `api_v3` | API (for transaction events) |

Auto-detection (`O()`):

```js
if (url.startsWith("https://discord.com")) return "discord";
if (url.startsWith("https://hooks.slack.com")) return "slack";
if (eventType is transaction_created or transaction_refunded) return "api_v3";
return "api_v1";
```

UI options per event type:

- `Discord` (`discord`)
- `Slack` (`slack`)
- `API` — sends `api_v3` for `transaction_created`/`transaction_refunded`, otherwise `api_v1`.

`api_v2` exists in the enum/constants but is not selectable in the webhook UI.

### 5.2 Supported keys (power user advanced options)

Default supported keys: `["events"]`.

Options in UI (`m` in constants):

| Value | Label |
|---|---|
| `events` | Event Data |
| `delivery_tel` | Buyer Phone Number |
| `birthday` | Date of Birth |
| `gender` | Gender |

Ticket/item whitelist entries are merged as `item_whitelist_<itemId>` into `supported_keys`.

### 5.3 HTTP method / SSL / disabled

From advanced options (Power user section):

- `http_method`: `POST` or `PUT` only. UI note: "We support either POST or PUT requests only. In most cases, the Webhook URL will be of POST type, if not, confirm with the engineering team before updating this."
- `verify_ssl`: boolean, default `true`. UI note: "By default, we verify SSL certificates when delivering payloads. Confirm with the engineering team before updating this."
- `disabled`: boolean, default `false`. "We will not send updated to this webhook since it is disabled."
- `secret`: optional, min 8 chars. UI note: "Secret allows you to ensure that requests sent to the URL are from our end. Make sure that the secret is unique and not public."

---

## 6. Outbound delivery behavior (from docs chunk)

From `index-CG6e8LQ7.js` (webhook documentation page):

- District sends an HTTP POST request to the API webhook URL endpoint (advanced UI supports PUT as well).
- Secret is sent in request headers with key:

```text
x-district-secret: <the-secret-value-you-entered>
```

- Body is JSON key-value pairs.
- SSL certificate verification is enabled by default (`verify_ssl: true`).
- Test flow: District sends a test payload to the webhook URL; endpoint must return HTTP 200 for setup to be considered successful.
- Docs state: if the test fails, the webhook can only be saved in a disabled/draft state; after success, it can be activated and saved.
- UI docs links:
  - `/documentation/webhooks/sales`
  - `/documentation/webhooks/soldout`
  - `/documentation/webhooks/refunds`

### 6.1 Sample outbound headers

```json
{
  "x-district-secret": "the-secret-value-you-entered"
}
```

### 6.2 Sales webhook sample body (`transaction_created`)

Source: `constants-C2gHDl29.js` (`u.body`).

```json
{
  "sale_notification": {
    "event_id": "61bc59069d033054ee3f60fc",
    "event_name": "Test Event",
    "event_slug": "this-is-a-test-event-slug",
    "organiser_id": "5f1a9c539d005b000914c903",
    "organiser_name": "Test Organiser",
    "venue_name": "Hilton Hotel, Bangalore",
    "group_name": "Workshops",
    "category_name": "Theatre",
    "city": "Bengaluru",
    "ticket_count": 1,
    "transaction_type": "online",
    "buyer_email": "testemail@district.in",
    "buyer_name": "John Doe",
    "original_cost": 10000,
    "transaction_id": "61bc5e2e9d033054ee3f6175",
    "transaction_datetime": "2023-12-02T06:55:00.000Z",
    "shortcode": "7HDJHD",
    "amount": 10000,
    "ticket_details": [
      {
        "ticket_name": "Red",
        "ticket_id": "61bc59069d033054ee3f60fc",
        "ticket_bought_id": "61bc5e2e9d033054ee3f617b",
        "ticket_bought": "A-19",
        "is_ticket_redeemed": false,
        "ticket_status": "booked",
        "ticket_item_user_params": [],
        "ticket_inventory_user_params": [],
        "is_ticket_printed": false,
        "show_start_datetime": "2023-12-02T06:55:00.000Z",
        "show_end_datetime": "2024-01-06T06:55:00.000Z"
      }
    ]
  }
}
```

Documented sales payload fields (from docs page):

- `shortcode` — unique identifier linked to ticket, e.g. `7J4ZMB`
- `buyer_email`, `buyer_name`
- `transaction_id`, `transaction_datetime`
- `event_id`, `event_name`, `event_slug`
- `ticket_details` — array; one object per ticket bought
  - `ticket_id`, `ticket_name`, `is_ticket_redeemed`

### 6.3 Sold-out webhook sample body (`item_sold_out`)

Source: `constants-C2gHDl29.js` (`l.body`).

```json
{
  "ticket_details": {
    "event_name": "Test Event",
    "event_id": "60e4557a1d3d340fecda0968",
    "ticket_name": "Sign up for one",
    "ticket_id": "63085bbde231c961a9594dff",
    "brand_id": "601d1f2444662f272d1e71c8",
    "event_show_date_string": "August 6 | 8:06PM - August 31 | 12:06AM",
    "ticket_sold": 100,
    "ticket_capacity": 100,
    "ticket_expiry_date": "2022-09-03T14:36:00.000Z",
    "ticket_price": 500
  }
}
```

Documented sold-out fields:

- `event_name`, `event_id`
- `ticket_name`, `ticket_id`
- `brand_id`
- `event_show_date_string`
- `ticket_sold`, `ticket_capacity`
- `ticket_expiry_date`, `ticket_price`

### 6.4 Refunds webhook sample body (`transaction_refunded`)

Source: `constants-C2gHDl29.js` (`k.body`).

```json
{
  "sale_notification": {
    "event_id": "69da624fdfe51b77e6cd40ee",
    "event_name": "Terrarium Workshop Date - Mumbai",
    "event_slug": "terrarium-workshop-date-mumbai-apr12-2026",
    "organiser_id": "698319fbcc2889e7263fe9d3",
    "organiser_name": "SOCIAL SAILOR ENTERTAINMENT LLP (Karnataka - 1)",
    "venue_name": "PizzaExpress",
    "group_name": "All",
    "category_name": "All",
    "city": "Mumbai",
    "buyer_email": "abc@gmail.com",
    "buyer_name": "Ronita Bhattacharya Bector",
    "original_cost": 3099,
    "transaction_type": "online",
    "transaction_id": "69e6f7aaab8b107504d9dde4",
    "transaction_datetime": "2026-04-21T04:06:02.197Z",
    "transaction_modified": "2026-04-22T04:06:02.197Z",
    "transaction_status": "refund",
    "shortcode": "EPSAEY",
    "amount": 3354.97,
    "refund_amount": 3354.97,
    "ticket_details": [
      {
        "ticket_name": "Ticket for 2",
        "ticket_id": "69da631b6025cbdd615f94e3",
        "ticket_price": 3099,
        "ticket_delivery_type": "pickup",
        "ticket_type": "digital",
        "ticket_bought_id": "69e6f7be98d5740d5bb2a67c",
        "ticket_bought": "ed292ee3-59b1-45dc-840e-f47b5973c58e.non-hold",
        "is_ticket_redeemed": false,
        "ticket_status": "delivered",
        "ticket_item_user_params": [],
        "ticket_inventory_user_params": [],
        "is_ticket_printed": false,
        "show_start_datetime": "2026-04-25T11:30:00.000Z",
        "show_end_datetime": "2026-04-25T12:30:00.000Z"
      }
    ],
    "ticket_count": 1
  }
}
```

Notable refund fields beyond sales:

- `transaction_modified` — ISO timestamp of last update/refund processing
- `transaction_status` — e.g. `"refund"`
- `refund_amount`
- `ticket_details[].ticket_price`
- `ticket_details[].ticket_delivery_type`
- `ticket_details[].ticket_type`

### 6.5 Slack / Discord payload summaries

From docs chunk (`slackAndDiscordPayload`):

Sales notification (Slack/Discord):

- `Name` — buyer/ticket name
- `Email`
- `Show`
- `Tickets` — details of tickets bought
- `Cost`
- `Shortcode`

Sold-out notification (Slack/Discord):

- `Ticket Name`
- `Ticket Sold`
- `Ticket Price`
- `Show`

---

## 7. Frontend flow & routes

### 7.1 Routes

From `AppEntry.js` router:

```text
/manage/:eventId([0-9a-fA-F]{24})/webhooks     -> EventWebhooksPage
/my-brands/:brandId([0-9a-fA-F]{24})/webhooks  -> BrandWebhooksPage
/documentation/webhooks/:webhookType(sales|soldout|refunds) -> WebhooksDocumentationPage
```

Important: both `/manage/.../webhooks` and `/my-brands/.../webhooks` are gated in the router by `isUserInternal`; non-internal users are redirected to `/404`.

### 7.2 Brand webhook page

`BrandWebhooksPage` (`index-ws_NVROE.js`):

- Reads `brandId` from route.
- Loads brand via `B({ brand_id: brandId })` and takes `brands[0]`.
- Loads brand webhooks via `fetchWebhooks("brand", brandId)` -> `response.brand ?? []`.
- Renders shared `W` component (`useWebhookRefetch`) with only `brandId` (no `eventId`), so test calls go to `brand/testWebhook/{brandId}`.

### 7.3 Event webhook page

`EventWebhooksPage` (`index-fTTlEOyG.js`):

- Reads `eventId` from route.
- Loads event details + calls `fetchWebhooks("event", eventId)`, gets `{ event, brand }`.
- Merges `webhooks = [...event, ...brand]` and stores `brandWebhookUrls = Set(brand.map(w => w.url))`.
- Shows `"Event Integrations - Webhooks"` heading.
- Instruction panels:
  - "What are Webhooks?" — subscribe to real-time ticket sales, sold out notifications, and refunds on Slack, Discord, or custom HTTP endpoint.
  - "What are the different types of Webhooks supported on District Publisher?" — Sales Notification, Ticket Sold Out Notification, Refunds.
- Brand webhooks shown in the merged list have `isBrandWebhook = true`, are not editable there, and testing uses `brand/testWebhook/{brandId}`.

### 7.4 Save/test helper functions

From `useWebhookRefetch-D1eQdpC5.js`:

```js
// fetch event
fetchWebhooks("event", eventId)

// fetch brand (then extract array)
fetchWebhooks("brand", brandId).then(r => r.brand ?? [])

// save webhooks (entityType = "event" | "brand")
webhookApiClient.saveWebhooks(entityType, entityId, webhooks)

// test brand
brandApiClient.sendTestPayloadToWebhook(brandId, webhookURL)

// test event
eventApiClient.sendTestPayloadToWebhook(eventId, webhookURL)
```

---

## 8. Observed API behavior notes

From manual testing on a test brand:

- `POST /mgw/events/v1/webhook/brand/{brandId}` with correct object shape returns:

```json
{
  "result": "ok",
  "data": [
    {
      "url": "https://<token>.webhooksite.net",
      "http_method": "PUT",
      "event_details": [
        {
          "event_type": "transaction_created",
          "supported_keys": ["events"],
          "payload_type": "api_v3"
        }
      ],
      "disabled": false,
      "secret": "<redacted>",
      "verify_ssl": true,
      "save_response": true
    }
  ]
}
```

- `save_response: true` is accepted and persisted by the backend, but it is **not referenced anywhere in publisher frontend JS** (nor in the old `admin.district.in` bundle checked). There is no known frontend UI/endpoint to read a "saved response"; only `GET webhook/...` config is exposed by the publisher client.
- Passing a string array instead of webhook objects returns a raw Mongoose error in `result`:

```json
{
  "result": "Cast to embedded failed for value \"https://<token>.webhooksite.net\" (type string) at path \"webhooks\" because of \"ObjectParameterError\"",
  "data": {
    "webhooks": ["https://<token>.webhooksite.net"]
  },
  "error_modal": {
    "title": "Oops! Something went wrong. Please try again",
    "cta": "Try again"
  }
}
```

  Meaning: backend `webhooks` path expects embedded subdocuments, not strings; this is a schema cast error before any DB query and also leaks raw Mongoose error text in the response.

- `POST brand/testWebhook/{brandId}` returns a response that frontend discards except for success/failure; inspect raw response with curl to see if any extra delivery data is returned.
- `save_response` effects cannot be confirmed without triggering a delivery and inspecting raw `POST brand/testWebhook` + subsequent `GET webhook/brand/{brandId}` responses.

---

## 9. Adjacent / non-webhook endpoint note

`POST /mgw/events/v1/merchant/createMerchantForBrand/{brandId}` is defined on `BrandAPIClient` in `SavedStateGate.js` with body `{"websiteURL": "..."}`, but it is **not** a webhook endpoint and has no call sites in the publisher bundles. It likely belongs to brand/merchant onboarding. Do not confuse it with `brand/testWebhook/{brandId}`.

---

## 10. Quick curl / Python example (signed)

```python
import base64, hashlib, hmac, os, requests
from email.utils import formatdate

API_KEY = os.environ["DISTRICT_API_KEY"]
SECRET = os.environ["DISTRICT_SECRET"]
BASE = "https://api.edition.in/mgw/events/v1/"
BRAND_ID = "6b19935616001c20f8bf0aca"

def h():
    d = formatdate(usegmt=True)
    sig = base64.b64encode(hmac.new(SECRET.encode(), f"x-date: {d}".encode(), hashlib.sha1).digest()).decode()
    return {
        "x-date": d,
        "Authorization": f'Hmac username="{API_KEY}",algorithm="hmac-sha1",headers="x-date",signature="{sig}"',
    }

def call(method, path, body=None):
    headers = h()
    if body is not None:
        headers["Content-Type"] = "application/json"
    r = requests.request(method, BASE + path, headers=headers, json=body)
    print(method, path, r.status_code, r.text[:2000])
    return r

call("GET",  f"webhook/brand/{BRAND_ID}")
call("POST", f"brand/testWebhook/{BRAND_ID}", {"webhookURL": "https://example.com/webhook"})
call("POST", f"webhook/brand/{BRAND_ID}", {
    "webhooks": [{
        "url": "https://example.com/webhook",
        "secret": "atleast8chars",
        "http_method": "POST",
        "disabled": False,
        "verify_ssl": True,
        "event_details": [{
            "event_type": "transaction_created",
            "supported_keys": ["events"],
            "payload_type": "api_v3"
        }]
    }]
})
```
