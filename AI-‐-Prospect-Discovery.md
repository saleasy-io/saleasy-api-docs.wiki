# POST `/api/v1/eapi/prospectdiscovery`

Searches for prospects using a natural-language query.

## Input

```http
POST {{base_url}}/api/v1/eapi/prospectdiscovery
```

```json
{
  "nlQuery": "find affluense employee"
}
```

---

## Output

```json
{
  "message": "Your filter criteria have been successfully applied. The results are now refined to match your preferences",
  "data": {
    "organisationId": "659670e99090dd8017232b4d",
    "ownedBy": "659e450bf2d68604aef38800",
    "name": "find affluense employee",
    "people": [
      {
        "people_id": "6981ecdffae03d809c96d4ae",
        "req_source": "linkedin",
        "avatar": "https://media.licdn.com/profile-image.jpg",
        "name": "Mohit Kumar Pal",
        "position": "Software Engineer - Affluense",
        "name_company": "Affluense",
        "city": "Noida, Uttar Pradesh, India",
        "company_size_company": "2-10 employees",
        "industries_company": "Technology, Information and Internet",
        "networth": "",
        "wealth_signal": false
      }
    ]
  }
}
```

---

## Input Definition

| Field | Type | Required | Description | Example |
|---|---|---:|---|---|
| `nlQuery` | `string` | Yes | Natural-language query used to search and filter prospects | `"find affluense employee"` |

---

## Output Definition

| Field | Type | Description | Example |
|---|---|---|---|
| `message` | `string` | API response message | `"Your filter criteria have been successfully applied..."` |
| `data` | `object` | Container for the search details and matching prospects | `{...}` |
| `data.organisationId` | `string` | Organisation ID associated with the request | `"659670e99090dd8017232b4d"` |
| `data.ownedBy` | `string` | ID of the user who initiated or owns the search | `"659e450bf2d68604aef38800"` |
| `data.name` | `string` | Natural-language query submitted by the user | `"find affluense employee"` |
| `data.people` | `array` | List of prospects matching the query | `[{...}]` |
| `data.people[].people_id` | `string` | Unique prospect ID | `"6981ecdffae03d809c96d4ae"` |
| `data.people[].req_source` | `string` | Source from which the prospect was identified | `"linkedin"` |
| `data.people[].avatar` | `string` | Prospect profile image URL | `"https://media.licdn.com/profile-image.jpg"` |
| `data.people[].name` | `string` | Prospect's full name | `"Mohit Kumar Pal"` |
| `data.people[].position` | `string` | Prospect's current job title | `"Software Engineer - Affluense"` |
| `data.people[].name_company` | `string` | Prospect's current company | `"Affluense"` |
| `data.people[].city` | `string` | Prospect's location | `"Noida, Uttar Pradesh, India"` |
| `data.people[].company_size_company` | `string` | Employee-size range of the prospect's company | `"2-10 employees"` |
| `data.people[].industries_company` | `string` | Industry associated with the prospect's company | `"Technology, Information and Internet"` |
| `data.people[].networth` | `string` | Estimated net-worth information, when available | `"10Cr+"` |
| `data.people[].wealth_signal` | `boolean` | Indicates whether a wealth signal was found | `false` |

---

## Success Response

```http
200 OK
```