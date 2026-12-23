# Publish JS — Extracted API Endpoints

Readable reference generated from static analysis of the exported JS bundles at:

`/home/jaatmind/workspace/eternal/asset/publish.district.in`

**Scope:** 420 unique `.js` files → **305 normalized endpoints**.

Full machine-readable data and detailed generated docs live in:
`/home/jaatmind/workspace/eternal/tools_output/api_docs/`
- `API_DOCUMENTATION.md` — full docs with source JS mapping and parameter index
- `endpoints.json` / `endpoints.csv` — structured records
- `js_file_to_endpoints.md` — JS file → endpoint mapping
- `LINKS_AND_ROUTES.md`, `links.txt`, `params.txt`, `words.txt`

## Key facts

- Primary API host is **`api.edition.in`**.
- **`api-internal.edition.in` / `.inx` is NOT referenced anywhere in the exported JS.**
- Main gateway prefix: `https://api.edition.in/mgw/events/v1/` (285 endpoints).
- Edition/merchant gateway prefix: `https://api.edition.in/merchant-events-gw/` (13 endpoints).
- Play stats: `https://api.edition.in/merchant-gw/play/stats` (1 endpoint).
- Utility QR: `https://api.edition.in/gw/qr` (1 endpoint).
- Publisher origin: `GET https://publish.district.in/internal/api/config.json` (1 endpoint).
- External Paytm Money API: 4 endpoints on `api-pf.paytmmoney.com`.

## Runtime base URLs

| Config            | Production                                       | Dev / QA                                        |
| ----------------- | ------------------------------------------------ | ----------------------------------------------- |
| `gateway`         | `https://api.edition.in/mgw/events/v1/`          | `https://api.events.district.dev/`              |
| `merchantGateway` | `https://api.edition.in/`                        | `https://api.district.dev/`                     |
| `editionGateway`  | `https://api.edition.in/merchant-events-gw/`     | same                                            |
| `editionBaseUrl`  | `https://api.edition.in/`                        | same                                            |
| `facilityGateway` | `https://api.edition.in/mgw/events/v1/`          | `https://api-events.district.in/`               |
| `publishBaseUrl`  | `https://publish.district.in/` (publisher build) | env `VITE_PUBLISH_BASE_URL`                     |
| `siteBaseUrl`     | `https://district.in/`                           | `https://qa-district-in-website.insider.in/`    |
| `statsBaseUrl`    | `https://stats.district.in/`                     | `http://devstats.insider.in/`                   |
| `adminBaseUrl`    | `https://admin.district.in/`                     | `https://admin.stage.kube.internal.insider.in/` |

## Auth / signing summary

- Most endpoints use `getSignedRequest()` with `x-date` + `Authorization` HMAC-SHA1 headers built from stored `API_KEY` / `SECRET`.
- Many requests add `x-user-id` header.
- Stats endpoints use `fetch` with `credentials: "include"` + signed headers (`Authorization`, `x-date`).
- Unauthenticated / special calls: `validate/phone_no`, `moderate-description`, `nugget/lead`, `GET /internal/api/config.json`.

## Endpoint reference

### External — api-pf.paytmmoney.com (4)

#### user

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| PUT | `/user/profile` | displayName | caller-supplied object payload |

#### userprofile

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/userprofile/v1/user/{userId}/client/{clientType}` | — | — |
| POST | `/userprofile/v1/user/{userId}/tnc-accept` | — | tncType + caller fields |
| GET | `/userprofile/v1/user/{userId}/tnc-accept/verify` | tncType | — |

### api.edition.in — /mgw/events/v1/ (main gateway) (285)

#### admin

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/admin/login` | — | email, password |

#### asset

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/asset/all` | limit, media_type, ngage_event_id, skip, status, type | — |
| POST | `/mgw/events/v1/asset/private/copy-object` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/asset/private/presigned-url` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/asset/upsert` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/asset/{assetId}` | — | — |

#### automated_comms

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/automated_comms/templates/list` | caller-supplied query object | — |
| GET | `/mgw/events/v1/automated_comms/templates/static_data` | — | — |

#### bank-details

| Method | Path                                               | Query params | Body / payload                 |
| ------ | -------------------------------------------------- | ------------ | ------------------------------ |
| POST   | `/mgw/events/v1/bank-details/bulk-create`          | —            | caller-supplied object payload |
| POST   | `/mgw/events/v1/bank-details/bulk-update`          | —            | caller-supplied object payload |
| GET    | `/mgw/events/v1/bank-details/get-all-bank-details` | brand_id     | —                              |

#### barcode

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/barcode/printForPrint` | — | caller-supplied object payload |

