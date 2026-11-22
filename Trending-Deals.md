# GET `/api/v1/eapi/livedeals/{filters}`

## Input

```
GET {{base_url}}/api/v1/eapi/livedeals/{filters}
```

`{filters}` is a single comma-separated value. Keep the order exactly as shown and do not remove any comma. Leave a position empty if you do not need it.

**Example**

```
GET {{base_url}}/api/v1/eapi/livedeals/all,2026-01-30,2026-11-30,all,,,,,,1,50
```

| # | Field | Example | Description |
|---|-------|---------|-------------|
| 1 | Deal types | `all` | `all`, or several types joined with `\|` (e.g. `funding\|leadership_change`) |
| 2 | Start date | `2026-01-30` | Format `YYYY-MM-DD` |
| 3 | End date | `2026-11-30` | Format `YYYY-MM-DD`. Date range cannot exceed 24 months |
| 4 | Deal size | `all` | `all`, or a range such as `10-50` |
| 5 | Search text | *(empty)* | Leave empty for no search. Do not use commas in the text |
| 6 | Reserved | *(empty)* | Leave blank |
| 7 | Reserved | *(empty)* | Leave blank |
| 8 | Reserved | *(empty)* | Leave blank |
| 9 | Reserved | *(empty)* | Leave blank |
| 10 | Page number | `1` | Optional. Starts at 1 |
| 11 | Page size | `50` | Optional. Maximum 100 |

### Pagination

- Send page number and page size together. If you send neither, the first 500 deals are returned.
- Page size cannot be more than 100. A larger value returns the error `Page size cannot exceed 100`.
- To get the next page, increase the page number, e.g. `...,,,,,,2,50`.
- A page beyond the last page returns an empty `list` with no error.

### Search

Search text is split into words, and every word must match. It looks at the company name, industry, city, deal summary, seller name and CIN. When search text is used, `count` is capped at 5000.

---

## Output

Personal data (names, emails, phone numbers, DIN, city and profile links of individuals) is shown as `***` in this example.

