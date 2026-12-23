



**USER - 1 takshap@wearehackerone.com

```
[user object]
├── user_id: 6b16d319968d150ecdde59ac 
└── user 
	├── _id: 6b16d319968d150ecdde59ac (matches root.user_id) 
	├── acl_role_id: 539ffbe7e8883623584e8561 (role: "user") 
	├── email / normalized_email: takshap@wearehackerone.com 
	├── first_name: Jaat_mind 
	├── last_name: Mind 
	├── country_code: "91" 
	├── stashes 
	│ └── [0]: 57ad8148cf6148003166323d (stash ID) 
	├── followed: [] (empty reference array) 
	└── additional_info (field keys only; no personal values provided) 
		├── [0].name: date_of_birth 
		├── [1].name: gender 
		└── [2].name: location
```










**USER - 2 takshap+1@wearehackerone.com

```
[user object tree(1)]
├── user_id: 6b181e2c76cc0dfa85471d3f 
└── user 
	├── _id: 6b181e2c76cc0dfa85471d3f (matches root.user_id) 
	├── acl_role_id: 539ffbe7e8883623584e8561 (role: "user") 
	├── email / normalized_email: takshap+1@wearehackerone.com 
	├── country_code: "91"
	├── stashes 
	│ └── [0]: 57ad8148cf6148003166323d (Stash ObjectId) 
	├── followed: [] (Empty reference array) 
	└── additional_info (Field keys) 
		├── [0].name: date_of_birth 
		├── [1].name: gender 
		└── [2].name: location```
		
```




*notes: the acl_role_id is the id for account role like user role has same id for all 




```
[event object and sub objects of events]

