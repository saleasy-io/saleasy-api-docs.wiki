# Affluense MCP Server

Endpoint: `https://api.affluense.ai/mcp`

The Affluense MCP server lets AI assistants (such as Claude) look up prospects, profiles, contact details and deals, read and manage your CRM leads and customers, and check organisation and credit information, using your Affluense organisation's data.

# Authentication

The Affluense MCP server uses OAuth. There is no API key or secret to configure.

1. In your MCP client (for example Claude), add a new connector and enter the server URL: `https://api.affluense.ai/mcp`
2. You are redirected to the Affluense login page.
3. Sign in with your Affluense credentials, or choose **Sign in with Google**. Google sign-in is available on the Affluense login page.
4. You are returned to your MCP client, and the connector is ready to use.

Requests run as the signed-in Affluense user and organisation. Access, permissions and credit checks follow the same process as the Affluense REST API.

# Credits

Using the MCP server does not use any extra credits. Usage is part of your standard Affluense credits, and credit checks follow the same process as the Affluense REST API. To see how many credits have been used, call `get_organisation_credit_usage`.

# Tools

The server exposes 11 tools in three groups.

**Prospecting and intelligence**

| **Tool**              | **Purpose**                                                 | **Returns**                                 |
|-----------------------|-------------------------------------------------------------|---------------------------------------------|
| `prospect_discovery`  | Find prospects/campaign targets from a plain-English query  | Object with matching `people` and counts    |
| `get_latest_deals`    | Trending deals from public sources, with filters            | Object with `count` and `list` of deals     |
| `get_contact_details` | Request a person's phone, email and other contact info      | Confirmation message and a link             |
| `get_full_profile`    | Request a 360° profile of a person or company               | Confirmation message and a link             |

**CRM (leads and customers)**

| **Tool**                      | **Purpose**                                                         | **Returns**                                              | **Writes data** |
|-------------------------------|---------------------------------------------------------------------|----------------------------------------------------------|-----------------|
| `get_crm_master_data`         | Pipeline statuses, zones and CRM users (with ids and roles)         | Object with `statuses`, `zones` and `users`              | No              |
| `get_crm_leads_and_customers` | Summary counts, filtered search, or one record by id                | Summary object, or a paginated `results` list            | No              |
| `get_crm_lead_details`        | Full details of one lead or customer, with activity history         | Lead plus logs, meeting notes, emails and calls          | No              |
| `create_crm_lead`             | Create a new lead (checks for duplicates first)                     | The new lead, or the matching `duplicates`               | **Yes**         |
| `update_crm_lead`             | Change fields, status, or TL/RM assignment on one lead              | The updated lead, or an error explaining the rejection   | **Yes**         |

**Organisation and credits**

| **Tool**                        | **Purpose**                                                    | **Returns**                                         |
|---------------------------------|----------------------------------------------------------------|-----------------------------------------------------|
| `list_organisations`            | Organisations with plan, credits, expiries and features        | Object with `total` and `results`                   |
| `get_organisation_credit_usage` | Credit usage report, per user, with weekly and monthly totals  | Organisation, plan, remaining credit and per-user `data` |

---

## 1. prospect_discovery

Runs a natural-language prospect or campaign discovery query and returns the matching people.

### Input

| **Field**  | **Type**  | **Required** | **Purpose**                                  | **Sample**                                                         |
|------------|-----------|--------------|----------------------------------------------|--------------------------------------------------------------------|
| `question` | `string`  | Yes          | Natural-language prospect/campaign criteria  | `"CFOs of Bengaluru SaaS companies that raised funding this year"` |

```json
{
    "question": "CFOs of Bengaluru SaaS companies that raised funding this year"
}
```

### Output

```json
{
    "message": "Your filter criteria have been successfully applied. The results are now refined to match your preferences",
    "data": {
        "organisationId": "xxxxxxxxxxxxxxxxxxxxxxxx",
        "ownedBy": "xxxxxxxxxxxxxxxxxxxxxxxx",
        "name": "CFOs of Bengaluru SaaS companies that raised funding this year",
        "people": [
            {
                "people_id": "6821baff3874cc7ba1f22a48",
                "req_source": "linkedin",
                "avatar": "***",
                "name": "***",
                "position": "Co-Founder & CFO",
                "name_company": "Example Company",
                "city": "Bengaluru Karnataka",
                "company_size_company": "201-500 employees",
                "industries_company": "Computer Games",
                "networth": "",
                "wealth_signal_id": ""
            }
        ],
        "people_list_count": 5,
        "company_list_count": 5
    }
}
```

### Definition

| **Field**            | **Type**  | **Purpose**                                                | **Sample**                                                   |
|----------------------|-----------|------------------------------------------------------------|--------------------------------------------------------------|
| `message`            | `string`  | Response message                                           | `"Your filter criteria have been successfully applied. ..."` |
| `data`               | `object`  | Contains the query, matching people and counts             |                                                              |
| `organisationId`     | `string`  | ID of your organisation                                    | `xxxxxxxxxxxxxxxxxxxxxxxx`                                   |
| `ownedBy`            | `string`  | ID of the user who ran the query                           | `xxxxxxxxxxxxxxxxxxxxxxxx`                                   |
| `name`               | `string`  | The query text (`question`) used as the name of the search | `"CFOs of Bengaluru SaaS companies ..."`                     |
| `people`             | `array`   | People matching the query (see below)                      |                                                              |
| `people_list_count`  | `number`  | Number of people in the result list                        | `5`                                                          |
| `company_list_count` | `number`  | Number of companies in the result list                     | `5`                                                          |

**Person object (each item in `people`)**

