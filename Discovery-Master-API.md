# GET `/api/v1/eapi/campaign/filters`

## Input

```
GET {{base_url}}/api/v1/eapi/campaign/filters
```

---

## Output

```json
{
  "message": "Campaign filters fetched successfully",
  "data": {
    "size": [],
    "country": [],
    "industry": [],
    "designation": [],
    "department": [],
    "icp": [],
    "networth": [],
    "industry_intent": [],
    "myuploads": false,
    "intent": [],
    "funding": [],
    "revenue": [],
    "campaigns": [],
    "age": [],
    "salary": [],
    "company_revenue": [],
    "networth_group": []
  }
}
```

---

## Definition

| Field | Type | Description | Example |
|------|------|-------------|---------|
| `message` | `string` | API response message | `"Campaign filters fetched successfully"` |
| `data` | `object` | Container for all campaign filters | `{...}` |
| `size` | `array` | Company size filter | `["1-10", "11-50"]` |
| `country` | `array` | Country filter | `["india", "usa"]` |
| `industry` | `array` | Industry filter | `["software", "fintech"]` |
| `designation` | `array` | Job designation filter | `["CEO", "CTO"]` |
| `department` | `array` | Department filter | `["Engineering", "Finance"]` |
| `icp` | `array` | Ideal Customer Profile filter | `["Enterprise", "SMB"]` |
| `networth` | `array` | Individual net worth filter | `["10Cr+"]` |
| `industry_intent` | `array` | Industry intent signals | `["AI", "Cloud"]` |
| `myuploads` | `boolean` | Filter based on user uploads | `true` |
| `intent` | `array` | Buying / engagement intent | `["high"]` |
| `funding` | `array` | Funding stage filter | `["Series A"]` |
| `revenue` | `array` | Revenue range filter | `["100Cr+"]` |
| `campaigns` | `array` | Campaign IDs (max 10) | `["cmp_123"]` |
| `age` | `array` | Age range filter | `["35-45"]` |
| `salary` | `array` | Salary range filter | `["50L+"]` |
| `company_revenue` | `array` | Company revenue filter | `["500Cr+"]` |
| `networth_group` | `array` | Net worth segmentation group | `["HNWI"]` |