[event object tree(2)]
├── event_id: 6b16deeb297eeb07f2f848e9 🆔 Event ObjectId 
└── event
	├── slug: 26b9ce4e-1176-42c7-a525-1e5362aeee42 🆔 UUID 
	├── category_id: 539ff9f2e8883623584e8554 🔗 Category 
	├── group_id: 539ff9f2e8883623584e8554 🔗 Group (same as category_id)
	├── created_by: 6b16d319968d150ecdde59ac 👤 User ObjectId (creator) 
	├── last_modified_by: 6b16d319968d150ecdde59ac 👤 User ObjectId (same user) 
	├── secret_key: WU8Wkm9oujzOEaQJh63zhNU31TaX8xkS 🔑 SENSITIVE 
	├── cover_image: .../01M98NDC3M24D2MB52GDNVJS7E.jpg 🆔 ULID in asset URL 
	├── z_city_id: "0" 🔗 City ref 
	├── z_country_id: "1" 🔗 Country ref 
	├── city: "Mathura" 📍 
	├── parent_event_ids: [] ⚠️ would hold Event IDs 
	├── required_reward_campaign_ids: [] ⚠️ would hold Campaign IDs 
	├── bcc_tickets_to: [] ⚠️ would hold emails 
	├── daily_export_subscriber: [] ⚠️ would hold emails 
	├── organiser_poc: [] ⚠️ would hold contact PII 
	├── pocs: [] ⚠️ would hold contact PII 
	├── webhooks: [] ⚠️ would hold URLs/secrets 
	├── communities: [] ⚠️ would hold Community IDs 
	├── event_default_pickup_pin: "" ⚠️ pincode 
	├── eventChangelogs: [] ⚠️ would hold user IDs of editors 
	├── venues[0] → Venue object (tree 3) 
	├── country → Country object (tree 7) 
	└── (nested config objects, values (## Non PII or unimportant ))



[venue  tree(3)]
├── id: 6b16deeb297eeb07f2f848ee 🆔 Venue ObjectId 
├── place_id: ChIJ8cG8-G5xczkRfIZmj6pQPtg 🆔 Google Place ID 
├── name: "281001, Bhuteshwar Rd, near Bhuteshwar Temple" 📍 
├── address: "...Geeta Enclave, Mathura, UP 281001, India" 📍 
├── city: "Mathura" 📍 
├── geolocation 📍 
│ ├── latitude: 27.4993389 
│ └── longitude: 77.6683611 
└── shows[0] → Show object (tree 4)


[show tree(4)]
├── _id: 6b16deeb297eeb07f2f84903 🆔 Show ObjectId 
├── id: 6b16deeb297eeb07f2f84903 🆔 (duplicate of _id) 
├── show_id_v2: 36972977 🆔 Numeric, likely sequential 
├── start_utc_timestamp: 1796704200 
├── end_utc_timestamp: 1796707800 
├── seats_svg: "" ⚠️ would hold seat map 
└── items_for_sale[0] → Item group object (tree 5)


[item_group tree(5)]
├── _id: 6b16deeb297eeb07f2f84904 🆔 Item group ObjectId 
├── id: 6b16deeb297eeb07f2f84904 🆔 (duplicate) 
├── name: "Tickets" 
├── seats_vendor: "seats_io" third-party integration 
├── item_group_image: "" 
├── perks: [] 
├── gallery: [] 
└── items[0] → Item object (tree 6)


[item tree(6)]
├── _id: 6b16deeb297eeb07f2f848fb 🆔 Item ObjectId 
├── id: 6b16deeb297eeb07f2f848fb 🆔 (duplicate) 
├── show_id: 6b16deeb297eeb07f2f84903 🔗 Show 
├── parent 
│ ├── parent_type: "event" 
│ └── parent_id: 6b16deeb297eeb07f2f848e9 🔗 Event 
├── slug: e4ad880b-fd58-4f67-9986-787748e645ab 🆔 UUID 
├── sku: 42fec16e-a9ee-443c-9204-1453628f0df2 🆔 UUID 
├── created_by: 6b16d319968d150ecdde59ac 👤 User ObjectId 
├── last_modified_by: 6b16d319968d150ecdde59ac 👤 User ObjectId 
├── rewards: [] ⚠️ would hold Reward IDs 
├── prerequisites: [] ⚠️ would hold Item IDs 
├── required_reward_campaign_ids: [] ⚠️ Campaign IDs 
├── unlock_items: [] ⚠️ Item IDs 
├── addon_items / inventory_addons / conditional_addons: [] ⚠️ Item IDs 
├── unlock_url_params: [] ⚠️ 
├── item_params / inventory_params: [] ⚠️ 
├── inventory_config_effects: [] ⚠️ 
└── services: [] ⚠️



[country tree(7)]
├── _id: 67fceccb27545d67b952e0bc 🆔 Country ObjectId 
├── id: 67fceccb27545d67b952e0bc 🆔 (duplicate) 
├── z_country_id: "1" 🔗 Internal ref 
├── isd_code: "91" phone country code 
├── name: "India" 
├── currency: "INR" 
├── timezone: "Asia/Kolkata" 
├── tax: [] ⚠️ 
└── levies: [] ⚠️


## Non PII or unimportant 
advance_payment_reservation_flow → only booleans 
order_reschedule_config → only boolean 
order_upgrade_config → only boolean 
delivery_restrictions → pincode: [] ⚠️ 
lineup_config → lineup_order: [] ⚠️ 
inventory_configuration → only booleans 
min_convenience_fee → categories: [] ⚠️, percentage: 0.07 
eventChangelogConfig → only booleans 
item.ticket_sales_end → time / type / strategy 
tax_exempt_config / payout_config → {} ⚠️ would hold financial or tax details scheduled_posts → facebook: [] / twitter: [] ⚠️
```





**Notes:


1. the acl_role_id is the id for account role like user role has same id for all 
2. the event object  id and sub object ids 
```
6b16deeb 297eeb07f2 f848e9 ← Event 
6b16deeb 297eeb07f2 f848ee ← Venue 
6b16deeb 297eeb07f2 f848fb ← 
Item 6b16deeb 297eeb07f2 f84903 ← Show 
6b16deeb 297eeb07f2 f84904 ← Item group 
└───┬──┘ └────┬───┘ └─┬──┘ 
timestamp   random  counter 
(Unix time)(per-process)(incrementing)
```