| **Field**              | **Type**  | **Purpose**                                    | **Sample**                        |
|------------------------|-----------|------------------------------------------------|-----------------------------------|
| `people_id`            | `string`  | Unique ID of the person                        | `6821baff3874cc7ba1f22a48`        |
| `req_source`           | `string`  | Source of the profile                          | `linkedin`                        |
| `avatar`               | `string`  | Profile photo URL (not always present)         | `***`                             |
| `name`                 | `string`  | Full name                                      | `***`                             |
| `position`             | `string`  | Job title                                      | `Co-Founder & CFO`                |
| `name_company`         | `string`  | Current company                                | `Example Company`                 |
| `city`                 | `string`  | Location of the person                         | `Bengaluru Karnataka`             |
| `company_size_company` | `string`  | Employee range of the company                  | `201-500 employees`               |
| `industries_company`   | `string`  | Industry of the company                        | `Computer Games`                  |
| `networth`             | `string`  | Estimated net worth (may be empty)             | `""`                              |
| `wealth_signal_id`     | `string`  | ID of the wealth signal record (may be empty)  | `""`                              |

---

## 2. get_latest_deals

Returns trending deals curated from public sources for your organisation. All inputs are optional.

### Input

| **Field**          | **Type**  | **Required** | **Purpose**                                             | **Sample**     |
|--------------------|-----------|--------------|---------------------------------------------------------|----------------|
| `deal_type`        | `string`  | No           | Type of deal. Defaults to `all`                         | `"funding"`    |
| `deal_size_start`  | `string`  | No           | Minimum deal size (use together with `deal_size_end`)   | `"100"`        |
| `deal_size_end`    | `string`  | No           | Maximum deal size (use together with `deal_size_start`) | `"5000"`       |
| `deal_start_date`  | `string`  | No           | Start date, `YYYY-MM-DD`. Defaults to one year ago      | `"2026-10-01"` |
| `deal_end_date`    | `string`  | No           | End date, `YYYY-MM-DD`. Defaults to today               | `"2026-10-28"` |
| `search_query`     | `string`  | No           | Keyword, such as a company or location                  | `"Mumbai"`     |

```json
{
    "deal_type": "funding",
    "deal_start_date": "2026-10-01",
    "deal_end_date": "2026-10-28",
    "search_query": "Mumbai"
}
```

### Output

```json
{
    "message": "Here are the trending deals we've curated from public sources, based on your criteria.",
    "data": {
        "count": 174,
        "list": [
            {
                "_id": "6ae093057cffc17b864b03d8",
                "company_name": "Example Company",
                "title": "Example Company eyes PE fundraise, hires banker",
                "date": "2026-10-27T12:00:19.674664+00:00",
                "news_url": "https://example.com/news/example-company-fundraise",
                "snippet": "Example Company, a Bengaluru-based ...",
                "deal_summary": "Example Company is planning to raise ...",
                "type_of_funding_source": "funding",
                "deal_size": "₹1,000 Cr",
                "deal_size_actual": "1000",
                "deal_amount": 10000000000,
                "deal_currency": "INR",
                "funding_series": "",
                "stake_percentage": 0,
                "deal_seller_name": "Example Company",
                "deal_buyer_name": "",
                "deal_people": ["***", "***"],
                "deal_investor": [],
                "deal_bankers": ["Example Capital"],
                "key_industry": "Healthcare Services",
                "key_city": "Bangalore",
                "key_country": "india",
                "wealth_manager_relevance_score": 75,
                "founders_promotors": {
                    "promoters": [
                        {
                            "name": "***",
                            "designation": "Chairman and Managing Director",
                            "company_name": "Example Company",
                            "entity_type": "individual"
                        }
                    ],
                    "founders": [],
                    "investors": [],
                    "all_people_involved": [
                        {
                            "name": "***",
                            "designation": "Chairman and Managing Director",
                            "company_name": "Example Company",
                            "entity_type": "individual",
                            "user_type": "founder"
                        }
                    ],
                    "ceo": "***",
                    "cfo": "***",
                    "company_name": "Example Company",
                    "company_location_city": "Bengaluru",
                    "company_location_country": "India",
                    "company_legal_name": ""
                },
                "people_name": "***",
                "people_position": "Director",
                "people_email": "**********",
                "people_phone": "**********",
                "website_url": "https://example.com",
                "cin": "U00000KA2003PTC000000",
                "is_story_event": "event",
                "exclusive_deal": 1,
                "just_in": false,
                "active": true,
                "createdAt": "2026-10-27T12:02:06.224Z",
                "updatedAt": "2026-10-27T12:15:53.260Z"
            }
        ]
    }
}
```

The sample shows a subset of fields. See the definition tables for the full list.

### Definition

| **Field**   | **Type**  | **Purpose**                                  | **Sample**                                       |
|-------------|-----------|----------------------------------------------|--------------------------------------------------|
| `message`   | `string`  | Response message                             | `"Here are the trending deals we've curated..."` |
| `data`      | `object`  | Contains the deal count and list             |                                                  |
| `count`     | `number`  | Number of deals returned                     | `174`                                            |
| `list`      | `array`   | Deals matching the filters                   |                                                  |

**Deal object (each item in `list`)**

