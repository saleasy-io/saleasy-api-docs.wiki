GET {{base_url}}/api/v1/eapi/enrichment/status/_id

# Input 
 `{`
    `{{base_url}}/api/v1/eapi/enrichment/status/_id`<br>
    `_id retrieved from "enrichment" response`<br>
`}`
# Output 
`{`<br>
    `"message": "Enrichment retrieved successfully.",`<br>
    `"data": {`<br>
      `  "_id": "66f0da43d885b2a3a562d708",`<br>
        `"log_subtype": "ai",`<br>
       ` "p_content":` [<br>
          `  {`<br>
               ` "uid": "66f0f8ff5bc56413c1c3718f",`<br>
               ` "url": "https://in.linkedin.com/in/deepigoyal",`<br>
               ` "name": "deepender goyal ",`<br>
               ` "company_name": "zomato"`<br>
           ` }`<br>
        `],`<br>
        `"stage": 4`<br>
    `}`
`}`
# Definition 


| **Field**                | **Type**    | **Purpose**                                    | **Sample**                                                      |
|--------------------------|-------------|------------------------------------------------|-----------------------------------------------------------------|
| `message`                | `string`    | Response message indicating success             | `"Enrichment retrieved successfully."`                          |
| `data`                   | `object`    | Contains enrichment log details                 | `{...}` (see below for detailed structure)                      |
| `_id`                | `string`    | Unique identifier for the enrichment entry   | `"66f0da43d885b2a3a562d708"`                                   |
| `log_subtype`        | `string`    | Subtype of the log                           | `"ai"`                                                         |
|  `p_content`          | `list`      | Array of processed content                   | `[...]` (see below for detailed structure)                      |
| `uid`              | `string`    | Unique identifier for the processed content | `"66f0f8ff5bc56413c1c3718f"`                                   |
| `url`              | `string`    | LinkedIn profile URL                        | `"https://in.linkedin.com/in/deepigoyal"`                     |
| `name`             | `string`    | Name of the individual                      | `"deepender goyal "`                                           |
| `company_name`     | `string`    | Name of the associated company              | `"zomato"`                                                    |
| `stage`              | `string`   | Current stage of enrichment                  | `4`                                                            |