```json
{
  "message": "Live Deals retrieved successfully.",
  "data": {
    "count": 5595,
    "list": [
      {
        "_id": "6b018fb22cee8bb4ca63f6ea",
        "wealth_manager_relevance_score": 65,
        "founders_promotors": {
          "promoters": [],
          "founders": [
            {
              "name": "***",
              "designation": "Founder & CEO",
              "company_name": "Celcius Logistics Solutions Pvt Ltd",
              "entity_type": "individual"
            },
            {
              "name": "***",
              "designation": "Founder",
              "company_name": "Celcius Logistics Solutions Pvt Ltd",
              "entity_type": "individual"
            },
            {
              "name": "***",
              "designation": "Founder",
              "company_name": "Celcius Logistics Solutions Pvt Ltd",
              "entity_type": "individual"
            }
          ],
          "investors": [
            {
              "name": "IvyCap Ventures",
              "designation": "",
              "company_name": "IvyCap Ventures",
              "entity_type": "company"
            },
            {
              "name": "Omnivore",
              "designation": "",
              "company_name": "Omnivore",
              "entity_type": "company"
            },
            {
              "name": "Eurazeo",
              "designation": "",
              "company_name": "Eurazeo",
              "entity_type": "company"
            },
            {
              "name": "Centricity",
              "designation": "",
              "company_name": "Centricity",
              "entity_type": "company"
            }
          ],
          "all_people_involved": [
            {
              "name": "***",
              "indian_origin_name": "yes",
              "designation": "Founder & CEO",
              "company_name": "Celcius Logistics Solutions Pvt Ltd",
              "entity_type": "individual",
              "user_type": "founder"
            },
            {
              "name": "***",
              "indian_origin_name": "yes",
              "designation": "Founder",
              "company_name": "Celcius Logistics Solutions Pvt Ltd",
              "entity_type": "individual",
              "user_type": "founder"
            },
            {
              "name": "***",
              "indian_origin_name": "yes",
              "designation": "Founder",
              "company_name": "Celcius Logistics Solutions Pvt Ltd",
              "entity_type": "individual",
              "user_type": "founder"
            },
            {
              "name": "***",
              "indian_origin_name": "yes",
              "designation": "Chief Financial Officer",
              "company_name": "Celcius Logistics Solutions Pvt Ltd",
              "entity_type": "individual",
              "user_type": "executive"
            },
            {
              "name": "IvyCap Ventures",
              "indian_origin_name": "no",
              "designation": "Investor",
              "company_name": "IvyCap Ventures",
              "entity_type": "company",
              "user_type": "investor"
            },
            {
              "name": "Omnivore",
              "indian_origin_name": "no",
              "designation": "Investor",
              "company_name": "Omnivore",
              "entity_type": "company",
              "user_type": "investor"
            },
            {
              "name": "Eurazeo",
              "indian_origin_name": "no",
              "designation": "Investor",
              "company_name": "Eurazeo",
              "entity_type": "company",
              "user_type": "investor"
            },
            {
              "name": "Centricity",
              "indian_origin_name": "no",
              "designation": "Investor",
              "company_name": "Centricity",
              "entity_type": "company",
              "user_type": "investor"
            }
          ],
          "ceo": "***",
          "cfo": "***",
          "company_name": "Celcius Logistics",
          "company_location_city": "[]",
          "company_location_country": "India",
          "company_legal_name": "Celcius Logistics Solutions Pvt Ltd"
        },
        "cin": "U63030MH2020PTC341666",
        "reference_id": "6b018f762cee8bb4ca63f6d9",
        "final_market_cap": 0,
        "key_country": "india",
        "company_name": "Celcius Logistics",
        "final_company_name": "Celcius Logistics",
        "news_url": "https://inc42.com/buzz/exclusive-celcius-logistics-eyes-%e2%82%b9100-cr-to-expand-cold-chain-network/",
        "title": "Exclusive: Celcius Logistics Eyes ₹100 Cr To Expand Cold Chain Network",
        "date": "2026-11-21T12:30:50.709579+00:00",
        "snippet": "Exclusive: Celcius Logistics Eyes ₹100 Cr To Expand Cold Chain Network",
        "website_url": "https://in.linkedin.com",
        "type_of_funding_source": "funding",
        "website_summary": "",
        "website_legal_name": "",
        "deal_summary": "Cold-chain logistics provider Celcius Logistics is in advanced talks to raise ₹100 Cr in a Pre-Series C funding round from existing investors IvyCap Ventures, Omnivore, and Eurazeo, alongside new investor Centricity. The proposed round is expected to comprise both equity and debt to expand its cold chain network and technology infrastructure.",
        "published_date": "2026-11-21",
        "deal_size": "₹100 Cr",
        "funding_series": "Pre-Series C",
        "stake_percentage": 0,
        "is_story_event": "event",
        "deal_amount": 1000000000,
        "deal_currency": "INR",
        "deal_seller_name": "CELCIUS LOGISTICS SOLUTIONS PRIVATE LIMITED",
        "deal_buyer_name": "IvyCap Ventures, Omnivore, Eurazeo, Centricity",
        "deal_people": [
          "***",
          "***",
          "***"
        ],
        "deal_investor": [
          "IvyCap Ventures",
          "Omnivore",
          "Eurazeo",
          "Centricity"
        ],
        "deal_bankers": [],
        "key_industry": "Logistics & Transportation",
        "key_city": "Thane",
        "exclusive_deal": 1,
        "active": true,
        "createdAt": "2026-11-21T12:33:03.889Z",
        "updatedAt": "2026-11-21T17:43:34.805Z",
        "deal_notes": "ok",
        "document_url": "",
        "people_name": "***",
        "people_position": "CEO",
        "people_city": "***",
        "people_email": "***",
        "people_phone": "***",
        "people_company_name": "Celcius Logistics",
        "people_din": "***",
        "people_name_cfo": "***",
        "people_position_cfo": "Chief Financial Officer - Celcius Logistics Solutions Pvt Ltd",
        "people_city_cfo": "***",
        "people_email_cfo": "***",
        "people_phone_cfo": "***",
        "people_url_cfo": "***",
        "people_din_cfo": "***",
        "search_string": "",
        "extracted_news": "",
        "key_stakeholders": [
          {
            "name": "***",
            "din": "***",
            "email": "***",
            "phone": "***",
            "city": "***",
            "position": "CEO",
            "appointment_date": "2025-05-12"
          },
          {
            "name": "***",
            "din": "***",
            "email": "***",
            "phone": "***",
            "city": "***",
            "position": "Founders / Founder",
            "appointment_date": "2020-07-10"
          }
        ],
        "just_in": false,
        "deal_size_actual": "100",
        "shared": true
      }
    ]
  }
}
```

---

## Definition

### Response

