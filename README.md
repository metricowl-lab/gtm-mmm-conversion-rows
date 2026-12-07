# Metric Owl MMM Conversion Rows Tag

A Google Tag Manager custom template (tag, server container) by Metric Owl.

Writes each conversion to BigQuery as one row: date, KPI, channel, platform, campaign, campaign ID and value. Any text value that looks like an email address is written as `(redacted)`. That's the outcome table for marketing mix modelling (MMM), built as conversions happen, with no GA4 export, sampling or modelled data. It writes no client ID, user ID or IP address, and no ad click ID unless you switch that on.

Documentation and examples: https://www.metricowl.co.uk/gtm-templates#mmm-conversion-rows

## The row

| Column | Type | Example |
|---|---|---|
| event_date | DATE | 2026-12-01 (UTC) |
| event_timestamp | INTEGER | 1764547200000 (milliseconds) |
| event_name | STRING | purchase |
| kpi | STRING | sales |
| channel | STRING | paid_search |
| platform | STRING | google |
| campaign | STRING | uk_brand_q4 |
| content | STRING | video_a (optional) |
| term | STRING | running_shoes (optional) |
| campaign_id | STRING | utm_id, or the campaign number 4010433729 |
| value | FLOAT | 129.99 |
| currency | STRING | GBP |
| transaction_id | STRING | T100 (null if it looks like an email address) |
| region | STRING | GB-LND (optional) |
| click_id | STRING | the gclid, fbclid and so on (only with "Store click IDs") |
| click_id_type | STRING | gclid (only with "Store click IDs") |
| analytics_consent | BOOLEAN | true or false from GA4's consent state, null when not set |

If the event has no `mmm_campaign_id`, the tag works out the campaign number from channel, platform and campaign, the same way the variable does.

Create the table first:

```sql
CREATE TABLE `your-project.marketing.mmm_conversions` (
  event_date DATE, event_timestamp INT64, event_name STRING, kpi STRING,
  channel STRING, platform STRING, campaign STRING, content STRING, term STRING, campaign_id STRING,
  value FLOAT64, currency STRING, transaction_id STRING, region STRING,
  click_id STRING, click_id_type STRING, analytics_consent BOOL
)
PARTITION BY event_date;
```

The tag skips any column the table doesn't have, so `content`, `term` and the click ID columns can be left out if you don't use them, and a table made with the earlier version keeps working. To add the new columns to it:

```sql
ALTER TABLE `your-project.marketing.mmm_conversions`
  ADD COLUMN content STRING, ADD COLUMN term STRING, ADD COLUMN campaign_id STRING,
  ADD COLUMN click_id STRING, ADD COLUMN click_id_type STRING;
```

## Set up

1. The web container sends `mmm_channel`, `mmm_platform`, `mmm_campaign` and `mmm_campaign_id` with each conversion (and `mmm_content`, `mmm_term`, `mmm_click_id` and `mmm_click_id_type` if you use them), from the [Metric Owl MMM Campaign Key variable](https://github.com/metricowl-lab/gtm-mmm-campaign-key). Without them, rows show `(not set)`.
2. Add this tag in the server container, triggered on your conversion events (for example Event Name equals purchase), and set the dataset and table.
3. Google Cloud: the server container's service account needs the BigQuery Data Editor role on the dataset. Stape: connect a Google service account with that role in the container's settings.

## Weekly MMM input

```sql
-- Conversions and value by week and channel, without repeated transactions.
SELECT DATE_TRUNC(event_date, WEEK(MONDAY)) AS week, kpi, channel,
       COUNT(*) AS conversions, SUM(value) AS value
FROM (
  SELECT * FROM `your-project.marketing.mmm_conversions`
  WHERE TRUE
  QUALIFY transaction_id IS NULL
       OR ROW_NUMBER() OVER (PARTITION BY transaction_id ORDER BY event_timestamp) = 1
)
GROUP BY week, kpi, channel;
```

Join it to your spend table on `week` and `channel` (or `campaign_id` for campaign-level models).

## Campaign number in BigQuery

These two functions give spend rows the same campaign number as conversions. `mo_clean` cleans a name the way the variable does (lowercase, spaces and punctuation to underscores); `mo_campaign_number` makes the number from the cleaned key.

```sql
CREATE OR REPLACE FUNCTION `your-project.marketing.mo_clean`(s STRING) RETURNS STRING
LANGUAGE js AS r"""
if (s === null || s === undefined) return null;
var str = String(s).replace(/^[ \t\r\n]+|[ \t\r\n]+$/g, '').toLowerCase();
var enc = function (x) { try { return encodeURIComponent(x); } catch (e) { return undefined; } };
var cut = function (x) { return x.length && enc(x) === undefined ? x.slice(0, -1) : x; };
var out = '';
for (var i = 0; i < str.length; i++) {
  var ch = str.charAt(i), e = enc(ch);
  out += 'abcdefghijklmnopqrstuvwxyz0123456789_-.'.indexOf(ch) > -1 || e === undefined || e.length > 3 ? ch : '_';
}
out = out.replace(/_{2,}/g, '_').replace(/^_+/, '');
out = cut(out.slice(0, 100));
while (out.length && (enc(out) || '').length > 150) out = cut(out.slice(0, -1));
return out.replace(/_+$/, '');
""";

CREATE OR REPLACE FUNCTION `your-project.marketing.mo_campaign_number`(key STRING) RETURNS STRING
LANGUAGE js AS r"""
if (key === null || key === undefined) return null;
var enc = '';
try { enc = encodeURIComponent(key); } catch (e) {}
var bytes = unescape(enc), h = 0x811c9dc5;
for (var i = 0; i < bytes.length; i++) { h ^= bytes.charCodeAt(i); h = Math.imul(h, 0x01000193) >>> 0; }
return ('000000000' + h).slice(-10);
""";
```

Spend from platforms whose links carry `utm_id` (their own campaign ID) needs no number: join on the export's campaign ID column. For spend without an ID, such as email or affiliates, use your own channel and platform for each source:

```sql
SELECT date, spend,
  `your-project.marketing.mo_campaign_number`(CONCAT('affiliate|awin|', `your-project.marketing.mo_clean`(campaign_name))) AS campaign_id
FROM `your-project.marketing.affiliate_spend`;
```

The functions clean names but don't correct typos or apply the variable's mapping tables. If you use those, apply the same renames to spend names first.

## Click IDs

With "Store click IDs" on, the tag writes `click_id` and `click_id_type` from the variable (only sent for links without UTMs, and only with `ad_storage` granted). They're left empty when GA4's consent state says `ad_storage` was denied. A click ID identifies one click, so with it on the table is no longer free of identifiers: treat it like your other advertising data. It's off by default.

## No server container? Rows from your own server

If GA4's hits already pass through a server on your own address (the Google tag's `transport_url` pointing at a path such as `/nest`, handled by an edge function or a small proxy), that server can write the same rows straight to BigQuery, without this tag. Metric Owl's own site works this way.

