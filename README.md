[Hubspot URL Parser Spider](https://apify.com/getdataforme/hubspot-url-parser-spider?fpr=data)

---

# Hubspot Url Parser Spider

The Hubspot Url Parser Spider is an Apify Actor designed to scrape and extract detailed information from HubSpot marketplace listing URLs. It parses individual app or integration pages to gather comprehensive data such as listing details, pricing plans, features, and more, providing structured JSON output for easy analysis. This tool is invaluable for developers, marketers, and analysts seeking to automate data collection from HubSpot's ecosystem efficiently.

## Features

- **Comprehensive Data Extraction**: Captures key details including listing ID, name, tagline, benefits, pricing plans, categories, and integration features from HubSpot marketplace URLs.
- **Multi-URL Support**: Processes an array of URLs in a single run, allowing batch scraping for multiple listings.
- **Structured JSON Output**: Delivers clean, machine-readable data with fields like installs count, certification status, and data sync information.
- **Reliable Parsing**: Handles dynamic content and ensures data accuracy by targeting specific page elements.
- **Fast and Scalable**: Optimized for performance, supporting efficient extraction without overwhelming target servers.
- **Error Handling**: Includes mechanisms to skip invalid URLs and log issues for troubleshooting.
- **Apify Integration**: Seamlessly runs on the Apify platform with built-in monitoring and export options.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes | An array of HubSpot marketplace listing URLs to scrape. Each URL must start with http:// or https:// and point to a valid listing page. Minimum of 1 URL required. | ["[https://ecosystem.hubspot.com/marketplace/listing/gmail](https://ecosystem.hubspot.com/marketplace/listing/gmail)", "[https://ecosystem.hubspot.com/marketplace/listing/microsoft-teams-221635](https://ecosystem.hubspot.com/marketplace/listing/microsoft-teams-221635)"] |

## Example Usage

To run the Actor, provide the input parameters in JSON format. Here's an example input:

```
{
  "Urls": [
    "https://ecosystem.hubspot.com/marketplace/listing/gmail",
    "https://ecosystem.hubspot.com/marketplace/listing/microsoft-teams-221635",
    "https://ecosystem.hubspot.com/marketplace/listing/salesforce"
  ]
}
```

The Actor will process these URLs and output detailed JSON data for each listing. An example output snippet is shown below:

```
[
  {
    "url": "https://ecosystem.hubspot.com/marketplace/listing/gmail",
    "listing_id": 3190,
    "name": "Gmail",
    "slug": "gmail",
    "language": "en",
    "published": true,
    "updated_at": "2022-03-15 22:58:52.702000",
    "company_name": "HubSpot",
    "tagline": "Bring HubSpot to your inbox with the HubSpot integration for Gmail.",
    "benefits_html": "<ul><li>Log emails sent from Gmail in HubSpot CRM with one click.  </li><li>Track email opens and clicks in real time.</li><li>Get access to the tools you need to work more efficiently -- like templates, sequences, meetings, and more -- right in your inbox. </li></ul><p></p>",
    "icon_url": "https://cdn2.hubspot.net/hubfs/521324/App-Icon-1200x1200-gmail.png",
    "video_url": "https://cdn2.hubspot.net/hubfs/521324/INTEGRATIONS_VIDEO_02_FULL_Gmail_FCV3.mp4",
    "installs_count": 518639,
    "certified": true,
    "first_published_at": "2014-03-12 15:06:44.690000",
    "pricing_plans": [
      {
        "name": "Free",
        "amount": 0,
        "features": "Send and receive emails\nAccess Google Calendar, Google Drive, and other features",
        "planType": "FREE",
        "freeTrialDays": 0
      }
    ],
    "categories": "SALES_ENABLEMENT",
    "keywords": "Gmail, Chrome, inbox, gsuite",
    "app_languages": "nl, en, fi, fr, de, it, ja, pl, pt, es, sv",
    "support_languages": "en, fr, de, ja, pt, es",
    "features_count": 2,
    "integration_features_count": 2,
    "hubspot_features": "CRM_CONTACT_COMPANY_INSIGHTS, CRM_CONTACT_MANAGEMENT, CRM_DOCUMENTS, CRM_EMAIL_SCHEDULING, CRM_EMAIL_TEMPLATES, CRM_EMAIL_TRACKING_NOTIFICATIONS, CRM_GMAIL_OUTLOOK_INTEGRATION, CRM_MEETINGS, SALES_CANNED_SNIPPETS",
    "data_syncs": [
      {
        "data": "EMAIL_EVENTS",
        "sync": "BOTH",
        "target": "Email",
        "description": ""
      }
    ],
    "app_url": "https://chrome.google.com/webstore/detail/hubspot-email-tracking-sa/oiiaigjnkhngdbnoookogelabohpglmd?hl=en",
    "setup_url": "https://knowledge.hubspot.com/articles/kcs_article/email-tracking/connect-your-inbox-to-hubspot",
    "pricing_url": "https://gsuite.google.com/pricing.html",
    "actor_id": "cN09CMqZJCukP32Ry",
    "run_id": "GvDKCzz4hHUOhNdMq"
  }
]
```

## Use Cases

- **Market Research**: Analyze trends in HubSpot integrations by extracting pricing, features, and user adoption metrics from multiple listings.
- **Competitive Intelligence**: Compare app offerings, certifications, and benefits to benchmark against competitors in the CRM and marketing space.
- **Price Monitoring**: Track pricing plans and updates for integrations to inform purchasing decisions or monitor market changes.
- **Content Aggregation**: Build databases of app descriptions, keywords, and categories for content creation or SEO analysis.
- **Academic Research**: Study ecosystem dynamics by collecting data on app languages, support options, and integration features.
- **Business Automation**: Automate data feeds for dashboards or reports on HubSpot marketplace performance and user engagement.

## Installation and Usage

1. Search for "Hubspot Url Parser Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The output is an array of JSON objects, one for each successfully parsed URL. Each object includes fields such as `url` (the source URL), `listing_id` (unique identifier), `name` (app name), `tagline` (short description), `benefits_html` (detailed benefits in HTML), `pricing_plans` (array of plan objects with name, amount, features, etc.), `categories` (classification), `keywords` (search tags), `installs_count` (user installations), `certified` (boolean for official status), and more. Additional metadata like `actor_id` and `run_id` are included for tracking.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!