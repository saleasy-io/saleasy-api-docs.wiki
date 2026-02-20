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
      "company_name": "MoEngage Inc",
      "final_company_name": "MoEngage Inc",
      "key_country": "india",
      "key_city": "Bengaluru",
      "key_industry": "software",
      "type_of_funding_source": "mergers_acquisitions",
      "title": "MoEngage receives NCLT nod for reverse merger ahead of potential IPO",
      "deal_summary": "NCLT approved the reverse merger of MoEngage Inc (US) with MoEngage India Private Limited.",
      "deal_amount": 0,
      "deal_currency": "",
      "deal_size": "-",
      "date": "2026-01-30T13:30:59.990000",
      "website_url": "https://www.moengage.com",
      "news_url": "https://www.moneycontrol.com/news/business/startup/moengage-receives-nclt-nod-for-reverse-merger-ahead-of-potential-ipo-13800829.html/amp",
      "active": true,
      "createdAt": "2026-01-30T16:32:52.469Z"
    },
    {
      "_id": "697cddac3a415d16aca856ac",
      "company_name": "Eldeco Infrastructure and Properties",
      "final_company_name": "Eldeco Infrastructure and Properties Ltd",
      "cin": "U74899HR2000PLC043893",
      "key_country": "india",
      "key_city": "Haryana",
      "key_industry": "real estate",
      "type_of_funding_source": "ipo-ofs",
      "title": "Eldeco Infra Associated Power Structures 6 other firms get Sebi's nod to float IPO",
      "deal_summary": "Eldeco Infrastructure and Properties Ltd received Sebi approval for an IPO comprising a fresh issue of INR 800 crore and an offer for sale of up to INR 200 crore.",
      "funding_series": "IPO",
      "deal_amount": 8000000000,
      "deal_currency": "INR",
      "deal_size": "₹800 crore",
      "date": "2026-01-30T14:30:53",
      "website_url": "https://eldecogroup.com",
      "news_url": "https://www.theweek.in/wire-updates/business/2026/01/30/eldeco-infra-associated-power-structures-6-other-firms-get-sebis-nod-to-float-ipo.html",
      "active": true,
      "createdAt": "2026-01-30T16:32:52.469Z"
    }
  ]
}
```

---

## Definition

| Field | Type | Description | Example |
|-------|------|-------------|----------|
| `message` | `string` | API response message | `"Live Deals retrieved successfully."` |
| `data` | `array` | List of live deal objects | `[...]` |
| `_id` | `string` | Unique deal identifier | `"697cdd483a415d16aca856a0"` |
| `company_name` | `string` | Original company name | `"MoEngage Inc"` |
| `final_company_name` | `string` | Standardized company name | `"MoEngage Inc"` |
| `cin` | `string` | Company Identification Number (if available) | `"U74899HR2000PLC043893"` |
| `key_country` | `string` | Country of the company | `"india"` |
| `key_city` | `string` | City of operation | `"Bengaluru"` |
| `key_industry` | `string` | Primary industry | `"software"` |
| `type_of_funding_source` | `string` | Type of funding or transaction | `"ipo-ofs"` |
| `title` | `string` | Deal headline | `"MoEngage receives NCLT nod..."` |
| `deal_summary` | `string` | Summary of the deal | `"IPO comprising fresh issue..."` |
| `funding_series` | `string` | Funding stage (if applicable) | `"IPO"` |
| `deal_amount` | `number` | Numeric deal amount | `8000000000` |
| `deal_currency` | `string` | Currency of deal | `"INR"` |
| `deal_size` | `string` | Human-readable deal size | `"₹800 crore"` |
| `date` | `string (ISO)` | Deal announcement date | `"2026-01-30T14:30:53"` |
| `website_url` | `string` | Company website | `"https://eldecogroup.com"` |
| `news_url` | `string` | Source article URL | `"https://www.theweek.in/..."` |
| `active` | `boolean` | Indicates if deal is active | `true` |
| `createdAt` | `string (ISO)` | Record creation timestamp | `"2026-01-30T16:32:52.469Z"` |

