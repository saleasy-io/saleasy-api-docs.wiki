GET {{base_url}}/api/v1/eapi/enrichment/usage

# Authentication

Send the token returned by `/api/v1/apilogin` in the request headers.

| **Header**      | **Required** | **Value**        |
|-----------------|--------------|------------------|
| `Authorization` | Yes          | `Bearer <token>` |

# Input

No request body or query parameters.

```
GET {{base_url}}/api/v1/eapi/enrichment/usage
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

# Output

```json
{
    "message": "Credit audit report fetched successfully",
    "total": 14,
    "planType": "Centralized",
    "enrichmentCredit": 3734,
    "data": [
        {
            "userId": "659670e89090dd8017232b4b",
            "name": "John Smith",
            "role": "superadmin",
            "status": "Active",
            "createdAt": "2024-01-04T08:48:40.398Z",
            "totalCredit": 838,
            "consumedCredit": 838,
            "creditLeft": 0,
            "utilization": 100,
            "firstLogin": "2024-04-02T09:07:11.333Z",
            "lastLogin": "2026-12-03T23:35:20.069Z",
            "weeklyBreakdown": [
                {
                    "weekStart": "2026-11-21T18:30:00.000Z",
                    "weekEnd": "2026-11-28T18:29:59.999Z",
                    "label": "Last Week",
                    "credits": 4,
                    "uploads": 4
                },
                {
                    "weekStart": "2026-11-28T18:30:00.000Z",
                    "weekEnd": "2026-12-05T18:29:59.999Z",
                    "label": "This Week",
                    "credits": 5,
                    "uploads": 5
                }
            ]
        }
    ]
}
```

# Definition

| **Field**                                | **Type**  | **Purpose**                                                          | **Sample**                                    |
|------------------------------------------|-----------|----------------------------------------------------------------------|-----------------------------------------------|
| `message`                                | `string`  | Response message indicating request status                           | `"Credit audit report fetched successfully"`  |
| `total`                                  | `number`  | Number of users in the organisation returned in `data`               | `14`                                          |
| `planType`                               | `string`  | How credits are allocated: shared across the organisation or per user | `Centralized`                                |
| `enrichmentCredit`                       | `number`  | Remaining AI enrichment credits for the organisation                 | `3734`                                        |
| `data`                                   | `array`   | Credit usage per user                                                |                                               |
| `data[].userId`                          | `string`  | Unique ID of the user                                                | `659670e89090dd8017232b4b`                    |
| `data[].name`                            | `string`  | Name of the user                                                     | `John Smith`                                  |
| `data[].role`                            | `string`  | Role of the user in the organisation                                 | `superadmin`                                  |
| `data[].status`                          | `string`  | Account status of the user                                           | `Active`                                      |
| `data[].createdAt`                       | `string`  | Date the user account was created (ISO 8601, UTC)                    | `2024-01-04T08:48:40.398Z`                    |
| `data[].totalCredit`                     | `number`  | Total credits available to the user                                  | `838`                                         |
| `data[].consumedCredit`                  | `number`  | Credits used by the user                                             | `838`                                         |
| `data[].creditLeft`                      | `number`  | Credits remaining for the user (`totalCredit - consumedCredit`)      | `0`                                           |
| `data[].utilization`                     | `number`  | Percentage of credits used (0–100)                                   | `100`                                         |
| `data[].firstLogin`                      | `string`  | Date and time of the user's first login (ISO 8601, UTC)              | `2024-04-02T09:07:11.333Z`                    |
| `data[].lastLogin`                       | `string`  | Date and time of the user's latest login (ISO 8601, UTC)             | `2026-12-03T23:35:20.069Z`                    |
| `data[].weeklyBreakdown`                 | `array`   | Credit usage week by week, oldest first                              |                                               |
| `data[].weeklyBreakdown[].weekStart`     | `string`  | Start of the week (ISO 8601, UTC; Sunday 00:00 IST)                  | `2026-11-28T18:30:00.000Z`                    |
| `data[].weeklyBreakdown[].weekEnd`       | `string`  | End of the week (ISO 8601, UTC; Saturday 23:59:59 IST)               | `2026-12-05T18:29:59.999Z`                    |
| `data[].weeklyBreakdown[].label`         | `string`  | Display label for the week                                           | `This Week`                                   |
| `data[].weeklyBreakdown[].credits`       | `number`  | Credits consumed by the user in that week                            | `5`                                           |
| `data[].weeklyBreakdown[].uploads`       | `number`  | Enrichment requests made by the user in that week                    | `5`                                           |

# Errors

**401 Unauthorized:** the token is missing, invalid or expired.

```json
{
    "message": "Unauthorized"
}
```

# Notes

- Timestamps are in UTC. Weeks run Sunday to Saturday in IST, which is why they start and end at 18:30 UTC.
- `utilization` is a percentage: `consumedCredit / totalCredit × 100`.
- `weeklyBreakdown` is sorted oldest first, ending with the current week.