#### branch

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/branch/create` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/branch/update` | — | caller-supplied object payload |

#### brand

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/brand` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/approveBrandProperties` | — | _id + caller fields |
| POST | `/mgw/events/v1/brand/bankAccount/upsert` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/company/upsert` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/createBrandV2` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/brand/details/{brandId}` | — | — |
| GET | `/mgw/events/v1/brand/document` | brand_id, contract_id, document_type | — |
| GET | `/mgw/events/v1/brand/fetchAllActive/editable` | source | — |
| GET | `/mgw/events/v1/brand/fetchAllBrandsdetails` | <dynamic filter object> | — |
| POST | `/mgw/events/v1/brand/fetchGstByBrandId` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/fetchPanAndGstByBrandId` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/brand/getAllContracts` | id, page | — |
| POST | `/mgw/events/v1/brand/getBrandDocUploadUrls/{brandId}` | — | files, isReuploadRequest |
| GET | `/mgw/events/v1/brand/getContractDocument/{brandId}` | — | — |
| GET | `/mgw/events/v1/brand/getGstDetails` | gstin | — |
| GET | `/mgw/events/v1/brand/getInvoicesForBrand` | <dynamic query object> | — |
| POST | `/mgw/events/v1/brand/registration` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/rejectBrandProperties` | — | _id + caller fields |
| GET | `/mgw/events/v1/brand/search/edit` | <dynamic query object>, name | — |
| POST | `/mgw/events/v1/brand/testWebhook/{brandId}` | — | webhookURL |
| POST | `/mgw/events/v1/brand/updateBankDetailsPublisher` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/updateBrandStatus` | — | _id, finance_approval, finance_rejection_reason + caller fields |
| GET | `/mgw/events/v1/brand/v2/getDocuments` | id | — |
| GET | `/mgw/events/v1/brand/v2/search` | <dynamic query object> | — |
| POST | `/mgw/events/v1/brand/v3/bankAccount/manualQC` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/v3/company/manualQC` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/v3/create` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/v3/manualQC` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/v3/non-monetary/upsert` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/v3/upsert` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/verifyPanAndFetchGst` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/{brandId}/cancelContractV2` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/brand/{brandId}/contractHistory` | cursor, lobType | — |
| POST | `/mgw/events/v1/brand/{brandId}/createContractV2` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/{brandId}/grantAccess` | — | users |
| POST | `/mgw/events/v1/brand/{brandId}/physical-contract` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/{brandId}/physical-contract/review` | — | action, contractId, entityId, entityType, reason + caller fields |
| POST | `/mgw/events/v1/brand/{brandId}/physical-contract/upload-url` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/brand/{brandId}/poc/add` | — | pocs |
| GET | `/mgw/events/v1/brand/{brandId}/poc/list` | — | — |
| POST | `/mgw/events/v1/brand/{brandId}/poc/update` | — | pocs |

#### cart

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/cart/calculate-price-breakdown` | — | caller-supplied object payload |

#### category

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/category/all` | category_id, group_id, version | — |

#### central-billing-system

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/central-billing-system/process-payout-details-export` | — | caller-supplied object payload |

#### channel_stats

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/channel_stats` | — | events, filter, time_granularity, timezone_offset |

#### configurations

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/configurations` | name | — |
| GET | `/mgw/events/v1/configurations/event-forms` | event_id, tag_ids | — |
| GET | `/mgw/events/v1/configurations/getDashboardKeyConfig` | — | — |

#### contract

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/contract/event/{eventId}` | — | <event contract payload> |
| GET | `/mgw/events/v1/contract/event/{eventId}/document` | contract_id, show_id | — |
| GET | `/mgw/events/v1/contract/event/{eventId}/history` | cursor | — |
| POST | `/mgw/events/v1/contract/event/{eventId}/review` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/contract/event/{eventId}/upload-url` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/contract/item/{itemId}` | — | — |
| POST | `/mgw/events/v1/contract/item/{itemId}` | — | <item contract payload> |
| GET | `/mgw/events/v1/contract/item/{itemId}/document` | contract_id | — |
| POST | `/mgw/events/v1/contract/item/{itemId}/review` | — | action, contractId, reason |
| POST | `/mgw/events/v1/contract/item/{itemId}/upload-url` | — | fileName, fileSizeBytes |
| POST | `/mgw/events/v1/contract/show/createVasContract` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/contract/show/{showId}/history` | cursor, limit | — |

#### discount

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/discount/coupon/checkCodeAvailability` | code | — |
| GET | `/mgw/events/v1/discount/getDiscountForEvent/{eventId}` | — | — |
| POST | `/mgw/events/v1/discount/registerDiscountForEvent` | — | caller-supplied object payload |

