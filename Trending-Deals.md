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
| 1 | Deal types | `all` | `all`, or several types joined with `\|` (e.g. `mergers_acquisitions\|leadership_change`) |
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

```json
{
  "message": "Live Deals retrieved successfully.",
  "data": {
    "count": 1048,
    "list": [
      {
        "_id": "697cdd483a415d16aca856a0",
        "cin": "",
        "reference_id": "697cdcde3a415d16aca85688",
        "company_name": "MoEngage Inc",
        "final_company_name": "MoEngage Inc",
        "key_country": "india",
        "key_city": "Bengaluru",
        "key_industry": "software",
        "type_of_funding_source": "mergers_acquisitions",
        "title": "MoEngage receives NCLT nod for reverse merger ahead of potential IPO",
        "date": "2026-01-30T13:30:59.990000",
        "snippet": "The National Company Law Tribunal's (NCLT's) Bengaluru Bench has approved the amalgamation of US-based Software-as-a-Service firm MoEngage Inc with MoEngage...",
        "website_url": "https://www.moengage.com",
        "website_summary": "MoEngage is an insights-led, cross-channel customer engagement platform serving 1,350+ global brands with AI-driven personalization and analytics.",
        "news_url": "https://www.moneycontrol.com/news/business/startup/moengage-receives-nclt-nod-for-reverse-merger-ahead-of-potential-ipo-13800829.html/amp",
        "deal_summary": "The National Company Law Tribunal approved the reverse merger of MoEngage Inc (US) with MoEngage India Private Limited.",
        "deal_size": "-",
        "funding_series": "",
        "deal_amount": 0,
        "deal_currency": "",
        "deal_people": [],
        "deal_investor": [],
        "active": true,
        "createdAt": "2026-01-30T16:32:52.469Z",

        "people_name": "**********",
        "people_position": "**********",
        "people_city": "**********",
        "people_email": "**********",
        "people_phone": "**********",
        "people_url": "**********",
        "people_company_name": "**********",
        "people_company_url": "**********",
        "people_din": "**********",

        "people_name_cfo": "**********",
        "people_position_cfo": "**********",
        "people_city_cfo": "**********",
        "people_email_cfo": "**********",
        "people_phone_cfo": "**********",
        "people_url_cfo": "**********",
        "people_din_cfo": "**********"
      }
    ]
  }
}
```

---

## Definition

| Field | Type | Description |
|-------|------|-------------|
| `message` | `string` | API response message |
| `data` | `object` | Result object |
| `data.count` | `number` | Total number of deals matching the filters (not just this page). Total pages = `ceil(count / page_size)` |
| `data.list` | `array` | Live deal objects for the requested page |
| `_id` | `string` | Unique deal ID |
| `cin` | `string` | Company Identification Number |
| `reference_id` | `string` | Internal reference ID |
| `company_name` | `string` | Original company name |
| `final_company_name` | `string` | Standardized company name |
| `key_country` | `string` | Country |
| `key_city` | `string` | City |
| `key_industry` | `string` | Industry |
| `type_of_funding_source` | `string` | Deal type |
| `title` | `string` | Deal headline |
| `date` | `string (ISO)` | Deal announcement date |
| `snippet` | `string` | News snippet |
| `website_url` | `string` | Company website |
| `website_summary` | `string` | Company description |
| `news_url` | `string` | Source article |
| `deal_summary` | `string` | Deal summary |
| `deal_size` | `string` | Human-readable amount |
| `funding_series` | `string` | Funding stage |
| `deal_amount` | `number` | Numeric amount |
| `deal_currency` | `string` | Currency |
| `deal_people` | `array` | Key people involved |
| `deal_investor` | `array` | Investors involved |
| `active` | `boolean` | Active status |
| `createdAt` | `string (ISO)` | Record creation timestamp |
| `people_*` | `string` | Enriched CEO / key contact details |
| `people_*_cfo` | `string` | Enriched CFO contact details |