GET {{base_url}}/api/v1/eapi/enrichment/status

# Input 
`{{base_url}}/api/v1/eapi/enrichment/status`

# Output 
`{`<br>
    `"message": "Enrichment retrieved successfully.",`<br>
    `"data":` `[`<br>
        `{`<br>
            `"_id": "66f637979a3381e96f3a9767",`<br>
            `"log_id": "bdd9c5ad-24d5-4a82-88a1-dfe0778ce12d",`<br>
            `"name": "upload-yn3ff",`<br>
            `"log_type": "enrichment_data",`<br>
            `"log_content_count": 1,`<br>
            `"log_content_fcount": 0,`<br>
            `"p_content":` `[`<br>
                `{`<br>
                    `"uid": "66f6379e9a3381e96f3a97fd",`<br>
                    `"url": "https://in.linkedin.com/in/deepigoyal",`<br>
                    `"name": "deepinder goyal ",`<br>
                    `"company_name": "zomato"`<br>
                `}`<br>
            `],`<br>
            `"stage": 1,`<br>
            `"organisationId": "659670e99090dd8017232b4d",`<br>
            `"createdAt": "2024-09-27T04:41:59.598Z"`<br>
        `},`<br>
        `{`<br>
            `"_id": "66f6373c9a3381e96f3a975f",`<br>
            `"log_id": "581ee0ee-4e48-47be-82d4-f3b2f00c7cde",`<br>
            `"name": "upload-2lcck",`<br>
            `"log_type": "enrichment_data",`<br>
            `"log_content_count": 1,`<br>
            `"log_content_fcount": 0,`<br>
            `"p_content":` `[`<br>
                `{`<br>
                    `"uid": "66f6379b9a3381e96f3a97d4",`<br>
                    `"url": "https://in.linkedin.com/in/aditishriv14",`<br>
                    `"name": "aditi shrivastava ",`<br>
                    `"company_name": "the arc"`<br>
                `}`<br>
            `],`<br>
            `"stage": 1,`<br>
            `"organisationId": "659670e99090dd8017232b4d",`<br>
            `"createdAt": "2024-09-27T04:40:28.507Z"`<br>
        `},`<br>

# Definition 


| **Field**                | **Type**    | **Purpose**                                    | **Sample**                                                      |
|--------------------------|-------------|------------------------------------------------|-----------------------------------------------------------------|
| `message`                | `string`    | Response message indicating success             | `"Enrichment retrieved successfully."`                          |
| `data`                   | `list`      | Array of enrichment log entries                 | `[...]` (see below for detailed structure)                      |
| ` _id`              | `string`    | Unique identifier for the log entry         | `"66f637979a3381e96f3a9767"`                                   |
| ` log_id`           | `string`    | Unique identifier for the log               | `"bdd9c5ad-24d5-4a82-88a1-dfe0778ce12d"`                       |
| ` name`             | `string`    | Name of the log                             | `"upload-yn3ff"`                                              |
| ` log_type`         | `string`    | Type of log                                 | `"enrichment_data"`                                           |
| ` log_content_count`| `integer`   | Number of rows in `log_content`             | `1`                                                            |
| ` log_content_fcount`| `integer`  | Number of failed rows in `log_content`      | `0`                                                            |
| ` p_content`        | `list`      | Additional processed content                 | `[...]` (see below for detailed structure)                      |
| ` uid`              | `string`    | Unique identifier for the processed content | `"66f6379e9a3381e96f3a97fd"`                                   |
| ` url`              | `string`    | LinkedIn profile URL                        | `"https://in.linkedin.com/in/deepigoyal"`                     |
| ` name`             | `string`    | Name of the individual                      | `"deepinder goyal "`                                           |
| `company_name`     | `string`    | Name of the associated company              | `"zomato"`                                                    |
| ` stage`            | `integer`   | Current stage of enrichment                  | `1`                                                            |
| ` organisationId`   | `string`    | Organisation ID related to the log          | `"659670e99090dd8017232b4d"`                                   |
| ` createdAt`        | `string`    | Timestamp when the log was created          | `"2024-09-27T04:41:59.598Z"`                                   |