#### entity-tags-mapping

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/entity-tags-mapping/getByEntityIdAndType` | entity_id | — |
| POST | `/mgw/events/v1/entity-tags-mapping/upsert` | — | caller-supplied object payload |

#### entitySectionMapping

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/entitySectionMapping/upsert` | — | caller-supplied object payload |

#### event

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/event` | date, excludeItems, expired_shows, id, includeCancelledShows, isSummaryView, page, show_end_timestamp, show_id, show_start_timestamp | — |
| GET | `/mgw/events/v1/event/all` | artist_present, in_event_group, is_chain, is_tour, limit, search_type, skip | — |
| POST | `/mgw/events/v1/event/analyticsData` | — | event_ids |
| POST | `/mgw/events/v1/event/assignToMe` | role | caller-supplied object payload |
| POST | `/mgw/events/v1/event/createAndAddHostToEvent` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/event/deleteShowsBulk` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/event/draft` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/event/draft/autofill` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/event/eventDiff` | eventId, versionId | — |
| GET | `/mgw/events/v1/event/eventVersion` | id | — |
| GET | `/mgw/events/v1/event/getBySlug/{slug}` | date, isSummaryView | — |
| GET | `/mgw/events/v1/event/getCancellationConfig` | event_id, show_id | — |
| GET | `/mgw/events/v1/event/getDirectorViewToken` | caller-supplied query object | — |
| POST | `/mgw/events/v1/event/getEventsAndItemDetails` | — | event_ids |
| GET | `/mgw/events/v1/event/getModerationAIScore` | name | — |
| GET | `/mgw/events/v1/event/getModerators` | role | — |
| GET | `/mgw/events/v1/event/getNgageEventDetails` | eventId, showId | — |
| GET | `/mgw/events/v1/event/getSimilarChains` | event_id | — |
| POST | `/mgw/events/v1/event/recurr/shows` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/event/register` | isSummaryView | __v, _id, convenience_fee_percentage, to_unset + caller fields |
| POST | `/mgw/events/v1/event/registerDigital` | isSummaryView | caller-supplied object payload |
| POST | `/mgw/events/v1/event/registerNgageEvent/{eventId}` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/event/search` | caller-supplied query object | — |
| POST | `/mgw/events/v1/event/sendEventFeedback` | — | event_id, section_feedbacks |
| POST | `/mgw/events/v1/event/setEventStatus/{eventId}` | caller-supplied query object | rejection_reason |
| POST | `/mgw/events/v1/event/show/create` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/event/show/delete` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/event/show/edit` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/event/states` | desc, event_filter, event_state, is_draft, showExpired, showNonApproved, skip | — |
| POST | `/mgw/events/v1/event/statsSearch` | includeTrafficStats, query | limit, page |
| POST | `/mgw/events/v1/event/testWebhook/{eventId}` | — | webhookURL |
| POST | `/mgw/events/v1/event/uploadToDistrict/{eventId}` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/event/upsertNgageEvent/` | — | core_event_id + caller fields |
| POST | `/mgw/events/v1/event/v2/create` | isSummaryView | caller-supplied object payload |
| POST | `/mgw/events/v1/event/v2/update` | isSummaryView | caller-supplied object payload |
| POST | `/mgw/events/v1/event/{eventId}/clone` | — | <clone payload> + caller fields |
| POST | `/mgw/events/v1/event/{eventId}/enableItemParamQuestions` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/event/{eventId}/submitForReview` | — | caller-supplied object payload |

#### event-search

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/event-search/listing` | — | brand_ids, cities, event_states, max_show_end_time, min_show_start_time, name, next_offset, tab_types |
| POST | `/mgw/events/v1/event-search/search` | — | brand_ids, cities, event_states, max_show_end_time, min_show_start_time, name, next_offset, tab_types |

#### eventEntity

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/eventEntity/config` | business_type, facility_type | — |

