# POST `/api/v1/eapi/apply-filters`

## Input

```
POST {{base_url}}/api/v1/eapi/apply-filters
Content-Type: application/json
```

---

## Output

```json
{
  "message": "Your filter criteria have been successfully applied. The results are now refined to match your preferences",
  "data": {
    "stage": 1,
    "filter": [
      {
        "filter_size": ["5,001-10,000 employees"],
        "filter_industry": ["financial services"],
        "filter_department": ["Finance"],
        "filter_designation": ["VP"],
        "filter_country": ["IN"],
        "filter_city": "mumbai",
        "filter_contact": "Deepak Daryanani"
      }
    ],
    "organisationId": "659670e99090dd8017232b4d",
    "ownedBy": "659e450bf2d68604aef38800",
    "people_list_count": 1,
    "company_list_count": 0,
    "people": [
      {
        "people_id": "658c68e8e23401b78940e182",
        "name": "Deepak Daryanani",
        "position": "Vice President - Finance",
        "city": "Mumbai Metropolitan Region",
        "country_code": "IN",
        "networth_final_new": "5 - 7 Crore INR",
        "salary_final": 3081000,
        "score_final": 0.4227593716,

        "id_company": "msci-inc",
        "_id_company": "658d3233e23401b78960f11c",
        "name_company": "MSCI",
        "current_company:name": "MSCI Inc.",
        "industry_final_company": "financial services",
        "sphere_company": "Financial Services",
        "company_size_company": "5,001-10,000 employees",
        "country_code_company": "US",
        "website_company": "http://www.msci.com",
        "url_company": "https://www.linkedin.com/company/msci-inc",
        "logo_company": "https://media.licdn.com/dms/image/D4E0BAQHoU-K62nZ7Ug/company-logo_200_200/0/1688374524316/msci_inc_logo",
        "image_company": "https://media.licdn.com/dms/image/D4E3DAQEvaxEue9433A/image-scale_191_1128/0/1682346909955/msci_inc_cover",

        "department_final": ["Finance"],
        "position_final": ["VP"],
        "intent_keyword_company": "sales_accelaration|lead_generation_services|demand_generation|lead_generation",
        "industry_keywords_company": "index, risk analytics, portfolio analytics, esg, real estate, factor investing...",
        "technologies_company": "Akamai, Azure, Salesforce, MongoDB, React Redux, Google Analytics, AI",

        "experience": [
          {
            "title": "Vice President - Finance",
            "subtitle": "MSCI Inc.",
            "location": "Mumbai, Maharashtra, India",
            "start_date": "Apr 2022",
            "end_date": "Present",
            "duration_short": "1 year 7 months"
          }
        ],

        "avatar": "https://static.licdn.com/aero-v1/sc/h/244xhbkr7g40x6bsu4gi6q4ry",
        "url": "https://www.linkedin.com/in/deepak-daryanani-b73230"
      }
    ]
  }
}
```

---

## Definition

| Field | Type | Description |
|-------|------|-------------|
| `message` | `string` | Response message after applying filters |
| `data.stage` | `number` | Processing stage |
| `data.filter` | `array` | Applied filter criteria |
| `data.organisationId` | `string` | Organisation ID |
| `data.ownedBy` | `string` | User ID who applied filters |
| `data.people_list_count` | `number` | Number of matched people |
| `data.company_list_count` | `number` | Number of matched companies |
| `data.people` | `array` | List of matched people records |
| `people_id` | `string` | Unique person ID |
| `name` | `string` | Person name |
| `position` | `string` | Current designation |
| `networth_final_new` | `string` | Estimated net worth |
| `salary_final` | `number` | Estimated salary |
| `score_final` | `number` | Relevance score |
| `industry_final_company` | `string` | Company industry |
| `company_size_company` | `string` | Company size |
| `experience` | `array` | Professional experience details |
| `intent_keyword_company` | `string` | Buying intent signals |
| `technologies_company` | `string` | Tech stack used by company |

