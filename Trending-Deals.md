# GET `/api/v1/eapi/livedeals`

## Input

```
GET {{base_url}}/api/v1/eapi/livedeals
```

---

## Output

```json
{
  "message": "Live Deals retrieved successfully.",
  "data": [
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
```

---

## Definition

| Field | Type | Description |
|-------|------|-------------|
| `message` | `string` | API response message |
| `data` | `array` | List of live deal objects |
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