#### event_summary

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/event_summary` | — | events, filter, grouped_by_sale_type, time_granularity, timezone_offset, with_redemption_data |

#### exports

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/exports/cbs-payout-details` | — | caller-supplied object payload |

#### financial-settlement

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/financial-settlement/fetch-event-settlement-report` | event_id | — |
| GET | `/mgw/events/v1/financial-settlement/fetch-show-settlement-report` | event_id, show_id | — |
| GET | `/mgw/events/v1/financial-settlement/get-invoices-for-settlement/{settlementId}` | — | — |
| POST | `/mgw/events/v1/financial-settlement/get-settlements-by-brand` | — | brand_id, filters, limit, skip, start_time |

#### getstream

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/getstream/event/activity` | — | activity, id |
| POST | `/mgw/events/v1/getstream/event/createUser` | — | eventId |
| POST | `/mgw/events/v1/getstream/event/deleteActivity` | — | activityId, eventId, feedType |
| POST | `/mgw/events/v1/getstream/event/deleteReaction` | — | eventId, reactionId |
| GET | `/mgw/events/v1/getstream/event/feed` | eventId, feedId, lastActivityId, limit | — |
| GET | `/mgw/events/v1/getstream/event/reaction` | activityId, eventId, kind, lastReactionId, limit | — |
| POST | `/mgw/events/v1/getstream/event/reaction` | — | activityId, data, eventId, kind, reactionId |
| GET | `/mgw/events/v1/getstream/event/token` | eventId, feedId | — |
| POST | `/mgw/events/v1/getstream/event/updateState` | — | activityId, eventId, state |
| POST | `/mgw/events/v1/getstream/item/activity` | — | activity, id |
| POST | `/mgw/events/v1/getstream/item/createUser` | — | itemId |
| POST | `/mgw/events/v1/getstream/item/deleteActivity` | — | activityId, eventId, feedType, itemId |
| POST | `/mgw/events/v1/getstream/item/deleteReaction` | — | itemId, reactionId |
| GET | `/mgw/events/v1/getstream/item/feed` | itemId, lastActivityId, limit | — |
| GET | `/mgw/events/v1/getstream/item/reaction` | activityId, itemId, kind, lastReactionId, limit | — |
| POST | `/mgw/events/v1/getstream/item/reaction` | — | activityId, data, itemId, kind, reactionId |
| GET | `/mgw/events/v1/getstream/public/feedFollowStats` | eventId | — |
| GET | `/mgw/events/v1/getstream/pwcUser/activity` | activityId, brandId | — |
| POST | `/mgw/events/v1/getstream/pwcUser/createUser` | — | brandId |
| POST | `/mgw/events/v1/getstream/pwcUser/deleteReaction` | — | brandId, reactionId |
| GET | `/mgw/events/v1/getstream/pwcUser/feed` | brandId, feedId, lastActivityId, limit | — |
| POST | `/mgw/events/v1/getstream/pwcUser/followFeed` | — | eventId |
| GET | `/mgw/events/v1/getstream/pwcUser/followingFeedStatus` | eventId | — |
| POST | `/mgw/events/v1/getstream/pwcUser/reaction` | — | activityId, brandId, data, eventId, kind, reactionId |
| GET | `/mgw/events/v1/getstream/pwcUser/token` | — | — |
| POST | `/mgw/events/v1/getstream/pwcUser/unfollowFeed` | — | eventId |
| POST | `/mgw/events/v1/getstream/user/activity` | — | activity, id |
| POST | `/mgw/events/v1/getstream/user/createUser` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/getstream/user/deleteActivity` | — | activityId, eventId, feedType |
| POST | `/mgw/events/v1/getstream/user/deleteReaction` | — | eventId, reactionId |
| GET | `/mgw/events/v1/getstream/user/feed` | eventId, feedId, lastActivityId, limit | — |
| GET | `/mgw/events/v1/getstream/user/reaction` | activityId, eventId, kind, lastReactionId, limit | — |
| POST | `/mgw/events/v1/getstream/user/reaction` | — | activityId, data, eventId, kind, reactionId |
| GET | `/mgw/events/v1/getstream/user/token` | eventId, feedId | — |

#### inventory-block

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/inventory-block/create` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/inventory-block/item/{itemId}` | caller-supplied query object | — |
| POST | `/mgw/events/v1/inventory-block/merge_blocks` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/inventory-block/update` | — | caller-supplied object payload |

