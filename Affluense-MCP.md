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
| `create_crm_lead`             | Create a