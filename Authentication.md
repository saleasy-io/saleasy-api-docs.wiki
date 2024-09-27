POST {{base_url}}/api/v1/apilogin

# Input 
 `{`
    `"apikey":"xxxxxxxxxxxxx",`
    `"apisecret":"xxxxxxxxxxxxxxx"`
`}`
# Output 
`{`<br>
`"message": "Logged in successfully",`<br>
    `"data": {`<br>
        `"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY1OWU0NTBiZjJkNjg2MDRhZWYzODgwMCIsIm5hbWUiOiJSaXNoaSBLdW1hciIsInJvbGVTbHVnIjoic3VwZXJhZG1pbiIsIm9yZ2FuaXNhdGlvbklkIjoiNjU5NjcwZTk5MDkwZGQ4MDE3MjMyYjRkIiwidHlwZSI6ImFwaSIsImlhdCI6MTcyNzMyNTAyMzUzMiwiZXhwIjoxNzI3MzI1MTA5OTMyfQ.UJhJs9gVrSF6FThvCdMkyEZQp3hij72EVWL_0uXxPkw",`<br>
        `"email": "rishi@saleasy.io",`<br>
        `"name": "Rishi Kumar",`<br>
        `"image": "https://lh3.googleusercontent.com/a/ACg8ocKHDAVu6WWlmcGmQaYE18NAuF_T1HFnhMrMEN1Y996v=s96-c",`<br>
        `"roleSlug": "superadmin",`<br>
        `"logo": "https://static.wixstatic.com/ficons/7dee08_2b93d2adbb31425596a7264d2522eb8b%7Emv2.ico",`<br>
        `"id": "659e450bf2d68604aef38800"`<br>
    `}`<br>
`}`<br>

# Definition 


| **Field**    | **Type**  | **Purpose**                                  | **Sample**                                                      |
|--------------|-----------|----------------------------------------------|-----------------------------------------------------------------|
| `message`    | `string`  | Response message indicating login status     | `"Logged in successfully"`                                      |
| `data`       | `object`  | Contains user details and authentication token |                                                                 |
| `token`    | `string`  | JWT token for authenticated API access       | `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY1OWU0NTBiZj...`|
| `email`    | `string`  | Email of the logged-in user                  | `rishi@saleasy.io`                                              |
| `name`     | `string`  | Name of the logged-in user                   | `Rishi Kumar`                                                   |
| `image`    | `string`  | Profile image URL of the user                | `https://lh3.googleusercontent.com/a/ACg8ocKHDAVu6WWlmcGmQa...` |
| `roleSlug` | `string`  | User role identifier                         | `superadmin`                                                    |
| `logo`     | `string`  | Logo URL associated with the user            | `https://static.wixstatic.com/ficons/7dee08_2b93d2adbb3142...`  |
| `id`       | `string`  | Unique identifier of the user                | `659e450bf2d68604aef38800`                                      |