| **Field**                        | **Type**   | **Purpose**                                                            | **Sample**                          |
|----------------------------------|------------|------------------------------------------------------------------------|-------------------------------------|
| `_id`                            | `string`   | Unique ID of the deal                                                  | `6ae093057cffc17b864b03d8`          |
| `reference_id`                   | `string`   | ID of the source record the deal was derived from                      | `6ae092be7cffc17b864b03d1`          |
| `company_name`                   | `string`   | Company involved in the deal                                           | `Example Company`                   |
| `final_company_name`             | `string`   | Normalised company name                                                | `Example Company`                   |
| `website_legal_name`             | `string`   | Legal name found on the company website (may be empty)                | `""`                                |
| `title`                          | `string`   | Headline of the source news article                                    | `Example Company eyes PE fundraise` |
| `news_url`                       | `string`   | URL of the source article                                              | `https://example.com/news/...`      |
| `snippet`                        | `string`   | Short excerpt from the article                                         |                                     |
| `deal_summary`                   | `string`   | Summary of the deal                                                    |                                     |
| `extracted_news`                 | `string`   | Extracted article text (may be empty)                                  | `""`                                |
| `date`                           | `string`   | Date of the deal item (ISO 8601, UTC)                                  | `2026-10-27T12:00:19.674664+00:00`  |
| `published_date`                 | `string`   | Article publish date (may be empty)                                    | `""`                                |
| `type_of_funding_source`         | `string`   | Deal type                                                              | `funding`                           |
| `deal_size`                      | `string`   | Human-readable deal size                                               | `₹1,000 Cr`                         |
| `deal_size_actual`               | `string`   | Deal size as a plain number (appears to be in crore for INR deals)     | `1000`                              |
| `deal_amount`                    | `number`   | Deal amount in absolute currency units                                 | `10000000000`                       |
| `deal_currency`                  | `string`   | Currency of `deal_amount`                                              | `INR`                               |
| `funding_series`                 | `string`   | Funding round or series (may be empty)                                 | `Series B`                          |
| `stake_percentage`               | `number`   | Stake being sold or acquired, in percent (0 if unknown)                | `0`                                 |
| `final_market_cap`               | `number`   | Market cap, if known (0 or null otherwise)                             | `0`                                 |
| `deal_seller_name`               | `string`   | Seller or issuer                                                       |                                     |
| `deal_buyer_name`                | `string`   | Buyer or acquirer (may be empty)                                       | `""`                                |
| `deal_people`                    | `array`    | Names of people linked to the deal                                     | `["***"]`                           |
| `deal_investor`                  | `array`    | Investors in the deal                                                  | `[]`                                |
| `deal_bankers`                   | `array`    | Investment bankers advising on the deal                                | `["Example Capital"]`               |
| `key_stakeholders`               | `array`    | Other key stakeholders                                                 | `[]`                                |
| `key_industry`                   | `string`   | Industry of the company                                                | `Healthcare Services`               |
| `key_city`                       | `string`   | City of the company                                                    | `Bangalore`                         |
| `key_country`                    | `string`   | Country of the company                                                 | `india`                             |
| `cin`                            | `string`   | Corporate Identification Number (may be null)                          | `U00000KA2003PTC000000`             |
| `website_url`                    | `string`   | Company website (may be null)                                          | `https://example.com`               |
| `website_summary`                | `string`   | Summary of the website (may be empty)                                  | `""`                                |
| `wealth_manager_relevance_score` | `number`   | Relevance score for wealth managers                                    | `75`                                |
| `founders_promotors`             | `object`   | Founders, promoters, investors, CEO and CFO of the company (see below) |                                     |
| `people_*` / `people_*_cfo`      | `string`   | Primary contact and CFO details. Contact fields are masked as `**********` in this response | `**********`   |
| `is_story_event`                 | `string`   | Whether the item is a news event or a story                            | `event`                             |
| `exclusive_deal`                 | `number`   | Exclusive deal flag (`1` = exclusive)                                  | `1`                                 |
| `just_in`                        | `boolean`  | Whether the deal was recently added                                    | `false`                             |
| `active`                         | `boolean`  | Whether the deal is active                                             | `true`                              |
| `deal_notes`                     | `string`   | Internal notes (not always present)                                    |                                     |
| `document_url`                   | `string`   | Attached document URL (not always present)                             |                                     |
| `search_string`                  | `string`   | Search text used to match the deal (may be empty)                      | `""`                                |
| `shared`                         | `boolean`  | Present only on some deals                                             | `true`                              |
| `createdAt`, `updatedAt`         | `string`   | Record timestamps (ISO 8601, UTC)                                      | `2026-10-27T12:02:06.224Z`          |

**`founders_promotors` object**

| **Field**                                           | **Type**  | **Purpose**                                                                                       |
|-----------------------------------------------------|-----------|---------------------------------------------------------------------------------------------------|
| `promoters`, `founders`, `investors`                | `array`   | People or entities, each with `name`, `designation`, `company_name`, `entity_type`                |
| `all_people_involved`                               | `array`   | Same shape as above plus `user_type` (`founder`, `director`, `executive`, `advisor`, `employee`)  |
| `ceo`, `cfo`                                        | `string`  | Name of the CEO and CFO                                                                           |
| `company_name`, `company_legal_name`                | `string`  | Company name and legal name                                                                       |
| `company_location_city`, `company_location_country` | `string`  | Company location                                                                                  |

---

## 3. get_contact_details

Creates a request to retrieve a person's contact details (phone, email and other available contact info). For privacy, the details are **not returned in the response**. The response contains a link, and the user must open it to view them.

### Input

Identify the person in **one** of three ways:

| **Option** | **Fields**                    |
|------------|-------------------------------|
| A          | `full_name` + `company_name`  |
| B          | `linkedin_url`                |
| C          | `din_number`                  |

| **Field**      | **Type**  | **Purpose**                                                        | **Sample**              |
|----------------|-----------|--------------------------------------------------------------------|-------------------------|
| `full_name`    | `string`  | Full name of the person                                            | `"***"`                 |
| `company_name` | `string`  | The person's company (required with `full_name`)                   | `"Example Pvt Ltd"`     |
| `linkedin_url` | `string`  | LinkedIn profile URL of the person, or LinkedIn URL of the company | `"***"`                 |
| `din_number`   | `string`  | Director Identification Number (DIN)                               | `"***"`                 |

```json
{
    "linkedin_url": "***"
}
```

### Output

The response is plain text: a confirmation message followed by a link.

```
Your request has been submitted. We're retrieving the contact details and they'll be ready shortly at the link.
https://app.affluense.ai/openprofile/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx_XXXXXX
```

| **Part**  | **Type**  | **Purpose**                                                                              | **Sample**                                                                         |
|-----------|-----------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| Message   | `string`  | Confirms the request was submitted                                                       | `Your request has been submitted. ...`                                             |
| Link      | `string`  | URL where the contact details can be viewed once they are ready (may take a short while) | `https://app.affluense.ai/openprofile/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx_XXXXXX` |

