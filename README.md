# Fonecta Scraper

Extract companies from [Fonecta](https://fonecta.fi), the Finnish business directory, by keyword and city. Records include the business ID, address and lines of business, plus phone, email and website where the company lists them.

**[Fonecta Scraper on Apify →](https://apify.com/blackfalcondata/fonecta-fi-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location.

**Detail enrichment** — Fetch full descriptions, contact information for each company record.

**Incremental mode** — Only get new or changed company records since your last run. Content hash per company record — no duplicates, no re-processing.

**Change classification** — Skip company records that are posted again under a new ID.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Limit the description length per company record to reduce output size.

**Result cap** — Choose how many company records to return (up to 1,000). Set to 0 for as many as are available.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare company records across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured company records from Fonecta on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor company records, track trends, and analyze market dynamics with structured, deduplicated data from Fonecta.

**Change monitoring**
Use incremental mode to monitor new and changed company records across scheduled runs.

**Lead generation**
Extract available contact details alongside company records.

**AI / LLM training data**
Structured JSON per company record is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "siivous",
  "location": "Helsinki",
  "maxResults": 100
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | What to look for: an industry keyword, a company name or a brand — in Finnish, as the directory is Finnish (e.g. `siivous` = cleaning, `ravintola` = restaurant, `tilitoimisto` = accounting firm). A search term is required. Use a JSON array for several searches in one run, e.g. ["siivous","ravintola"]. |
| `location` | string | — | Narrow the search to a Finnish city or region, e.g. `Helsinki`, `Tampere`, `Pirkanmaa`. Leave empty to search all of Finland. Use a JSON array for several locations. |
| `maxResults` | integer | `100` | Maximum total company records (0 = unlimited). |
| `includeDetails` | boolean | `true` | Fetch each company's full profile: registry and VAT registration dates, company form, financial figures per fiscal year, opening hours, offices and all contact details. |
| `descriptionMaxLength` | integer | `0` | Truncate each company's own description text to N chars. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against previous run state and return only new or changed companies. stateKey is optional — it defaults to a value derived from your search inputs (search terms, locations) so different searches never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked set of companies. Leave empty to auto-generate from the search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip companies whose content matches a record that disappeared in a prior run (cross-run duplicate detection). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for new and updated companies. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of companies included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |
| `descriptionFormat` | enum | `"all"` | Choose which representation of the listing description to include. `all` keeps every variant; the others keep only the selected one. |
| `startUrls` | array | — | One or more fonecta.fi search-results URLs (https://www.fonecta.fi/haku/<search words>) to process. When set, other search filters are ignored. |
| `harvestWebsiteEmail` | boolean | `false` | When no email is published in the directory, look for a public email on the company website and a linked contact page. Off by default; may slow the run. Unavailable emails remain null. |

---

## Output fields

The full schema lists 80 fields. Output depends on your settings and the data available for each company record.

- `listingId`
- `contactId`
- `portalUrl`
- `businessId`
- `contactType`
- `title`
- `entityName`
- `officialName`
- `prhAliases`
- `brands`
- `ownerName`
- `companyName`
- `companyContactId`
- `officeName`
- `officeContactId`
- `parentContactId`
- `mainLineOfBusiness`
- `linesOfBusiness`
- `tolMainLineOfBusiness`
- `tolMainLineOfBusinessCode`
- `location`
- `cityDistrict`
- `provinceName`
- `homeCity`
- `streetAddress`
- `postalCode`
- `postOffice`
- `postalAddress`
- `latitude`
- `longitude`
- `operationCityNames`
- `operationProvinceNames`
- `phone`
- `mobile`
- `email`
- `website`
- `additionalWebsites`
- `hasContactForm`
- `facebookUrl`
- `instagramUrl`
- `linkedinUrl`
- `twitter`
- `descriptionTitle`
- `description`
- `descriptionParagraphs`
- `logoUrl`
- `coverImageUrl`
- `searchResultImageUrl`
- `galleryUrls`
- `established`
- `companyForm`
- `companyFormFull`
- `businessStatusId`
- `turnoverClassId`
- `personnelSizeId`
- `hasCreditData`
- `financials`
- `openNow`
- `openingTimesToday`
- `openingHours`
- `signingText`
- `registrations`
- `vatRegistrations`
- `extractedEmails`
- `extractedPhones`
- `extractedUrls`
- `socialProfiles`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`
- `contentHash`
- `changeType`
- `openingHoursNote`
- `descriptionHtml`
- `descriptionMarkdown`
- `isRepost`
- `repostOfId`
- `repostDetectedAt`

---

## Sample output

One object per company record. Example record:

```json
{
  "listingId": "e730f149396a3f537e5b7fceccf7d18ba288609583dc3580a5b57412ab7059f9",
  "contactId": "152916",
  "portalUrl": "https://www.fonecta.fi/profiili/leo-clean-oy/152916",
  "businessId": "09427393",
  "contactType": "COMPANY",
  "title": "Leo Clean Oy",
  "entityName": "Leo Clean Oy",
  "officialName": "Leo Clean Oy",
  "prhAliases": [
    "Suomen Puhdastalo"
  ],
  "brands": [
    "ks. kotisivut"
  ],
  "ownerName": null,
  "companyName": "Leo Clean Oy"
}
```

*Truncated — this record has 74 fields. See Output fields for the complete list.*

**[Try Fonecta Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/fonecta-fi-scraper?fpr=1h3gvi)**

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.01 |
| Result | $0.0045 |

See the [actor on Apify](https://apify.com/blackfalcondata/fonecta-fi-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape Fonecta?**
Use this actor on Apify to extract structured data from fonecta.fi. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get Fonecta data as JSON, CSV, or Excel?**
The actor writes each company record to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape Fonecta?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check Fonecta's terms of service for your specific use case.

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**How does incremental mode work?**
Each company record gets a content hash. On subsequent runs, only new or changed company records are emitted — saving time, compute, and storage.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Clutch Scraper](https://apify.com/blackfalcondata/clutch-scraper?fpr=1h3gvi) — B2B agencies and service providers on Clutch with ratings and reviews
- [Foursquare Scraper](https://apify.com/blackfalcondata/foursquare-scraper?fpr=1h3gvi) — Brand and chain locations from Foursquare

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Fonecta Scraper](https://apify.com/blackfalcondata/fonecta-fi-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026-12*