- **The hits:** the server passes each GA4 hit on to Google unchanged, and picks out the conversions (`generate_lead`, `purchase`).
- **The row:** it builds the same row as this tag from the `mmm_` parameters, and works out the campaign number when the hit has none.
- **The write:** it signs in with a service account (a signed JWT swapped for an access token, scope `bigquery.insertdata`) and calls BigQuery's `tabledata.insertAll` with `ignoreUnknownValues: true`, using the conversion's ID as `insertId`, so a repeat within about a minute is dropped.
- **The landing page:** it can add the visit's first page from a session cookie the site already keeps, as hostname and path (`www.example.co.uk/services`), never the query string, so no UTMs or click IDs. Add a `landing_page STRING` column for it.

### Setting up BigQuery for it

```sql
SET @@location = 'europe-west2';   -- the console runs in the US unless told
CREATE SCHEMA `your-project.marketing` OPTIONS (location = 'europe-west2');
CREATE TABLE `your-project.marketing.mmm_conversions` (
  event_date DATE, event_timestamp INT64, event_name STRING, kpi STRING,
  channel STRING, platform STRING, campaign STRING, content STRING, term STRING,
  campaign_id STRING, value FLOAT64, currency STRING, transaction_id STRING,
  region STRING, landing_page STRING, click_id STRING, click_id_type STRING,
  analytics_consent BOOL
) PARTITION BY event_date
  OPTIONS (partition_expiration_days = 790);
```

- **Access:** a service account with BigQuery Data Editor on the dataset only, and no project roles. Put its email and private key in the server's environment variables, never in code, and delete the downloaded key file.
- **Billing:** rows written as they happen need billing switched on; BigQuery's free mode doesn't accept them. A Google Cloud free trial covers it until the trial ends. At a few hundred conversions a month it costs pennies.
- **Retention:** `partition_expiration_days = 790` deletes rows after about 26 months, in line with GA4. On an existing table: `ALTER TABLE ... SET OPTIONS (partition_expiration_days = 790);`

### Worth knowing

- **Test rows can't be deleted at once.** New rows sit in BigQuery's streaming buffer for up to about 90 minutes, and `DELETE` fails until then. To clear a table straight away, drop and recreate it, then wait about 5 minutes before the next test: rows sent sooner can go to the old table. The same applies to this tag.
- **Consent:** when the GA4 conversion tag needs `analytics_storage`, a row only exists for visitors who accepted analytics, and the cookies the server reads need the same consent.
- **Personal data:** the row holds no name or email, but the conversion's ID (a transaction or form ID) also arrives with the order or enquiry, so it can be matched to a person: pseudonymous, not anonymous. Legitimate interests fits as the basis; list BigQuery in the privacy policy and the record of processing. Dropping the ID and rounding the time to the hour would make the rows anonymous, at the cost of joining them to the CRM later.

## Consent

The tag counts what reaches the server container, so it follows the consent rules of the tags that send the events. GA4 events sent without analytics consent (Consent Mode's cookieless pings) arrive with `analytics_consent` false, and you can keep or drop them per your own legal advice. MMM works on weekly totals, so a steady share of missing consents changes the level, not the trends it models.

## Install

From the Community Template Gallery: in a server container, open Templates, then Search Gallery, and search for "Metric Owl MMM Conversion Rows".

Or import `template.tpl` from this repository: Templates, New, then the menu at the top right of the Template Editor, Import.

## Support

Open an issue in this repository, or email the address on https://www.metricowl.co.uk.

> **Email notice:** the Metric Owl email address is for legitimate enquiries only, such as questions about this template. Unsolicited marketing emails will be reported.

## Licence

Apache License 2.0. Copyright 2026 Metric Owl Ltd.
