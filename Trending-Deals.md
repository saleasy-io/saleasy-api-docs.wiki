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
      "founders_promotors": {
        "promoters": [],
        "founders": [
          {
            "name": "Ravi Dodda",
            "designation": "Co-founder and CEO",
            "din": ""
          },
          {
            "name": "Yashwanth Kumar",
            "designation": "Founder and CTO",
            "din": ""
          }
        ],
        "ceo": "Ravi Dodda",
        "cfo": "Narasimha Reddy"
      },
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
      "people_din_cfo": "**********",
      "active": true,
      "createdAt": "2026-01-30T16:32:52.469Z"
    }
  ]
}
```

---

## Additional People Fields Definition

| Field | Type | Description |
|--------|------|------------|
| `people_name` | `string` | Enriched CEO / key person name |
| `people_position` | `string` | Designation of the person |
| `people_city` | `string` | City of the person |
| `people_email` | `string` | Email address (masked if restricted) |
| `people_phone` | `string` | Phone number (masked if restricted) |
| `people_url` | `string` | LinkedIn / profile URL |
| `people_company_name` | `string` | Associated company name |
| `people_company_url` | `string` | Company LinkedIn / website URL |
| `people_din` | `string` | Director Identification Number |
| `people_name_cfo` | `string` | CFO name |
| `people_position_cfo` | `string` | CFO designation |
| `people_city_cfo` | `string` | CFO city |
| `people_email_cfo` | `string` | CFO email |
| `people_phone_cfo` | `string` | CFO phone |
| `people_url_cfo` | `string` | CFO profile URL |
| `people_din_cfo` | `string` | CFO DIN |

