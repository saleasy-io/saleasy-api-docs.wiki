POST Webhook URL updated via the organisation settings screen.

 # Output 

`{`
  `message: 'Webhook recevied successfully.',`
  `data: {`
    `updated_at: '2024-09-27T10:52:42.282Z',`
    `organisation_id: '659670e99090dd8017232b4d',`
    `event: 'stage-update',`
    `payload: { id: '66f637979a3381e96f3a9767', stage: 1 }`
  `}`
`}`

# Definition 


| **Field**    | **Type**  | **Purpose**                                  | **Sample**                                                      |
|--------------|-----------|----------------------------------------------|-----------------------------------------------------------------|
| `message`    | `string`  | Response message indicating webhook status     | `Webhook recevied successfully`                                      |
| `data`       | `object`  | Contains webhook details  |                                                                 |
| `updated_at`    | `string`  | Updated date      | `2024-09-27T10:52:42.282Z`|
| `organisation_id`    | `string`  | Organisation ID                   | `659670e99090dd8017232b4d`                                              |
| `event`     | `string`  | Name of the event                  | `stage-update`                                                   |
| `payload`    | `object`  | Actual payload of Webhook                |  |
| `id` | `string`  | Enrichment id                        | `66f637979a3381e96f3a9767`                                                    |
| `stage`     | `integer`  | Current stage           | `1`  |






