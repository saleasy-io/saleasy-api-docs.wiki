# Affluense Dossier Integration Guide

How to connect your CRM to Affluense, enrich a profile, and show the dossier inside your own application.

## Overview

```mermaid
sequenceDiagram
    autonumber
    participant CRM as Your CRM / Backend
    participant API as Affluense API
    participant WH as Your Webhook
    participant UI as Your CRM UI (iframe)
    participant DS as Affluense Dossier Page

    CRM->>API: POST /api/v1/apilogin
    API-->>CRM: token

    CRM->>API: GET /api/v1/eapi/enrichment/orgstatus (Bearer token)
    API-->>CRM: url_access_code (cache it at org level)

    CRM->>API: Request enrichment for a person (Bearer token)
    API-->>CRM: uid
    Note over CRM: Store uid against the CRM record

    loop As enrichment progresses
        API->>WH: POST webhook { uid, stage }
        WH-->>API: 200 OK
    end
    Note over WH: stage = 5 means enrichment is complete

    WH->>CRM: Mark record as ready
    Note over CRM: Build URL: https://app.affluense.ai/openprofile/{uid}_{url_access_code}

    UI->>DS: Load dossier URL in iframe
    DS-->>UI: Dossier (no login required)
```

## Step by step

| **Step** | **What to do** | **Details** |
|----------|----------------|-------------|
| 1 | Log in | `POST {{base_url}}/api/v1/apilogin` returns a token. Send it as `Authorization: Bearer <token>` on every API call. |
| 2 | Get the access code | `GET {{base_url}}/api/v1/eapi/enrichment/orgstatus` returns `url_access_code`. Cache it; it changes only when your organisation resets it. |
| 3 | Request enrichment | Call the enrichment API for the person. Store the returned `uid` against the CRM record. |
| 4 | Receive the webhook | Affluense calls your webhook with `uid` and `stage`. `stage = 5` means enrichment is complete. |
| 5 | Build the dossier URL | `https://app.affluense.ai/openprofile/{uid}_{url_access_code}` |
| 6 | Show the dossier | Load the URL in an iframe or open it in a new tab. No login is needed. |

## Webhook setup

```mermaid
flowchart LR
    A["Build a webhook endpoint on your side"] --> B["Make sure it is reachable from the internet"]
    B --> C["Give Affluense the webhook URL and any auth it needs, e.g. header + token"]
    C --> D["Affluense backend calls it with uid and stage"]
    D --> E{"stage = 5?"}
    E -- Yes --> F["Build dossier URL and show it"]
    E -- No --> G["Wait for the next call"]
```

Sample payload:

```json
{
    "uid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "stage": 5
}
```

- You build and host the webhook endpoint.
- If your endpoint needs auth, share it when you register the URL; Affluense sends it on every call.
- The endpoint must be publicly reachable from the internet.

## Embedding

- The dossier page can be loaded in an iframe. It is not blocked by `X-Frame-Options`, so no domain allow-listing is needed.
- Viewing a dossier needs no Affluense login or auth.

```html
<iframe
    src="https://app.affluense.ai/openprofile/{uid}_{url_access_code}"
    width="100%"
    height="900"
    style="border: 0;">
</iframe>
```

## Access control and revoking links

```mermaid
flowchart TD
    A["Dossier URL = uid + _ + url_access_code"] --> B["Anyone in the organisation can share the link"]
    C["Admin resets the access code in the Affluense platform"] --> D["All existing dossier URLs stop working"]
    D --> E["Call orgstatus to get the new url_access_code"]
    E --> F["Rebuild URLs with the new code"]
```

- The access code is managed at the **organisation level**, so every dossier link from your organisation uses the same code.
- To revoke links, reset the access code in the Affluense platform. This invalidates **all** existing URLs at once; individual links cannot be revoked separately.
- After a reset, fetch the new `url_access_code` from `orgstatus` and rebuild your stored URLs. Store the `uid` rather than the full URL so this is easy.