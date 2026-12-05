# Organisation Status

`GET {{base_url}}/api/v1/eapi/enrichment/orgstatus`

Returns the organisation's plan and credit balances (contact and AI enrichment, with expiry dates), along with the authenticated user's credit allocation and details.

# Authentication

Send the token returned by `/api/v1/apilogin` in the request headers.

| **Header**      | **Required** | **Value**        |
|-----------------|--------------|------------------|
| `Authorization` | Yes          | `Bearer <token>` |

# Input

No request body or query parameters.

```
GET {{base_url}}/api/v1/eapi/enrichment/orgstatus
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

# Output

```json
{
    "message": "Organisation status retrieved successfully.",
    "data": {
        "organisation_plan": "enterprise",
        "contact_credit": 25252,
        "contact_credit_expiry": "2027-08-30T18:30:00.000Z",
        "ai_enrichment_credit": 3828,
        "ai_enrichment_credit_expiry": "2027-08-30T18:30:00.000Z",
        "user_level_credit": false,
        "user_contact_credit": 0,
        "user_ai_enrichment_credit": 0,
        "user_name": "***",
        "user_email": "***",
        "user_city": "Bengaluru",
        "user_country": "India",
        "url_access_code": "xxxxxxxx"
    }
}
```

# Definition

| **Field**                     | **Type**  | **Purpose**                                                               | **Sample**                                      |
|-------------------------------|-----------|---------------------------------------------------------------------------|-------------------------------------------------|
| `message`                     | `string`  | Response message indicating request status                                | `"Organisation status retrieved successfully."` |
| `data`                        | `object`  | Contains organisation plan, credit balances and user details              |                                                 |
| `organisation_plan`           | `string`  | Subscription plan of the organisation                                     | `enterprise`                                    |
| `contact_credit`              | `number`  | Remaining contact credits for the organisation                            | `25252`                                         |
| `contact_credit_expiry`       | `string`  | Expiry date of the contact credits (ISO 8601, UTC)                        | `2027-08-30T18:30:00.000Z`                      |
| `ai_enrichment_credit`        | `number`  | Remaining AI enrichment credits for the organisation                      | `3828`                                          |
| `ai_enrichment_credit_expiry` | `string`  | Expiry date of the AI enrichment credits (ISO 8601, UTC)                  | `2027-08-30T18:30:00.000Z`                      |
| `user_level_credit`           | `boolean` | Whether credits are allocated per user instead of organisation-wide       | `false`                                         |
| `user_contact_credit`         | `number`  | Contact credits allocated to this user (when user-level is enabled)       | `0`                                             |
| `user_ai_enrichment_credit`   | `number`  | AI enrichment credits allocated to this user (when user-level is enabled) | `0`                                             |
| `user_name`                   | `string`  | Name of the authenticated user                                            | `***`                                           |
| `user_email`                  | `string`  | Email of the authenticated user                                           | `***`                                           |
| `user_city`                   | `string`  | City of the authenticated user                                            | `Bengaluru`                                     |
| `user_country`                | `string`  | Country of the authenticated user                                         | `India`                                         |
| `url_access_code`             | `string`  | Access code for the organisation's URL access                             | `xxxxxxxx`                                      |

# Errors

**401 Unauthorized:** the token is missing, invalid or expired.

```json
{
    "message": "Unauthorized"
}
```

# Notes

- Credit expiry timestamps are in UTC.
- When `user_level_credit` is `false`, credits are shared across the organisation and `user_contact_credit` / `user_ai_enrichment_credit` are `0`.
- In the samples, personal information (user name and email) is replaced with `***`, and the access code with `xxxxxxxx`.