---

## 4. get_full_profile

Creates a request to build a 360° enriched profile of a person or company, covering personal, professional and financial angles (background, career history, company affiliations, financial standing and other insights). As with contact details, the profile is **not returned in the response**. The response contains a link, and the user must open it to view the profile.

### Input

Same identification options as `get_contact_details`.

| **Field**      | **Type**  | **Purpose**                                                        | **Sample**              |
|----------------|-----------|--------------------------------------------------------------------|-------------------------|
| `full_name`    | `string`  | Full name of the person                                            | `"***"`                 |
| `company_name` | `string`  | The person's company (required with `full_name`)                   | `"Example Pvt Ltd"`     |
| `linkedin_url` | `string`  | LinkedIn profile URL of the person, or LinkedIn URL of the company | `"***"`                 |
| `din_number`   | `string`  | Director Identification Number (DIN)                               | `"***"`                 |

```json
{
    "linkedin_url": "***"
}
```

### Output

The response is plain text: a confirmation message followed by a link.

```
Your request has been submitted. We're building the profile and it will be ready shortly at the link.
https://app.affluense.ai/openprofile/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx_XXXXXX
```

| **Part**  | **Type**  | **Purpose**                                                                   | **Sample**                                                                         |
|-----------|-----------|-------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| Message   | `string`  | Confirms the request was submitted                                            | `Your request has been submitted. ...`                                             |
| Link      | `string`  | URL where the profile can be viewed once it is ready (may take a short while) | `https://app.affluense.ai/openprofile/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx_XXXXXX` |

---

## 5. get_crm_master_data

Returns the organisation's CRM reference data: the lead statuses (in pipeline order), the zones, and the CRM users. Call it first whenever you need a valid `status` or `zone` value, or a user id for assigning TLs and RMs.

### Input

None.

```json
{}
```

### Output

```json
{
    "message": "CRM master data fetched",
    "data": {
        "statuses": [
            {
                "_id": "xxxxxxxxxxxxxxxxxxxxxxxx",
                "organisationId": "xxxxxxxxxxxxxxxxxxxxxxxx",
                "label": "1.Demo Call",
                "order": 2,
                "masterStatusId": "",
                "isActive": true,
                "createdAt": "2026-04-28T06:53:35.552Z",
                "updatedAt": "2026-04-29T06:49:33.027Z"
            }
        ],
        "zones": ["North", "South", "East", "West"],
        "users": [
            {
                "id": "xxxxxxxxxxxxxxxxxxxxxxxx",
                "name": "***",
                "email": "***",
                "role": "RM",
                "zone": "North",
                "zoneOwner": [],
                "teamLead": "***"
            }
        ]
    }
}
```

### Definition

| **Field**    | **Type**  | **Purpose**                                  | **Sample**                     |
|--------------|-----------|----------------------------------------------|--------------------------------|
| `statuses`   | `array`   | Pipeline statuses, ordered by `order`        |                                |
| `zones`      | `array`   | Zone names                                   | `["North", "South"]`           |
| `users`      | `array`   | CRM users who can be assigned to leads       |                                |

**Status object (each item in `statuses`)**

| **Field**        | **Type**   | **Purpose**                                                      | **Sample**                  |
|------------------|------------|------------------------------------------------------------------|-----------------------------|
| `_id`            | `string`   | Status id (can be passed as `status`)                            | `xxxxxxxxxxxxxxxxxxxxxxxx`  |
| `label`          | `string`   | Status label (can be passed as `status`)                         | `1.Demo Call`               |
| `order`          | `number`   | Position in the pipeline                                         | `2`                         |
| `masterStatusId` | `string`   | Platform-level status this maps to (may be empty)                | `""`                        |
| `isActive`       | `boolean`  | Whether the status is in use                                     | `true`                      |

**User object (each item in `users`)**

| **Field**    | **Type**          | **Purpose**                                         | **Sample**                  |
|--------------|-------------------|-----------------------------------------------------|-----------------------------|
| `id`         | `string`          | User id, used for `add_tls` / `add_rms` etc.        | `xxxxxxxxxxxxxxxxxxxxxxxx`  |
| `name`       | `string`          | User's name                                         | `***`                       |
| `email`      | `string`          | User's email                                        | `***`                       |
| `role`       | `string`          | `ADMIN`, `TL` (team lead) or `RM`                   | `RM`                        |
| `zone`       | `string \| null`  | User's own zone                                     | `North`                     |
| `zoneOwner`  | `array`           | Zones this user owns                                | `[]`                        |
| `teamLead`   | `string \| null`  | Name of the user's team lead                        | `***`                       |

---

## 6. get_crm_leads_and_customers

Reads the organisation's existing CRM leads and customers. Use it for questions about your own pipeline, follow-ups, deal sizes or assigned RMs, or to build a cohort. It is **not** for finding new prospects (use `prospect_discovery` for that).

### Input