#### item

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/item` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/item/calculatePriceForItemIssue` | — | itemData |
| PATCH | `/mgw/events/v1/item/gst` | — | items |
| POST | `/mgw/events/v1/item/upsert` | — | caller-supplied object payload |

#### item-metadata

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/item-metadata/getItemMetadataByEvent` | event_id | — |

#### merchant

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/merchant/createMerchantForBrand/{brandId}` | — | websiteURL |

#### moderate-description

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/moderate-description` | — | description |

#### moderation

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/moderation/` | entity_id, entity_type | — |
| POST | `/mgw/events/v1/moderation/assign_event` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/moderation/find_moderator` | email | — |
| POST | `/mgw/events/v1/moderation/list` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/moderation/list_users` | — | — |
| POST | `/mgw/events/v1/moderation/pendency` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/moderation/resolve_entity` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/moderation/upsert_feedback` | — | caller-supplied object payload |

#### nugget

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/nugget/access-token` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/nugget/lead` | — | category, city, email, message, name, phone |

#### paytm-money-wealth-community

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/paytm-money-wealth-community/addSentiment` | — | brand_id, user_id, value |
| GET | `/mgw/events/v1/paytm-money-wealth-community/artists` | brand_id | — |
| POST | `/mgw/events/v1/paytm-money-wealth-community/createChartImage` | — | exchange, paytm_cust_id, security_id, share_id, sso_token, stock_id, stock_name, user_name |
| GET | `/mgw/events/v1/paytm-money-wealth-community/event` | brand_id, event_id, slug | — |
| GET | `/mgw/events/v1/paytm-money-wealth-community/event/stats` | brand_id, ngage_event_id | — |
| GET | `/mgw/events/v1/paytm-money-wealth-community/getSentimentDetails` | brand_id, enable_market_state, user_id | — |
| GET | `/mgw/events/v1/paytm-money-wealth-community/homepage` | brand_id, count, tag_id, type | — |
| GET | `/mgw/events/v1/paytm-money-wealth-community/labels` | brand_id, live_event_type | — |
| GET | `/mgw/events/v1/paytm-money-wealth-community/list` | brand_id, limit, skip, tag_id, type, user_id | — |
| GET | `/mgw/events/v1/paytm-money-wealth-community/ngageEventsByTags` | brand_id, count, ngage_event_type, tag_id | — |
| GET | `/mgw/events/v1/paytm-money-wealth-community/searchStock` | brand_id, paytm_cust_id, q, sso_token | — |

#### permission

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/permission/getActionsForSelf` | — | — |
| GET | `/mgw/events/v1/permission/getUsersForResource` | _id | — |

#### play

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/play/getCoachesForGuidedGames` | limit, name, skip | — |
| GET | `/mgw/events/v1/play/getFacilitiesForGuidedGames` | limit, name, skip | — |
| GET | `/mgw/events/v1/play/getInstructorsForFitness` | limit, query, skip | — |
| GET | `/mgw/events/v1/play/guided_games/config` | _id | — |
| POST | `/mgw/events/v1/play/guided_games/upsert` | isSummaryView | caller-supplied object payload |

#### publish

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/publish/createEvent` | isSummaryView | caller-supplied object payload |
| GET | `/mgw/events/v1/publish/getEventDetails/{eventId}` | date, isSummaryView | — |
| POST | `/mgw/events/v1/publish/updateEvent` | — | _id + caller fields |

#### resale

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/resale/events/{eventId}/bookings` | caller-supplied query object | — |
| POST | `/mgw/events/v1/resale/events/{eventId}/bookings` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/resale/events/{eventId}/inventory` | caller-supplied query object | — |
| POST | `/mgw/events/v1/resale/events/{eventId}/resend-comms` | — | caller-supplied object payload |

