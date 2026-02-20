# POST `/api/v1/eapi/campaign/create`

## Input

```
POST {{base_url}}/api/v1/eapi/campaign/create
Content-Type: application/json
```

---

## Output

```json
{
  "message": "Campaign created successfully! Your new campaign is now ready to make an impact",
  "data": {
    "_id": "69984e48f6ce128df589c78d",
    "name": "test-request",
    "about": "",
    "filter": [
      {
        "filter_size": ["5,001-10,000 employees"],
        "filter_industry": ["financial services"],
        "filter_department": ["Finance"],
        "filter_designation": ["VP"],
        "filter_country": ["IN"],
        "filter_city": "mumbai",
        "filter_contact": "Deepak Daryanani"
      }
    ],
    "people": [],
    "communication": {
      "followup": [
        { "days": 3, "stage": 1 },
        { "days": 3, "stage": 2 }
      ],
      "email_tone": "Standard",
      "followup_1_day": 2,
      "followup_2_day": 2,
      "provider": "Other-Email",
      "provider_id": "6826c70e556770c2495c6ce1",
      "template_id": "",
      "ctype": "ai",
      "calendarUrl": "",
      "fromName": "659670e99090dd8017232b4d@dummy.com",
      "fromEmail": "659670e99090dd8017232b4d@dummy.com",
      "fromPosition": "",
      "replyEmail": "659670e99090dd8017232b4d@dummy.com",
      "schedule": "2026-02-20T22:06:31.985Z",
      "timezone": 5.5
    },
    "stage": 3,
    "req_type": "contact_details",
    "people_list_count": 1,
    "company_list_count": 1,
    "organisationId": "659670e99090dd8017232b4d",
    "upload_id": "",
    "active": true,
    "archive": true,
    "autopilot": false,
    "email_credit": 1,
    "weekend": false,
    "archive_prospect": true,
    "image_email": false,
    "language": "english",
    "status": 0,
    "createdBy": "659e450bf2d68604aef38800",
    "createdAt": "2026-02-20T12:06:32.101Z",
    "updatedAt": "2026-02-20T12:06:32.101Z",
    "__v": 0
  }
}
```

---

## Definition

| Field | Type | Description |
|-------|------|-------------|
| `message` | `string` | Campaign creation success message |
| `data._id` | `string` | Unique campaign ID |
| `name` | `string` | Campaign name |
| `about` | `string` | Campaign description |
| `filter` | `array` | Applied targeting filters |
| `people` | `array` | Custom added people list (if any) |
| `communication` | `object` | Email & follow-up configuration |
| `communication.followup` | `array` | Follow-up schedule stages |
| `communication.email_tone` | `string` | Email tone selection |
| `communication.provider` | `string` | Email provider used |
| `communication.schedule` | `string (ISO)` | Scheduled campaign time |
| `communication.timezone` | `number` | Timezone offset |
| `stage` | `number` | Campaign lifecycle stage |
| `req_type` | `string` | Request type (e.g., contact details) |
| `people_list_count` | `number` | Number of targeted people |
| `company_list_count` | `number` | Number of targeted companies |
| `organisationId` | `string` | Organisation ID |
| `active` | `boolean` | Campaign active status |
| `archive` | `boolean` | Whether campaign is archived |
| `autopilot` | `boolean` | Autopilot mode enabled/disabled |
| `email_credit` | `number` | Email credits consumed |
| `weekend` | `boolean` | Weekend sending enabled |
| `language` | `string` | Campaign language |
| `status` | `number` | Campaign status flag |
| `createdBy` | `string` | User ID who created campaign |
| `createdAt` | `string (ISO)` | Creation timestamp |
| `updatedAt` | `string (ISO)` | Last updated timestamp |

