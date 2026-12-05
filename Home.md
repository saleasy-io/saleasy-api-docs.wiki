# Welcome to Affluense API!

Our REST API lets you query our rich data repository and enrich your database, systems, or app. Whether for people, organisations or more, the Affluense API can do almost everything the UI offers.

We are actively developing our API and it is subject to change without prior notice from Affluense.ai. If you have any requests for API methods you'd like to see, please write to us at [experience@affluense.ai](mailto:experience@affluense.ai).

**Postman Collection:** https://documenter.getpostman.com/view/15144439/2sBXVo97nF

---

# How it works

Every call starts with a login. The token it returns unlocks all the other endpoints.

```
                    ┌──────────────────────────┐
                    │        Your system       │
                    └────────────┬─────────────┘
                                 │
                   1. Log in with your credentials
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │   POST /api/v1/apilogin  │
                    └────────────┬─────────────┘
                                 │
                       2. Receive a token
                                 │
                                 ▼
               Send it with every request as:
               Authorization: Bearer <token>
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
         ▼                       ▼                       ▼
┌──────────────────┐  ┌────────────────────┐  ┌──────────────────┐
│ Organisation     │  │ Enrichment History │  │ Credit Usage     │
│ Status           │  │                    │  │                  │
│ GET /enrichment/ │  │ GET /enrichment/   │  │ GET /enrichment/ │
│ orgstatus        │  │ history            │  │ usage            │
├──────────────────┤  ├────────────────────┤  ├──────────────────┤
│ Plan, credit     │  │ Every enrichment   │  │ Credits used per │
│ balances and     │  │ request and the    │  │ user, with a     │
│ expiry, your     │  │ contact and profile│  │ week-by-week     │
│ user details     │  │ data it returned   │  │ breakdown        │
└──────────────────┘  └────────────────────┘  └──────────────────┘
```

---

# Quick start

1. **Log in:** call `POST /api/v1/apilogin` with the credentials shared by Affluense.
2. **Save the token:** copy it from the login response.
3. **Call any endpoint:** add the header `Authorization: Bearer <token>`.
4. **Check your credits:** call `GET /enrichment/orgstatus` to see what's left before running enrichments.

---

# Endpoints

| **Endpoint**                        | **Method** | **What it does**                                     |
|-------------------------------------|------------|------------------------------------------------------|
| `/api/v1/apilogin`                  | `POST`     | Log in and get an access token                       |
| `/api/v1/eapi/enrichment/orgstatus` | `GET`      | Organisation plan, credit balances and user details  |
| `/api/v1/eapi/enrichment/history`   | `GET`      | List of enrichment requests and their results        |
| `/api/v1/eapi/enrichment/usage`     | `GET`      | Credit usage per user, with a weekly breakdown       |

All paths are relative to `{{base_url}}`.

---

# Credits

The API uses two kinds of credits:

- **Contact credits:** used when fetching contact details such as email and phone.
- **AI enrichment credits:** used when running AI enrichment on a profile.

Credits are shared across the organisation by default. If your plan allocates credits per user, each user's balance is shown separately.

---

# Errors

| **Status** | **Meaning**                                        |
|------------|----------------------------------------------------|
| `200`      | Request succeeded                                  |
| `401`      | Token is missing, invalid or expired: log in again |

---

# Conventions

- All responses are JSON in the form `{ "message": ..., "data": ... }`.
- Timestamps are in UTC (ISO 8601) unless noted.
- Fields with no value are returned as an empty string `""`.

---

# Support & feedback

For questions, feedback, new endpoint requests or help with your integration, write to us at **[experience@affluense.ai](mailto:experience@affluense.ai)**.

When reporting an issue, please include:

- The endpoint and method you called
- The time of the request (with time zone)
- The response status and message you received

Please don't include your token or password in the email.