| **Field**          | **Type**   | **Required** | **Purpose**                                                                      | **Sample**              |
|--------------------|------------|--------------|----------------------------------------------------------------------------------|-------------------------|
| `action`           | `string`   | Yes          | `summary` (counts), `search` (filtered, paginated list) or `get` (one record)    | `"search"`              |
| `id`               | `string`   | For `get`    | Lead/customer `_id`                                                              | `"xxxxxxxx..."`         |
| `record_type`      | `string`   | No           | `leads`, `customers` or `all`. Defaults to `all`                                 | `"leads"`               |
| `query`            | `string`   | No           | Free text across company, contact, email, phone, designation, location, remarks  | `"Singapore"`           |
| `status`           | `string`   | No           | Status label or id (see `get_crm_master_data`)                                   | `"1.Demo Call"`         |
| `priority`         | `string`   | No           | `high`, `medium` or `low`                                                        | `"high"`                |
| `zone`             | `string`   | No           | Zone name (see `get_crm_master_data`)                                            | `"North"`               |
| `assigned_rm`      | `string`   | No           | RM name (partial match) or user id; comma-separate several to match any          | `"***"`                 |
| `assigned_tl`      | `string`   | No           | TL name (partial match) or user id; comma-separate several to match any          | `"***"`                 |
| `deal_size_min`    | `number`   | No           | Minimum deal size (₹ Cr)                                                         | `1`                     |
| `deal_size_max`    | `number`   | No           | Maximum deal size (₹ Cr)                                                         | `10`                    |
| `follow_up_after`  | `string`   | No           | ISO date/time; follow-up on or after this                                        | `"2026-12-01"`          |
| `follow_up_before` | `string`   | No           | ISO date/time; follow-up on or before this                                       | `"2026-12-31"`          |
| `min_age_days`     | `number`   | No           | Only records at least this many days old (`computedAge`)                         | `30`                    |
| `sort_by`          | `string`   | No           | `followUpAt`, `dealSize`, `computedAge`, `updatedAt` or `companyName`            | `"followUpAt"`          |
| `sort_dir`         | `string`   | No           | `asc` or `desc`                                                                  | `"asc"`                 |
| `limit`            | `integer`  | No           | Page size, 1–100. Defaults to 50                                                 | `50`                    |
| `offset`           | `integer`  | No           | Pagination offset. Defaults to 0                                                 | `0`                     |

```json
{
    "action": "search",
    "status": "1.Demo Call",
    "sort_by": "followUpAt",
    "sort_dir": "asc",
    "limit": 50
}
```

### Output: `summary`

```json
{
    "totalLeads": 759,
    "totalCustomers": 15,
    "matching": 774,
    "byStatus": { "0.Lead": 74, "1.Demo Call": 17, "9.Closed Won": 38 },
    "byPriority": { "high": 41, "medium": 664, "low": 1, "unknown": 68 },
    "byZone": { "North": 773, "South": 1 },
    "byRM": { "***": 34 },
    "byTL": { "***": 585 },
    "totalDealSize": 254.89
}
```

| **Field**        | **Type**  | **Purpose**                                                        |
|------------------|-----------|--------------------------------------------------------------------|
| `totalLeads`     | `number`  | Number of leads                                                    |
| `totalCustomers` | `number`  | Number of customers                                                |
| `matching`       | `number`  | Records matching the filters                                       |
| `byStatus`, `byPriority`, `byZone` | `object` | Counts per value (`unknown` = priority not set)        |
| `byRM`, `byTL`   | `object`  | Counts per RM / TL. A lead is counted once for each assigned RM/TL, so these totals can exceed the number of leads |
| `totalDealSize`  | `number`  | Sum of deal sizes (₹ Cr)                                           |

### Output: `search`

```json
{
    "total": 774,
    "offset": 0,
    "limit": 1,
    "hasMore": true,
    "results": [
        {
            "_id": "xxxxxxxxxxxxxxxxxxxxxxxx",
            "companyName": "Example Company",
            "contactPerson": "***",
            "contactEmail": "***",
            "contactPhone": "",
            "personDesignation": "",
            "location": "***",
            "zone": "North",
            "dealSize": 0,
            "priority": "medium",
            "statusId": "xxxxxxxxxxxxxxxxxxxxxxxx",
            "statusLabel": "0.Lead",
            "assignedTLs": ["xxxxxxxxxxxxxxxxxxxxxxxx"],
            "assignedRMs": ["xxxxxxxxxxxxxxxxxxxxxxxx"],
            "assignedTLNames": ["***"],
            "assignedRMNames": ["***"],
            "followUpAt": "2026-12-07T11:00",
            "computedAge": 0,
            "ageingDays": 0,
            "isCRM": false,
            "crmType": "",
            "crmRMName": "",
            "closedAt": null,
            "remarks": "***",
            "isActive": true,
            "createdAt": "2026-12-04T15:44:36.002Z",
            "updatedAt": "2026-12-04T15:53:13.952Z",
            "recordType": "lead"
        }
    ]
}
```

| **Field**                              | **Type**          | **Purpose**                                                |
|----------------------------------------|-------------------|------------------------------------------------------------|
| `total`                                | `number`          | Records matching the filters                               |
| `offset`, `limit`                      | `number`          | Page position and size                                     |
| `hasMore`                              | `boolean`         | `true` if more pages remain; increase `offset` to continue |
| `results`                              | `array`           | Lead/customer records (see below)                          |

**Lead record (each item in `results`)**

| **Field**                              | **Type**          | **Purpose**                                                | **Sample**             |
|----------------------------------------|-------------------|------------------------------------------------------------|------------------------|
| `_id`                                  | `string`          | Lead id, used by `get_crm_lead_details` and `update_crm_lead` | `xxxxxxxx...`       |
| `recordType`                           | `string`          | `lead` or `customer`                                       | `lead`                 |
| `companyName`                          | `string`          | Company                                                    | `Example Company`      |
| `contactPerson`, `contactEmail`, `contactPhone`, `personDesignation` | `string` | Contact details                          |                        |
| `location`, `zone`                     | `string`          | Location and zone                                          | `North`                |
| `dealSize`                             | `number`          | Deal size in ₹ Cr                                          | `0`                    |
| `priority`                             | `string`          | `high`, `medium` or `low`                                  | `medium`               |
| `statusId`, `statusLabel`              | `string`          | Pipeline status                                            | `0.Lead`               |
| `assignedTLs`, `assignedRMs`           | `array`           | Assigned team lead / RM user ids                           |                        |
| `assignedTLNames`, `assignedRMNames`   | `array`           | Assigned team lead / RM names                              | `["***"]`              |
| `followUpAt`                           | `string`          | Next follow-up, `YYYY-MM-DDTHH:mm` (IST)                   | `2026-12-07T11:00`     |
| `computedAge`, `ageingDays`            | `number`          | Age of the record in days                                  | `0`                    |
| `isCRM`, `crmType`, `crmRMName`        | `boolean`/`string`| Link to an external CRM, if any                            | `false`                |
| `closedAt`                             | `string \| null`  | When the lead was closed                                   | `null`                 |
| `remarks`                              | `string`          | Free-text remarks                                          |                        |
| `isActive`                             | `boolean`         | Whether the record is active                               | `true`                 |
| `createdAt`, `updatedAt`               | `string`          | Record timestamps (ISO 8601, UTC)                          |                        |

