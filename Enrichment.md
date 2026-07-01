POST {{base_url}}/api/v1/eapi/enrichment

# Input

```json
{
  "data": [
    {
      "name": "rishi kumar",
      "company": "affluense",
      "req_source": "linkedin",
      "req_id": "123456789"
    }
  ],
"source":"profile-enrichment-contact"

}
```
# Output 
`{`<br>
    `"message":` `"Enrichment created successfully",`<br>
    `"data":` `{`<br>
        `"log_id": "bdd9c5ad-24d5-4a82-88a1-dfe0778ce12d",`<br>
        `"name": "upload-yn3ff",`<br>
        `"ai_enrichment": true,`<br>
        `"ai_started": false,`<br>
        `"log_type": "enrichment_data",`<br>
        `"log_subtype": "ai",`<br>
        `"log_source": "api",`<br>
        `"log_content_count": 1,`<br>
        `"log_content_fcount": 0,`<br>
        `"stage": 0,`<br>
        `"emailSent": false,`<br>
        `"organisationId": "659670e99090dd8017232b4d",`<br>
        `"createdBy": "659e450bf2d68604aef38800",`<br>
        `"_id": "66f637979a3381e96f3a9767",`<br>
        `"createdAt": "2024-09-27T04:41:59.598Z",`<br>
        `"updatedAt": "2024-09-27T04:41:59.598Z",`<br>
    `}`<br>
`}`<br>

# Definition 


| **Field**            | **Type**    | **Purpose**                                    | **Sample**                                                      |
|----------------------|-------------|------------------------------------------------|-----------------------------------------------------------------|
| `message`            | `string`    | Response message indicating success            | `"Enrichment created successfully"`                             |
| `data`               | `object`    | Contains details about the enrichment log      |                                                                 |
| `log_id`           | `string`    | Unique identifier for the log entry            | `"bdd9c5ad-24d5-4a82-88a1-dfe0778ce12d"`                        |
| `name`             | `string`    | Name of the log                                | `"upload-yn3ff"`                                                |
| `ai_enrichment`    | `boolean`   | Indicates if AI enrichment is enabled          | `true`                                                          |
| `ai_started`       | `boolean`   | Indicates if AI enrichment process has started | `false`                                                         |
| `log_type`         | `string`    | Type of log                                    | `"enrichment_data"`                                             |
| `log_subtype`      | `string`    | Subtype of log                                 | `"ai"`                                                          |
| `log_source`       | `string`    | Source of the log                              | `"api"`                                                         |
| `log_content_count`| `integer`   | Number of enrichment requested               | `1`                                                            |
| `log_content_fcount`| `integer`  | Number of enrichment succeeded          | `0`                                                                                                                  |
| ` stage`            | `integer`   | Current stage of enrichment                    | `0`                                                            |
| ` emailSent`        | `boolean`   | Indicates if an email was sent                 | `false`                                                        |
| ` organisationId`   | `string`    | Organisation ID         | `"659670e99090dd8017232b4d"`                                    |
| ` createdBy`        | `string`    | User ID of the creator                         | `"659e450bf2d68604aef38800"`                                    |
| ` _id`              | `string`    | Unique identifier for the enrichment           | `"66f637979a3381e96f3a9767"`                                    |
| ` createdAt`        | `string`    | Timestamp when the log was created             | `"2024-09-27T04:41:59.598Z"`                                    |
| ` updatedAt`        | `string`    | Timestamp when the log was last updated        | `"2024-09-27T04:41:59.598Z"`                                    |






