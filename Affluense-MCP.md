# Affluense MCP Server

Endpoint: `https://api.affluense.ai/mcp`

The Affluense MCP server lets AI assistants (such as Claude) look up prospects, profiles, contact details and deals using your Affluense organisation's data.

# Authentication

The Affluense MCP server uses OAuth. There is no API key or secret to configure.

1. In your MCP client (for example Claude), add a new connector and enter the server URL: `https://api.affluense.ai/mcp`
2. You are redirected to the Affluense login page.
3. Sign in with your Affluense credentials, or choose **Sign in with Google**. Google sign-in is available on the Affluense login page.
4. You are returned to your MCP client, and the connector is ready to use.

Requests run as the signed-in Affluense user and organisation. Access, permissions and credit checks follow the same process as the Affluense REST API.

# Credits

Using the MCP server does not use any extra credits. Usage is part of your standard Affluense credits, and credit checks follow the same process as the Affluense REST API.

# Tools

| **Tool**              | **Purpose**                                                 | **Returns**                                 |
|-----------------------|-------------------------------------------------------------|---------------------------------------------|
| `prospect_discovery`  | Find prospects/campaign targets from a plain-English query  | Object with matching `people` and counts    |
| `get_latest_deals`    | Trending deals from public sources, with filters            | Object with `count` and `list` of deals     |
| `get_contact_details` | Request a person's phone, email and other contact info      | Confirmation message and a link             |
| `get_full_profile`    | Request a 360° profile of a person or company               | Confirmation message and a link             |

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
                "avatar": "https://media.licdn.com/dms/image/xxxxxxxx",
                "name": "Jane Doe",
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
| `avatar`               | `string`  | Profile photo URL (not always present)         | `https://media.licdn.com/dms/...` |
| `name`                 | `string`  | Full name                                      | `Jane Doe`                        |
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
                "deal_people": ["Jane Doe", "John Smith"],
                "deal_investor": [],
                "deal_bankers": ["Example Capital"],
                "key_industry": "Healthcare Services",
                "key_city": "Bangalore",
                "key_country": "india",
                "wealth_manager_relevance_score": 75,
                "founders_promotors": {
                    "promoters": [
                        {
                            "name": "Jane Doe",
                            "designation": "Chairman and Managing Director",
                            "company_name": "Example Company",
                            "entity_type": "individual"
                        }
                    ],
                    "founders": [],
                    "investors": [],
                    "all_people_involved": [
                        {
                            "name": "Jane Doe",
                            "designation": "Chairman and Managing Director",
                            "company_name": "Example Company",
                            "entity_type": "individual",
                            "user_type": "founder"
                        }
                    ],
                    "ceo": "Jane Doe",
                    "cfo": "John Smith",
                    "company_name": "Example Company",
                    "company_location_city": "Bengaluru",
                    "company_location_country": "India",
                    "company_legal_name": ""
                },
                "people_name": "JANE DOE",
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
| `website_legal_name`             | `string`   | Legal name found on the company website (may be empty)                 | `""`                                |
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
| `deal_people`                    | `array`    | Names of people linked to the deal                                     | `["Jane Doe"]`                      |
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

| **Field**      | **Type**  | **Purpose**                                                        | **Sample**                              |
|----------------|-----------|--------------------------------------------------------------------|-----------------------------------------|
| `full_name`    | `string`  | Full name of the person                                            | `"Jane Doe"`                            |
| `company_name` | `string`  | The person's company (required with `full_name`)                   | `"Example Pvt Ltd"`                     |
| `linkedin_url` | `string`  | LinkedIn profile URL of the person, or LinkedIn URL of the company | `"https://www.linkedin.com/in/janedoe"` |
| `din_number`   | `string`  | Director Identification Number (DIN)                               | `"01234567"`                            |

```json
{
    "linkedin_url": "https://www.linkedin.com/in/janedoe"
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

| **Field**      | **Type**  | **Purpose**                                                        | **Sample**                              |
|----------------|-----------|--------------------------------------------------------------------|-----------------------------------------|
| `full_name`    | `string`  | Full name of the person                                            | `"Jane Doe"`                            |
| `company_name` | `string`  | The person's company (required with `full_name`)                   | `"Example Pvt Ltd"`                     |
| `linkedin_url` | `string`  | LinkedIn profile URL of the person, or LinkedIn URL of the company | `"https://www.linkedin.com/in/janedoe"` |
| `din_number`   | `string`  | Director Identification Number (DIN)                               | `"01234567"`                            |

```json
{
    "linkedin_url": "https://www.linkedin.com/in/janedoe"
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

# Notes

- `get_contact_details` and `get_full_profile` return a link, not the data itself. The user must open the link to view the result. Results may take a short while to become available after the request.
- Provide a single identifier option (name + company, LinkedIn URL, or DIN). A name alone is not enough.
- `prospect_discovery` returns people matching the query. To get a person's contact details or full profile, pass their name and company, or LinkedIn URL, to `get_contact_details` or `get_full_profile`.
- `get_latest_deals` returns an object with `count` and a `list` of deals. Without date filters it covers the last year, and without `deal_type` it includes all deal types.
- Deal responses can be large (a one-month `funding` query returned 174 deals). Narrow with `search_query`, deal size or a shorter date range.
- Contact fields in the deal object (`people_email`, `people_phone`, and similar) are masked. Use `get_contact_details` to request them.
- Dates use `YYYY-MM-DD`.