### Output: `get`

Returns the single record identified by `id`, in the same shape as a search result.

---

## 7. get_crm_lead_details

Returns the full details of one lead or customer, together with its activity history: change logs, meeting notes, emails and phone calls. Use it after `get_crm_leads_and_customers` when more detail is needed on one record.

### Input

| **Field**  | **Type**  | **Required** | **Purpose**                                                   | **Sample**        |
|------------|-----------|--------------|---------------------------------------------------------------|-------------------|
| `lead_id`  | `string`  | Yes          | `_id` of the lead/customer from `get_crm_leads_and_customers` | `"xxxxxxxx..."`   |

```json
{
    "lead_id": "xxxxxxxxxxxxxxxxxxxxxxxx"
}
```

### Output

```json
{
    "message": "CRM lead details fetched",
    "data": {
        "type": "lead",
        "lead": {
            "_id": "xxxxxxxxxxxxxxxxxxxxxxxx",
            "companyName": "Example Company",
            "contactPerson": "***",
            "aum": 0,
            "linkedInUrl": "",
            "requestType": "AUTO",
            "allocationDate": "2026-12-04T15:44:36.001Z",
            "assignedPairs": [{ "tl": "***", "rm": "***" }],
            "statusLabel": "0.Lead"
        },
        "logs": [
            {
                "_id": "xxxxxxxxxxxxxxxxxxxxxxxx",
                "performedBy": "***",
                "action": "LEAD_UPDATED",
                "changes": [
                    { "field": "followUpAt", "oldValue": null, "newValue": "2026-12-07 11:00" }
                ],
                "message": "Updated fields: Follow-up Date, Remarks",
                "createdAt": "2026-12-04T15:53:14.055Z"
            }
        ],
        "meetingNotes": [],
        "emailCommunications": [],
        "phoneCommunications": []
    }
}
```

The sample shows a subset of fields; responses can be large when a lead has many emails.

### Definition

| **Field**              | **Type**  | **Purpose**                                                                                     |
|------------------------|-----------|-------------------------------------------------------------------------------------------------|
| `type`                 | `string`  | `lead` or `customer`                                                                            |
| `lead`                 | `object`  | Every field of the search record, plus `organisationId`, `createdBy`, `aum`, `linkedInUrl`, `enrichmentUid`, `sourceUrl`, `reqId`, `reqSrc`, `requestType`, `allocationDate`, `assignedPairs` (TL/RM pairs) and `assignedTLName` / `assignedRMName` |
| `logs`                 | `array`   | Change history: `performedBy`, `action` (e.g. `LEAD_UPDATED`), `changes` (`field`, `oldValue`, `newValue`), `message`, `createdAt` |
| `meetingNotes`         | `array`   | Recorded meetings: `name`, `url`, `tldvCreatedAt`, `participants`, `structuredNotes`, `topics`, `notesFormattedPlainText` |
| `emailCommunications`  | `array`   | Linked emails: `subject`, `from`, `to`, `cc`, `direction`, `snippet`, `body_text`, `body_html`, `received_at`, `thread_id`, `attachments` and more |
| `phoneCommunications`  | `array`   | Linked phone calls                                                                              |

---

## 8. create_crm_lead

Creates a **new** CRM lead. Before creating, it checks the organisation for an existing lead with the same email, the same phone number, or the same contact person **and** company name. If a match exists, nothing is created and the match is returned in `duplicates`; to change that lead, use `update_crm_lead` with its `_id`.

**This writes to the CRM.** The assistant should state the details and get the user's confirmation before calling it.

### Input

| **Field**            | **Type**  | **Required** | **Purpose**                                                         | **Sample**              |
|----------------------|-----------|--------------|---------------------------------------------------------------------|-------------------------|
| `company_name`       | `string`  | Yes          | Company name                                                        | `"Example Pvt Ltd"`     |
| `contact_person`     | `string`  | No           | Contact person's full name                                          | `"***"`                 |
| `contact_email`      | `string`  | No           | Email; several can be comma-separated                               | `"***"`                 |
| `contact_phone`      | `string`  | No           | Phone; several can be comma-separated                               | `"***"`                 |
| `person_designation` | `string`  | No           | Job title                                                           | `"CFO"`                 |
| `linkedin_url`       | `string`  | No           | LinkedIn URL                                                        | `"***"`                 |
| `location`           | `string`  | No           | Location                                                            | `"Mumbai"`              |
| `zone`               | `string`  | No           | Zone name. Defaults to the caller's own zone                        | `"West"`                |
| `status`             | `string`  | No           | Status label or id. Defaults to the first pipeline status           | `"0.Lead"`              |
| `priority`           | `string`  | No           | `high`, `medium` or `low`. Defaults to `medium`                     | `"high"`                |
| `deal_size`          | `number`  | No           | Deal size in ₹ Cr                                                   | `5`                     |
| `aum`                | `number`  | No           | AUM in ₹ Cr                                                         | `250`                   |
| `follow_up_at`       | `string`  | No           | Follow-up, `YYYY-MM-DD HH:mm` in IST                                | `"2026-12-10 11:00"`    |
| `remarks`            | `string`  | No           | Free-text remarks                                                   | `"***"`                 |

```json
{
    "company_name": "Example Pvt Ltd",
    "contact_person": "***",
    "contact_email": "***",
    "contact_phone": "***",
    "priority": "high",
    "follow_up_at": "2026-12-10 11:00"
}
```