#### restaurant

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/restaurant/owner_search` | page | — |
| GET | `/mgw/events/v1/restaurant/search` | latitude, longitude, name | — |
| GET | `/mgw/events/v1/restaurant/searchByCityName` | city, name | — |

#### sales

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/sales/new` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/sales/payouts` | — | caller-supplied object payload |

#### shortlink

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/shortlink/generate/event/{eventId}` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/shortlink/generate/tag/{tagId}/{subId}` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/shortlink/generate/{type}/{id}` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/shortlink/search` | caller-supplied query object | — |

#### show

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/show/by-event-id/{eventId}` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/show/deleteLegacyShowById` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/show/reorder-items` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/show/upsert` | — | caller-supplied object payload |

#### sold-inventory

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/sold-inventory/group-by-cart` | caller-supplied query object | — |

#### tag

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/tag/cities` | — | — |
| POST | `/mgw/events/v1/tag/createEventGroup` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/tag/filter` | type | — |
| GET | `/mgw/events/v1/tag/getEventGroup` | group_id | — |
| GET | `/mgw/events/v1/tag/search` | caller-supplied query object | — |
| GET | `/mgw/events/v1/tag/search/editable` | name, type | — |
| POST | `/mgw/events/v1/tag/updateEventGroup` | — | caller-supplied object payload |

#### tagsV2

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/tagsV2/getNestedList` | z_country_id | — |

#### ticket_assets

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/ticket_assets/template_placeholders` | item_id | — |

#### tickets

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/tickets/fetchCustomerCountForItems` | — | is_printed, is_redeemed, ticket_status |
| GET | `/mgw/events/v1/tickets/getCustomerCommsHistory` | event_id | — |
| GET | `/mgw/events/v1/tickets/searchTransactionList` | eventId, type, value | — |
| POST | `/mgw/events/v1/tickets/sendCommsForNPS` | — | email_ids, event_id, form_link |
| POST | `/mgw/events/v1/tickets/sendCommunication` | — | is_printed, is_redeemed, ticket_status |
| POST | `/mgw/events/v1/tickets/transactionList` | eventId, itemIds, lastDocId, limit, showIds | caller-supplied object payload |
| POST | `/mgw/events/v1/tickets/transactionsByShows` | — | eventId, fetchInactive, lastDocId, limit, showIds |

#### total_summary

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/total_summary` | — | events, filter, time_granularity, timezone_offset |

#### track

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/track` | — | device_id |

#### traffic_summary

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/traffic_summary` | — | event_id, filter, group_by, time_granularity, timezone_offset |

#### transaction

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/transaction/changeTransactionDetails` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/transaction/completeWithoutPayment` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/transaction/getInventoryForTransaction` | filterBy | — |
| GET | `/mgw/events/v1/transaction/getInventoryForTransactionForPrint` | filterBy, for_print, onground, with_redemption | — |
| POST | `/mgw/events/v1/transaction/issueWithoutPayment` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/transaction/markPrinted` | — | inventory_id |
| POST | `/mgw/events/v1/transaction/printPayload` | — | inventory_id |
| GET | `/mgw/events/v1/transaction/printableTicketList` | after_id, event_id, limit, search_key, search_value | — |
| POST | `/mgw/events/v1/transaction/redeemByShortcode` | — | inventories |
| POST | `/mgw/events/v1/transaction/redeemInventory` | — | inventories, return_inventories |
| GET | `/mgw/events/v1/transaction/resend` | shortcode | — |
| POST | `/mgw/events/v1/transaction/reviewVerification` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/transaction/updatePrintStatusForPrint` | — | caller-supplied object payload |

#### tv

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/tv/api/v1/events/engagements/{liveEventId}` | — | — |
| POST | `/mgw/events/v1/tv/api/v1/events/hms/start_recording/{liveEventId}` | — | room_id |
| PUT | `/mgw/events/v1/tv/api/v1/events/hms/stop_recording/{liveEventId}` | — | room_id |

#### user

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/user/addBackupContact` | — | caller-supplied object payload |
| PATCH | `/mgw/events/v1/user/edit` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/user/getInsiderToken` | — | — |
| GET | `/mgw/events/v1/user/getSignupById/{signupId}` | — | — |
| GET | `/mgw/events/v1/user/getSignupsForEvent` | eventId, limit, page, status | — |
| POST | `/mgw/events/v1/user/loginViaOTP` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/user/loginViaPaytm` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/user/logout` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/user/profile/{userId}` | — | — |
| POST | `/mgw/events/v1/user/profile/{userId}` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/user/requestnewpassword` | — | email |
| POST | `/mgw/events/v1/user/resetpassword` | — | email, hash, new_password |
| POST | `/mgw/events/v1/user/sendOTP` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/user/updatePwcTncStatus/{userId}` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/user/updateSignupStatus` | — | caller-supplied object payload |