| Field | Type | Description |
|-------|------|-------------|
| `message` | `string` | API response message |
| `data.count` | `number` | Total number of deals matching the filters (not just this page). Total pages = `ceil(count / page_size)` |
| `data.list` | `array` | Live deal objects for the requested page |

### Deal

| Field | Type | Description |
|-------|------|-------------|
| `_id` | `string` | Unique deal ID |
| `reference_id` | `string` | Internal reference ID |
| `cin` | `string` | Company Identification Number |
| `company_name` | `string` | Company name as taken from the news item |
| `final_company_name` | `string` | Standardized company name |
| `key_country` | `string` | Country |
| `key_city` | `string` | City |
| `key_industry` | `string` | Industry |
| `type_of_funding_source` | `string` | Deal type |
| `funding_series` | `string` | Funding stage |
| `title` | `string` | Deal headline |
| `snippet` | `string` | News snippet |
| `deal_summary` | `string` | Deal summary |
| `news_url` | `string` | Source article |
| `date` | `string (ISO)` | Deal announcement date |
| `published_date` | `string (YYYY-MM-DD)` | Date the news was published |
| `website_url` | `string` | Company website |
| `website_summary` | `string` | Company description |
| `website_legal_name` | `string` | Legal name found on the company website |
| `deal_size` | `string` | Human-readable amount |
| `deal_size_actual` | `string` | Deal size as a number (in crore for India) |
| `deal_amount` | `number` | Numeric amount |
| `deal_currency` | `string` | Currency |
| `stake_percentage` | `number` | Stake percentage involved in the deal |
| `deal_seller_name` | `string` | Seller / issuing company |
| `deal_buyer_name` | `string` | Buyer(s) / investor(s), comma separated |
| `deal_people` | `array` | Key people involved |
| `deal_investor` | `array` | Investors involved |
| `deal_bankers` | `array` | Bankers / advisors involved |
| `final_market_cap` | `number` | Company market capitalisation (`0` when not available) |
| `wealth_manager_relevance_score` | `number` | Relevance score of the deal for wealth managers |
| `is_story_event` | `string` | Whether the item is a story or an event |
| `just_in` | `boolean` | `true` for very recent deals |
| `shared` | `boolean` | `true` when the profile is unlocked, so contact details are returned unmasked |
| `active` | `boolean` | Active status |
| `createdAt` | `string (ISO)` | Record creation timestamp |
| `updatedAt` | `string (ISO)` | Last update timestamp |
| `exclusive_deal`, `deal_notes`, `document_url`, `search_string`, `extracted_news` | `mixed` | Internal fields, can be ignored |

### Key contact and CFO (flat fields)

| Field | Type | Description |
|-------|------|-------------|
| `people_name`, `people_position`, `people_city` | `string` | Key contact (CEO) name, position and city |
| `people_email`, `people_phone` | `string` | Key contact email and phone |
| `people_company_name` | `string` | Key contact's company |
| `people_din` | `string` | Key contact DIN |
| `people_name_cfo`, `people_position_cfo`, `people_city_cfo` | `string` | CFO name, position and city |
| `people_email_cfo`, `people_phone_cfo` | `string` | CFO email and phone. Multiple values are returned as one comma-separated string |
| `people_url_cfo` | `string` | CFO profile link |
| `people_din_cfo` | `string` | CFO DIN |

### `key_stakeholders` (array of objects)

| Field | Type | Description |
|-------|------|-------------|
| `name` | `string` | Person's name |
| `din` | `string` | Director Identification Number |
| `email` | `string` | Email |
| `phone` | `string` | Phone |
| `city` | `string` | City |
| `position` | `string` | Position / designation |
| `appointment_date` | `string (YYYY-MM-DD)` | Date of appointment |

### `founders_promotors` (object)

| Field | Type | Description |
|-------|------|-------------|
| `founders`, `promoters`, `investors` | `array` | People or companies, each with `name`, `designation`, `company_name`, `entity_type` |
| `all_people_involved` | `array` | Everyone linked to the deal. Adds `indian_origin_name` (`yes` / `no`) and `user_type` (`founder`, `executive`, `investor`, ...) |
| `ceo`, `cfo` | `string` | Names of the CEO and CFO |
| `company_name`, `company_legal_name` | `string` | Company name and legal name |
| `company_location_city`, `company_location_country` | `string` | Company location |

### Masking

Personal fields are masked as `***` in this document only. In live responses, contact fields are masked until the profile is unlocked for your account.