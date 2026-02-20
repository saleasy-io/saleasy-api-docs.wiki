# GET `/api/v1/eapi/campaign/communications`

## Input

```
GET {{base_url}}/api/v1/eapi/campaign/communications?campaignId={campaignId}
```

---

## Output

```json
{
  "message": "CampaignCommunications fetched successfully",
  "data": [
    {
      "_id": "69984e48f6ce128df589c792",
      "campaignId": "69984e48f6ce128df589c78d",
      "campaignName": "test-request",

      "people_list_id": "658c68e8e23401b78940e182",
      "people_id": "deepak-daryanani-b73230",
      "people_list_url": "https://www.linkedin.com/in/deepak-daryanani-b73230",
      "people_list_name": "Deepak Daryanani",
      "people_list_position": "Vice President - Finance",
      "people_list_avatar": "https://static.licdn.com/aero-v1/sc/h/244xhbkr7g40x6bsu4gi6q4ry",

      "company_list_id": "658d3233e23401b78960f11c",
      "company_id": "msci-inc",
      "company_list_url": "https://www.linkedin.com/company/msci-inc",
      "company_list_size": "5,001-10,000 employees",
      "company_list_name": "MSCI",
      "domain": "msci.com",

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

      "uid": "",
      "email_1": "daryande@yahoo.com,deepakdaryanani@hotmail.com,deepak.daryanani@disneycareers.com",
      "email": "daryande@yahoo.com",
      "email_delivery": 1,
      "email_delivery_check": 0,
      "phone": "+19734977798,+12017369654,+19734128151",
      "phone_delivery": 1,

      "linkedin_sent": false,
      "emailSent": false,
      "emailDelivered": false,
      "emailOpened": false,
      "emailReplied": false,
      "webClicked": false,
      "calClicked": false,

      "events": "prospect",
      "status": "Prospect",
      "meeting": false,
      "stage": 0,
      "archive": true,
      "unsubscribe": false,

      "organisationId": "659670e99090dd8017232b4d",
      "upload_id": "",
      "email_credit": 1,
      "weekend": false,
      "crm_sync": false,
      "image_email": false,
      "language": "english",
      "archive_prospect": true,

      "createdBy": "659e450bf2d68604aef38800",
      "nextSchedule": "2026-02-20T16:36:00.000Z",
      "lastSchedule": "Fri, 20 Feb 2026 16:36:00 GMT",

      "req_type": "contact_details",
      "req_source": "linkedin",
      "email_try": 0,
      "emailInterest": false,

      "emailTemplate": null,
      "createdAt": "2026-02-20T12:06:32.244Z",
      "updatedAt": "2026-02-20T12:06:32.244Z",
      "__v": 0
    }
  ]
}
```

---

## Definition

| Field | Type | Description |
|-------|------|-------------|
| `message` | `string` | API response message |
| `data` | `array` | List of campaign communication records |
| `campaignId` | `string` | Campaign ID reference |
| `people_id` | `string` | Unique LinkedIn / profile identifier |
| `company_id` | `string` | Company identifier |
| `communication` | `object` | Email configuration & follow-up settings |
| `email` | `string` | Primary selected email |
| `email_1` | `string` | All available emails (comma separated) |
| `phone` | `string` | Available phone numbers |
| `emailSent` | `boolean` | Email sent status |
| `emailOpened` | `boolean` | Email opened status |
| `emailReplied` | `boolean` | Email reply status |
| `webClicked` | `boolean` | Link click tracking |
| `calClicked` | `boolean` | Calendar click tracking |
| `status` | `string` | Prospect lifecycle status |
| `stage` | `number` | Communication stage |
| `nextSchedule` | `string (ISO)` | Next scheduled follow-up |
| `email_credit` | `number` | Email credits consumed |
| `crm_sync` | `boolean` | CRM sync status |
| `req_type` | `string` | Data request type |
| `req_source` | `string` | Source platform |
| `createdAt` | `string (ISO)` | Record creation time |
| `updatedAt` | `string (ISO)` | Record update time |

