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
      "founders_promotors": {
        "promoters": [
          {
            "name": "Pankaj Bajaj",
            "designation": "Managing Director",
            "din": ""
          },
          {
            "name": "Ranjit Khattar",
            "designation": "",
            "din": ""
          }
        ],
        "founders": [
          {
            "name": "S.K. Garg",
            "designation": "Founder",
            "din": ""
          }
        ],
        "ceo": "Manish Jaiswal",
        "cfo": ""
      },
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
| `cin` | `string` | Company Identification Number | `"U74899HR2000PLC043893"` |
| `key_country` | `string` | Country of company | `"india"` |
| `key_city` | `string` | City | `"Bengaluru"` |
| `key_industry` | `string` | Primary industry | `"software"` |
| `type_of_funding_source` | `string` | Funding / transaction type | `"ipo-ofs"` |
| `title` | `string` | Deal headline | `"MoEngage receives NCLT nod..."` |
| `deal_summary` | `string` | Deal summary | `"IPO comprising fresh issue..."` |
| `funding_series` | `string` | Funding stage | `"IPO"` |
| `deal_amount` | `number` | Numeric deal value | `8000000000` |
| `deal_currency` | `string` | Currency | `"INR"` |
| `deal_size` | `string` | Human-readable amount | `"₹800 crore"` |
| `founders_promotors` | `object` | Founders and promoter details | `{...}` |
| `founders_promotors.promoters` | `array` | Promoter list | `[{ name, designation, din }]` |
| `founders_promotors.founders` | `array` | Founder list | `[{ name, designation, din }]` |
| `founders_promotors.ceo` | `string` | CEO name | `"Ravi Dodda"` |
| `founders_promotors.cfo` | `string` | CFO name | `"Narasimha Reddy"` |
| `active` | `boolean` | Indicates if deal is active | `true` |
| `createdAt` | `string (ISO)` | Record creation timestamp | `"2026-01-30T16:32:52.469Z"` |