#### util

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/util/cloudinary/signature` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/util/events/metrics` | caller-supplied query object | — |
| POST | `/mgw/events/v1/util/notification/template` | — | caller-supplied object payload |
| GET | `/mgw/events/v1/util/pincode/check` | pincode | — |
| POST | `/mgw/events/v1/util/sharing/generate-onelink` | — | event_id, fallback_to_web, og_description, og_image, og_title, slug, ttl, utm_campaign, utm_medium, utm_source |

#### validate

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/validate/phone_no` | — | phone_no |

#### venue

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/venue` | — | — |
| POST | `/mgw/events/v1/venue/search` | — | limit, name, skip |
| POST | `/mgw/events/v1/venue/similar` | — | <venue search payload> |

#### webhook

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/mgw/events/v1/webhook/{entityType}/{entityId}` | — | — |
| POST | `/mgw/events/v1/webhook/{entityType}/{entityId}` | — | webhooks |

#### zerp

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/zerp/getZerpContract` | — | caller-supplied object payload |

#### zoho-sign

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/mgw/events/v1/zoho-sign/getDocumentUrl` | — | caller-supplied object payload |
| POST | `/mgw/events/v1/zoho-sign/getRequestDetails` | — | caller-supplied object payload |

### api.edition.in — /merchant-events-gw/ (media/ticket assets/stats) (13)

#### events

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/merchant-events-gw/events/stats` | — | end_timestamp, event_ids, filter_map, filters, live_view, page_name, show_end_timestamp, show_start_timestamp, skip_dashboard_view, start_timestamp |
| POST | `/merchant-events-gw/events/stats/ticket-issuance-report` | — | event_ids, filter_map, page_name |
| POST | `/merchant-events-gw/events/stats/tickets-sold` | — | end_timestamp, event_ids, start_timestamp |

#### file_upload

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/merchant-events-gw/file_upload/copy-object` | — | caller-supplied object payload |
| POST | `/merchant-events-gw/file_upload/presigned-url` | — | caller-supplied object payload |

#### ticket_assets

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/merchant-events-gw/ticket_assets/artifact/initialise_upload` | — | event_id, ticket_type, type |
| POST | `/merchant-events-gw/ticket_assets/artifact/publish` | — | event_id, ticket_type, type |
| GET | `/merchant-events-gw/ticket_assets/artifact/version` | event_id, ticket_type, type, version_id | — |
| POST | `/merchant-events-gw/ticket_assets/bulk_upload/init` | — | event_id, manifest, ticket_type, type |
| POST | `/merchant-events-gw/ticket_assets/bulk_upload/publish` | — | event_id, manifest, ticket_type, type |
| GET | `/merchant-events-gw/ticket_assets/get_manifest` | — | — |
| GET | `/merchant-events-gw/ticket_assets/get_template` | slug | — |
| GET | `/merchant-events-gw/ticket_assets/print_state` | event_id, ticket_type | — |

### api.edition.in — /gw/ (utilities) (1)

#### qr

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/gw/qr` | format, type, value | — |

### api.edition.in — /merchant-gw/ (play stats) (1)

#### play

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| POST | `/merchant-gw/play/stats` | — | event_ids, filters, page_name, show_end_timestamp, show_start_timestamp, skip_dashboard_view |

### publish.district.in (1)

#### internal

| Method | Path | Query params | Body / payload |
|---|---|---|---|
| GET | `/internal/api/config.json` | — | — |

## Notes / caveats

- Path placeholders like `{brandId}`, `{eventId}`, `{itemId}` are inferred from usage; a few generic template params remain.)
- Body fields are listed where statically extractable from code; `caller-supplied ...` means the payload/query object is passed by the calling form/component and its shape lives in caller models, not hardcoded in the API wrapper.
- `www.district.in` is link-only in JS (`/policies/terms-of-service`, `/policies/privacy`).
- `stats.district.in` and `admin.district.in` are configured link/UI hosts; stats/admin API calls still go to `api.edition.in`.
- Third-party: Datadog RUM `/api/v2/{type}`, Sentry (`sentry.insider.in` DSN, disabled), Google Analytics, CleverTap, Google Maps, Paytm Money.