POST {{base_url}}/api/v1/apilogin

# Authentication

Send credentials in **request headers** (recommended) or in the **JSON body**. Either works. If a field is present in both, the body value is used unless it is empty.

| **Field**   | **Header**       | **Body field** | **Required** | **Rules**                 |
|-------------|------------------|----------------|--------------|---------------------------|
| API key     | `x-api-key`      | `apikey`       | Yes          | String, min 10 characters |
| API secret  | `x-api-secret`   | `apisecret`    | Yes          | String, min 10 characters |
| Email       | `x-email`        | `email`        | No           | String                    |

# Input

### Option 1: Headers (recommended)

```
POST {{base_url}}/api/v1/apilogin
x-api-key: xxxxxxxxxxxxx
x-api-secret: xxxxxxxxxxxxxxx
```

No request body is needed.

### Option 2: Body

```json
{
    "apikey": "xxxxxxxxxxxxx",
    "apisecret": "xxxxxxxxxxxxxxx"
}
```

# Output

```json
{
    "message": "Logged in successfully",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCITAyMzUzMiwiZXhwIjoxNzI3MzI1MTA5OTMyfQ.UJhJs9gVrSF6FThvCdMkyEZQp3hij72EVWL_0uXxPkw",
        "email": "xxxx@xxxxx",
        "name": "Rishi Kumar",
        "image": "",
        "roleSlug": "superadmin",
        "logo": "https://www.affluense.ai/customer-logo/affluense_logo_full.jpg",
        "id": "659e450bf2d68604aef38800",
        "org_name": "Affluense AI - Demo Account",
        "org_url": "https://www.affluense.ai/",
        "login_url": ""
    }
}
```

# Definition

| **Field**   | **Type**  | **Purpose**                                    | **Sample**                                              |
|-------------|-----------|------------------------------------------------|---------------------------------------------------------|
| `message`   | `string`  | Response message indicating login status       | `"Logged in successfully"`                              |
| `data`      | `object`  | Contains user details and authentication token |                                                         |
| `token`     | `string`  | JWT token for authenticated API access         | `eyJhbGc6IkpXVCJ9.eyJpZCI6IjY1OWU0NTBiZj...`           |
| `email`     | `string`  | Email of the logged-in user                    | `xxxxxx@xxxxxxx`                                        |
| `name`      | `string`  | Name of the logged-in user                     | `Rishi Kumar`                                           |
| `image`     | `string`  | Profile image URL of the user (may be empty)   | `https://lh3.googleusercontent.com/a/ACg86WWlmcGmQa...` |
| `roleSlug`  | `string`  | User role identifier                           | `superadmin`                                            |
| `logo`      | `string`  | Logo URL associated with the user or org       | `https://www.affluense.ai/customer-logo/affluense_logo_full.jpg` |
| `id`        | `string`  | Unique identifier of the user                  | `659e450bf2d68604aef38800`                              |
| `org_name`  | `string`  | Name of the user's organization                | `Affluense AI - Demo Account`                           |
| `org_url`   | `string`  | Website URL of the organization                | `https://www.affluense.ai/`                             |
| `login_url` | `string`  | Organization login URL (may be empty)          | `""`                                                    |

# Errors

**400 Bad Request:** credentials are missing, or shorter than 10 characters.

```json
{
    "message": "Invalid form",
    "errors": [
        {
            "msg": "apikey (body) or x-api-key (header) must be at least 10 characters",
            "param": "apikey",
            "location": "body"
        }
    ]
}
```

# Notes

- Prefer headers over the body, since request bodies are more likely to be logged.
- Header names are case-insensitive.
- If both a body value and a header value are sent for the same field, the body value wins unless it is empty.