### Behaviour

- A TL or RM who creates a lead is assigned to it automatically.
- Admins and zone owners assign TLs/RMs afterwards with `update_crm_lead` (`add_tls` / `add_rms`).
- If a duplicate is found, nothing is created and the response lists the matching lead(s) in `duplicates`.

---

## 9. update_crm_lead

Updates fields on **one** existing lead or customer. Only the fields you pass are changed.

**This writes to the CRM.** The assistant should state the intended changes and get the user's confirmation first. When updating several leads, summarise all the changes, ask for confirmation once, then call the tool once per lead.

### Input

| **Field**            | **Type**   | **Required** | **Purpose**                                                    | **Sample**              |
|----------------------|------------|--------------|----------------------------------------------------------------|-------------------------|
| `lead_id`            | `string`   | Yes          | `_id` of the lead/customer                                     | `"xxxxxxxx..."`         |
| `company_name`       | `string`   | No           | Company name                                                   | `"Example Pvt Ltd"`     |
| `contact_person`, `contact_email`, `contact_phone`, `person_designation`, `linkedin_url`, `location` | `string` | No | Contact details | `"***"` |
| `status`             | `string`   | No           | Status label or id                                             | `"1.Demo Call"`         |
| `priority`           | `string`   | No           | `high`, `medium` or `low`                                      | `"high"`                |
| `deal_size`          | `number`   | No           | Deal size in ₹ Cr                                              | `5`                     |
| `aum`                | `number`   | No           | AUM in ₹ Cr                                                    | `250`                   |
| `follow_up_at`       | `string`   | No           | `YYYY-MM-DD HH:mm` in IST. An empty string clears it           | `"2026-12-10 11:00"`    |
| `remarks`            | `string`   | No           | New remarks. **Replaces** the existing remarks                 | `"***"`                 |
| `add_tls`            | `array`    | No           | User ids of team leads to add                                  | `["xxxxxxxx..."]`       |
| `remove_tls`         | `array`    | No           | User ids of team leads to remove                               | `["xxxxxxxx..."]`       |
| `add_rms`            | `array`    | No           | User ids of RMs to add                                         | `["xxxxxxxx..."]`       |
| `remove_rms`         | `array`    | No           | User ids of RMs to remove                                      | `["xxxxxxxx..."]`       |

```json
{
    "lead_id": "xxxxxxxxxxxxxxxxxxxxxxxx",
    "status": "1.Demo Call",
    "contact_email": "***",
    "follow_up_at": "2026-12-10 11:00",
    "add_rms": ["xxxxxxxxxxxxxxxxxxxxxxxx"]
}
```

### Behaviour

- TL and RM changes use **user ids** from `get_crm_master_data` (`users`). People not mentioned stay assigned. If two users share a name, ask which one; never guess.
- Permissions and team/zone rules are enforced; a rejected change returns an error explaining why.
- It cannot change the zone or delete records.

---

## 10. list_organisations

Returns organisations with their plan, credits and expiries, active status, contact details and platform features. Superadmins see all organisations; other users see only their own.

### Input

| **Field**  | **Type**   | **Required** | **Purpose**                                  | **Sample**        |
|------------|------------|--------------|----------------------------------------------|-------------------|
| `query`    | `string`   | No           | Filter by organisation name (partial match)  | `"capital"`       |
| `active`   | `boolean`  | No           | Filter by active status                      | `true`            |

```json
{
    "query": "capital",
    "active": true
}
```

### Output

```json
{
    "total": 337,
    "results": [
        {
            "_id": "xxxxxxxxxxxxxxxxxxxxxxxx",
            "name": "example.com",
            "plan": "growth",
            "active": true,
            "credit": 500,
            "expiry": "2027-02-04T18:30:00.000Z",
            "mobile_credit": 0,
            "mobile_expiry": "2026-06-27T19:52:50.276Z",
            "enrichment_credit": 0,
            "enrichment_expiry": "2026-08-24T18:30:00.000Z",
            "live_deals_credit": 100,
            "live_deals_expiry": "2027-01-31T18:30:00.000Z",
            "email": "***",
            "mobile": "***",
            "url": "https://www.example.com",
            "platform_features": {
                "live_deals": {
                    "live_deals_credit_mode": "live_deals_credit",
                    "live_deals_contacts": true,
                    "live_deals_start_date": "2026-07-31T18:30:00.000Z"
                }
            },
            "crmconnectId": "xxxxxxxxxxxxxxxxxxxxxxxx",
            "createdAt": "2026-06-29T04:43:27.645Z",
            "updatedAt": "2026-12-05T00:00:00.833Z"
        }
    ]
}
```

### Definition

| **Field**                                  | **Type**            | **Purpose**                                                    |
|--------------------------------------------|---------------------|----------------------------------------------------------------|
| `total`                                    | `number`            | Number of organisations returned                               |
| `_id`, `name`                              | `string`            | Organisation id (used as `organisation_id` elsewhere) and name |
| `plan`                                     | `string`            | Plan name                                                      |
| `active`                                   | `boolean`           | Whether the organisation is active                             |
| `credit`, `expiry`                         | `number` / `string` | Main credit balance and expiry                                 |
| `mobile_credit`, `mobile_expiry`           | `number` / `string` | Mobile (contact) credit balance and expiry                     |
| `enrichment_credit`, `enrichment_expiry`   | `number` / `string` | Enrichment credit balance and expiry                           |
| `live_deals_credit`, `live_deals_expiry`   | `number` / `string` | Live deals credit and expiry (not present on all organisations)|
| `email`, `mobile`, `url`                   | `string`            | Organisation contact details                                   |
| `platform_features`                        | `object`            | Enabled features, e.g. `live_deals` settings (not always present) |
| `crmconnectId`                             | `string`            | Linked CRM connection id (not always present)                  |
| `createdAt`, `updatedAt`                   | `string`            | Record timestamps (ISO 8601, UTC)                              |

