# Affluense MCP Server

Endpoint: `https://api.affluense.ai/mcp`

The Affluense MCP server lets AI assistants (such as Claude) look up prospects, profiles, contact details and deals using your Affluense organisation's data.

# Authentication

Connect the server as a connector in your MCP client. Requests run as the authenticated Affluense user and organisation. <!-- TODO: confirm auth method (OAuth / API key headers) -->

# Tools

| **Tool**             | **Purpose**                                            | **Returns**                    |
|----------------------|--------------------------------------------------------|--------------------------------|
| `prospect_discovery` | Find prospects/campaign targets from a plain-English query | Matching results           |
| `get_latest_deals`   | Trending deals from public sources, with filters       | List of deals                  |
| `get_contact_details`| Request a person's phone, email and other contact info | Link to view the details       |
| `get_full_profile`   | Request a 360° profile of a person or company          | Link to view the profile       |

---

## 1. prospect_discovery

Runs a natural-language prospect or campaign discovery query.

### Input

| **Field**  | **Type**  | **Required** | **Purpose**                              | **Sample**                                          |
|------------|-----------|--------------|------------------------------------------|-----------------------------------------------------|
| `question` | `string`  | Yes          | Natural-language prospect/campaign criteria | `"CFOs of Bengaluru SaaS companies that raised funding this year"` |

```json
{
    "question": "CFOs of Bengaluru SaaS companies that raised funding this year"
}
```

### Output

```json
{
    <!-- TODO: paste real response -->
}
```

---

## 2. get_latest_deals

Returns trending deals curated from public sources for your organisation. All inputs are optional.

### Input

| **Field**          | **Type**  | **Required** | **Purpose**                                         | **Sample**     |
|--------------------|-----------|--------------|-----------------------------------------------------|----------------|
| `deal_type`        | `string`  | No           | Type of deal. Defaults to `all`                     | `"funding"`    |
| `deal_size_start`  | `string`  | No           | Minimum deal size (use together with `deal_size_end`) | `"10000000"` |
| `deal_size_end`    | `string`  | No           | Maximum deal size (use together with `deal_size_start`) | `"500000000"` |
| `deal_start_date`  | `string`  | No           | Start date, `YYYY-MM-DD`. Defaults to one year ago  | `"2026-01-01"` |
| `deal_end_date`    | `string`  | No           | End date, `YYYY-MM-DD`. Defaults to today           | `"2026-10-28"` |
| `search_query`     | `string`  | No           | Keyword, such as a company or location              | `"Mumbai"`     |

```json
{
    "deal_type": "funding",
    "deal_start_date": "2026-01-01",
    "deal_end_date": "2026-10-28",
    "search_query": "Mumbai"
}
```

### Output

```json
{
    <!-- TODO: paste real response -->
}
```

---

## 3. get_contact_details

Creates a request to retrieve a person's contact details. For privacy, the details are **not returned directly**; the result is a link the user must open to view them.

### Input

Identify the person in **one** of three ways:

| **Option** | **Fields**                          |
|------------|-------------------------------------|
| A          | `full_name` + `company_name`        |
| B          | `linkedin_url`                      |
| C          | `din_number`                        |

| **Field**      | **Type**  | **Purpose**                                                        | **Sample**                              |
|----------------|-----------|--------------------------------------------------------------------|-----------------------------------------|
| `full_name`    | `string`  | Full name of the person                                            | `"Jane Doe"`                            |
| `company_name` | `string`  | The person's company (required with `full_name`)                   | `"Example Pvt Ltd"`                     |
| `linkedin_url` | `string`  | LinkedIn profile URL of the person, or LinkedIn URL of the company | `"https://www.linkedin.com/in/janedoe"` |
| `din_number`   | `string`  | Director Identification Number (DIN)                               | `"01234567"`                            |

```json
{
    "full_name": "Jane Doe",
    "company_name": "Example Pvt Ltd"
}
```

### Output

The response contains a link to view the contact details.

```json
{
    <!-- TODO: paste real response (redact the link) -->
}
```

---

## 4. get_full_profile

Creates a request to build a 360° enriched profile of a person or company, covering personal, professional and financial angles (background, career history, company affiliations, financial standing and other insights). Returns a link where the result can be viewed.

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

```json
{
    <!-- TODO: paste real response (redact the link) -->
}
```

# Notes

- `get_contact_details` and `get_full_profile` return a link instead of the data itself. Open the link to view the result.
- Provide a single identifier option (name + company, LinkedIn URL, or DIN). Name alone is not enough.
- Dates use `YYYY-MM-DD`.