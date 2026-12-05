GET {{base_url}}/api/v1/eapi/enrichment/history

# Authentication

Send the token returned by `/api/v1/apilogin` in the request headers.

| **Header**      | **Required** | **Value**        |
|-----------------|--------------|------------------|
| `Authorization` | Yes          | `Bearer <token>` |

# Input

No request body or query parameters.

```
GET {{base_url}}/api/v1/eapi/enrichment/history
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

# Output

```json
{
    "message": "Enrichment history retrieved successfully.",
    "data": [
        {
            "request_name": "JaneDoe-20261204124712",
            "uid": "6b12b6511a913e20a22e4849",
            "created_at": "04 Dec 2026, 06:17 pm",
            "created_by": "John Smith",
            "name": "jane doe",
            "company_name": "acme industries limited",
            "email": "jane.doe@example.com",
            "phone": "+919800000000",
            "address": "",
            "entity_name": "",
            "official_identifier": "00041197",
            "cin": "",
            "industry": "",
            "source": "profile-enrichment-contact",
            "linkedin_url": "",
            "people_url": "https://app.affluense.ai/openprofile/6b12b6511a913e20a22e4849|XXXXXX",
            "phone_source": "",
            "email_source": "",
            "pan_source": "",
            "networth_calculation": "",
            "about_more": "",
            "about_more_company": ""
        }
    ]
}
```

# Definition

| **Field**                    | **Type**  | **Purpose**                                                              | **Sample**                                      |
|------------------------------|-----------|--------------------------------------------------------------------------|-------------------------------------------------|
| `message`                    | `string`  | Response message indicating request status                               | `"Enrichment history retrieved successfully."`  |
| `data`                       | `array`   | List of enrichment requests made by the organisation, latest first       |                                                 |
| `data[].request_name`        | `string`  | Request label: person's name + request timestamp (`YYYYMMDDHHmmss`, UTC) | `JaneDoe-20261204124712`                        |
| `data[].uid`                 | `string`  | Unique ID of the enriched profile                                        | `6b12b6511a913e20a22e4849`                      |
| `data[].created_at`          | `string`  | Date and time the request was made (`DD Mon YYYY, hh:mm am/pm`, IST)     | `04 Dec 2026, 06:17 pm`                         |
| `data[].created_by`          | `string`  | Name of the user who made the request                                    | `John Smith`                                    |
| `data[].name`                | `string`  | Name of the enriched person (lowercase)                                  | `jane doe`                                      |
| `data[].company_name`        | `string`  | Company associated with the person (lowercase)                           | `acme industries limited`                       |
| `data[].email`               | `string`  | Email address found for the person                                       | `jane.doe@example.com`                          |
| `data[].phone`               | `string`  | Phone number found for the person, with country code                     | `+919800000000`                                 |
| `data[].address`             | `string`  | Address of the person                                                    | `""`                                            |
| `data[].entity_name`         | `string`  | Name of the linked legal entity                                          | `""`                                            |
| `data[].official_identifier` | `string`  | Official identifier of the person (e.g. DIN)                             | `00041197`                                      |
| `data[].cin`                 | `string`  | Corporate Identification Number of the company                           | `""`                                            |
| `data[].industry`            | `string`  | Industry of the company                                                  | `""`                                            |
| `data[].source`              | `string`  | Type of enrichment that produced this record                             | `profile-enrichment-contact`                    |
| `data[].linkedin_url`        | `string`  | LinkedIn profile URL of the person                                       | `""`                                            |
| `data[].people_url`          | `string`  | Link to the person's profile on Affluense                                | `https://app.affluense.ai/openprofile/...`      |
| `data[].phone_source`        | `string`  | Source of the phone number                                               | `""`                                            |
| `data[].email_source`        | `string`  | Source of the email address                                              | `""`                                            |
| `data[].pan_source`          | `string`  | Source of the PAN details                                                | `""`                                            |
| `data[].networth_calculation`| `string`  | Net worth estimate for the person                                        | `""`                                            |
| `data[].about_more`          | `string`  | AI-generated summary about the person                                    | `""`                                            |
| `data[].about_more_company`  | `string`  | AI-generated summary about the company                                   | `""`                                            |

# Errors

**401 Unauthorized:** the token is missing, invalid or expired.

```json
{
    "message": "Unauthorized"
}
```

# Notes

- Records are returned latest first.
- Fields with no value are returned as an empty string `""`, not `null`.
- `created_at` is in IST, while the timestamp inside `request_name` is in UTC.
- The full history is returned in one response; there is no pagination.