---

## 11. get_organisation_credit_usage

Returns the credit usage report for an organisation: total credits used, plan type, remaining enrichment credit, and per-user usage with weekly and monthly breakdowns.

What you see depends on your role: superadmins can view any organisation by passing `organisation_id`, admins see their own organisation, and regular users see only their own usage.

### Input

| **Field**          | **Type**  | **Required** | **Purpose**                                                         | **Sample**         |
|--------------------|-----------|--------------|---------------------------------------------------------------------|--------------------|
| `credit_type`      | `string`  | No           | `enrichment` or `contact`. Defaults to `enrichment`                 | `"contact"`        |
| `from_date`        | `string`  | No           | Start date, `YYYY-MM-DD`. No lower bound if omitted                 | `"2026-12-01"`     |
| `to_date`          | `string`  | No           | End date, `YYYY-MM-DD`. No upper bound if omitted                   | `"2026-12-31"`     |
| `organisation_id`  | `string`  | No           | Superadmin only (from `list_organisations`). Defaults to your own   | `"xxxxxxxx..."`    |

```json
{
    "credit_type": "enrichment",
    "from_date": "2026-12-01"
}
```

### Output

```json
{
    "message": "Credit usage fetched",
    "organisation": {
        "_id": "xxxxxxxxxxxxxxxxxxxxxxxx",
        "name": "Example Organisation"
    },
    "total": 14,
    "planType": "Centralized",
    "enrichmentCredit": 3734,
    "data": [
        {
            "userId": "xxxxxxxxxxxxxxxxxxxxxxxx",
            "name": "***",
            "role": "user",
            "status": "Active",
            "createdAt": "2026-09-17T05:44:41.989Z",
            "totalCredit": 5,
            "consumedCredit": 5,
            "creditLeft": 0,
            "utilization": 100,
            "firstLogin": "2026-09-20T16:13:57.573Z",
            "lastLogin": "2026-12-02T06:45:54.344Z",
            "weeklyBreakdown": [
                {
                    "weekStart": "2026-11-29T00:00:00.000Z",
                    "weekEnd": "2026-12-05T23:59:59.999Z",
                    "label": "This Week",
                    "credits": 5,
                    "uploads": 5
                }
            ],
            "monthlyBreakdown": [
                { "year": 2026, "month": 12, "label": "Dec 2026", "credits": 5, "uploads": 5 }
            ]
        }
    ]
}
```

### Definition

| **Field**            | **Type**  | **Purpose**                                                         | **Sample**        |
|----------------------|-----------|---------------------------------------------------------------------|-------------------|
| `organisation`       | `object`  | `_id` and `name` of the organisation                                |                   |
| `total`              | `number`  | Number of user records in `data`                                    | `14`              |
| `planType`           | `string`  | Plan type                                                           | `Centralized`     |
| `enrichmentCredit`   | `number`  | Remaining enrichment credit for the organisation                    | `3734`            |
| `data`               | `array`   | Per-user usage (see below)                                          |                   |

**User usage object (each item in `data`)**

| **Field**                                    | **Type**          | **Purpose**                                                  |
|----------------------------------------------|-------------------|--------------------------------------------------------------|
| `userId`, `name`, `role`, `status`           | `string`          | User identity, role (`superadmin`, `admin`, `user`) and `Active` / `Inactive` |
| `totalCredit`, `consumedCredit`, `creditLeft`| `number`          | Credits in the selected date range                           |
| `utilization`                                | `number`          | Percent of credit used                                       |
| `firstLogin`, `lastLogin`, `createdAt`       | `string \| null`  | Timestamps (ISO 8601, UTC)                                   |
| `weeklyBreakdown`                            | `array`           | Last week and this week: `weekStart`, `weekEnd`, `label`, `credits`, `uploads` |
| `monthlyBreakdown`                           | `array`           | Recent months: `year`, `month`, `label`, `credits`, `uploads` |

---

# Notes

- `get_contact_details` and `get_full_profile` return a link, not the data itself. The user must open the link to view the result. Results may take a short while to become available after the request.
- Provide a single identifier option (name + company, LinkedIn URL, or DIN). A name alone is not enough.
- `prospect_discovery` returns people matching the query. To get a person's contact details or full profile, pass their name and company, or LinkedIn URL, to `get_contact_details` or `get_full_profile`.
- `get_latest_deals` returns an object with `count` and a `list` of deals. Without date filters it covers the last year, and without `deal_type` it includes all deal types.
- Deal responses can be large (a one-month `funding` query returned 174 deals). Narrow with `search_query`, deal size or a shorter date range.
- Contact fields in the deal object (`people_email`, `people_phone`, and similar) are masked. Use `get_contact_details` to request them.
- Dates use `YYYY-MM-DD`. CRM follow-up times (`follow_up_at`) use `YYYY-MM-DD HH:mm` in IST.
- `get_crm_leads_and_customers` is for your own CRM records; `prospect_discovery` is for finding new prospects.
- To build a CRM cohort, call `get_crm_leads_and_customers` with `action: "search"` and your filters, then page with `offset` until `hasMore` is `false`.
- Call `get_crm_master_data` first to get valid `status` and `zone` values and the user ids needed for `add_tls` / `add_rms`.
- `create_crm_lead` and `update_crm_lead` write to the CRM. The assistant should confirm the details with the user before calling them. `update_crm_lead` cannot change the zone or delete records, and `remarks` replaces the existing text.
- CRM deal size and AUM are in ₹ Cr.
- `get_crm_lead_details` can return large responses when a lead has many linked emails.
- `list_organisations` returns every organisation for superadmins (300+ records). Narrow with `query` or `active`.
- In the samples in this document, personal information (names, emails, phone numbers, LinkedIn URLs, remarks) is replaced with `***`, and ids with `xxxxxxxx`.