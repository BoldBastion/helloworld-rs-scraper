[Helloworld Rs Scraper](https://apify.com/unfenced-group/helloworld-rs-scraper?fpr=data)

![Helloworld.rs Scraper](https://images.apifyusercontent.com/422zZzd5TJadZQNaP58vGRyH1-Hv7s0aa5yyG4tDzK0/w:1800/cb:1/aHR0cHM6Ly9pLmltZ3VyLmNvbS94aXg0TG9PLnBuZw.webp)

Scrape structured job listings from [Helloworld.rs](https://www.helloworld.rs) — Serbia. 3,000+ active listings. No API key required.

---

## Why this scraper?

### 💻 Serbia's #1 IT job board

Helloworld.rs is the leading platform for tech and IT jobs in Serbia, with a strong community of developers and tech companies.

### 📄 Full job descriptions

Enable `fetchDetails` to retrieve complete job descriptions in all three formats.

### 💰 RSD salary data

Salary data in Serbian Dinar where published.

### 🔄 Repost detection

Cross-run deduplication with a 90-day TTL. Use `skipReposts: true` for new-only feeds.

### 🔗 Direct URL scraping

Supply specific Helloworld.rs search or category URLs via `startUrls`.

### ⚙️ No API key required

Runs without any third-party credentials.

---

## Input parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `keywords` | string | Job title, keyword, or skill to search for. | — |
| `location` | string | City or region to filter by. Leave empty to search all locations. | — |
| `tag` | string | Search or filter by tag. | — |
| `category` | string | Job category filter. Leave empty for all categories. | — |
| `workType` | string | Work type filter (full-time, part-time, etc.). | — |
| `daysOld` | string | Only return listings published within the last N days. | — |
| `seniority` | string | seniority. | — |
| `maxItems` | integer | Maximum number of results to return. | `0` |
| `startUrls` | array | List of specific URLs to scrape. Bypasses the search input. | — |
| `proxyConfiguration` | string | proxyConfiguration. | — |

---

## Output schema

Each result contains the following fields.

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique job listing ID from the source platform. |
| `url` | string | Direct URL to the job listing. |
| `title` | string | Job title as published. |
| `company` | string | Employer / company name. |
| `location` | string | Full location string as published. |
| `city` | string | City of the work location. |
| `country` | string | Country code (ISO 3166-1 alpha-2). |
| `contractType` | string | Contract type (permanent, contract, temporary, etc.). |
| `workSchedule` | string | Work schedule (full-time, part-time, etc.). |
| `salaryMin` | number | Minimum salary (null if not published by employer). |
| `salaryMax` | number | Maximum salary (null if not published by employer). |
| `salaryCurrency` | string | ISO 4217 currency code (null if no salary published). |
| `salaryPeriod` | string | Salary period: YEAR / MONTH / WEEK / DAY / HOUR. |
| `publishDate` | string | Publication date (YYYY-MM-DD). |
| `publishDateISO` | string | Publication date in ISO 8601 format. |
| `source` | string | Source domain name. |
| `scrapedAt` | string | ISO 8601 timestamp of when this item was scraped. |
| `contentHash` | string | MD5 hash of key fields for change detection (16 chars). |
| `summary` | string | Human-readable one-line summary of the listing. |
| `changeStatus` | string | Change status: NEW / MODIFIED / UNCHANGED. |
| `isRepost` | boolean | True if this listing was seen in a previous run (90-day window). |
| `originalPublishDate` | string | Original publish date if this is a repost (null otherwise). |
| `originalUrl` | string | Original URL if this is a repost (null otherwise). |

**Example output record:**

```
{
  "id": "123456",
  "url": "https://www.helloworld.rs/jobs/senior-developer/123456",
  "title": "Software Developer",
  "company": "Nordeus",
  "location": "Beograd",
  "city": "Beograd",
  "country": "RS",
  "contractType": "Permanent",
  "workSchedule": "Full-time",
  "salaryMin": 45000,
  "salaryMax": 60750,
  "salaryCurrency": "RSD",
  "salaryPeriod": "YEAR",
  "publishDate": "2026-04-15",
  "publishDateISO": "2026-04-15",
  "source": "helloworld.rs",
  "scrapedAt": "2026-04-24T09:00:00.000Z",
  "contentHash": "a3f1b2c4d5e67890",
  "summary": "Software Developer · Nordeus · Beograd",
  "changeStatus": "NEW",
  "isRepost": false,
  "originalPublishDate": null,
  "originalUrl": null
}
```

---

## Examples

### 1 — Search for Software Developer roles in Beograd

```
{
  "searchQuery": "developer",
  "location": "Beograd",
  "maxResults": 100
}
```

### 2 — Filter by job category

```
{
  "category": "IT",
  "maxResults": 200
}
```

### 3 — Scrape a specific search page directly via startUrls

```
{
  "startUrls": [
    {
      "url": "https://www.helloworld.rs/jobs?q=developer"
    }
  ],
  "maxResults": 50
}
```

### 4 — Daily feed — new listings only, past 24 hours, no reposts

```
{
  "searchQuery": "",
  "daysOld": 1,
  "maxResults": 1000
}
```

---

## 💰 Pricing

**$1.50 per 1,000 results** — you only pay for successfully retrieved listings.
Failed retries and filtered reposts are never charged.

| Results | Cost |
| --- | --- |
| 100 | ~$0.15 |
| 1,000 | ~$1.50 |
| 10,000 | ~$15.00 |
| 100,000 | ~$150.00 |

> Flat-rate alternatives typically charge $29–$49/month regardless of usage.

Use the **Max results** cap in the input to control your spend exactly.

---

## Performance

| Run size | Approx. time |
| --- | --- |
| 100 listings | ~2 min |
| 1,000 listings | ~15 min |
| 10,000 listings | ~2.5 hours |

---

## Known limitations

- **Salary:** Not all employers publish salary information — `salaryMin` and `salaryMax` may be `null`.
- **fetchDetails:** Setting `fetchDetails: false` returns list-page fields only; description fields will be `null`.

---

## Technical details

- **Source:** helloworld.rs — Serbia's job market
- **Memory:** 256 MB
- **Repost storage:** KeyValueStore `helloworld-rs-job-dedup`, 90-day TTL
- **Retry:** Automatic retry on network errors, exponential backoff, 3 attempts per request

---

## Additional services

Need a custom actor, additional filters, scheduled runs, or integration support?
Send an email to [info@unfencedgroup.nl](mailto:info@unfencedgroup.nl) — we build on request.

---

*Part of the [Unfenced Group](https://apify.com/unfenced-group) European job board scraper portfolio — 50+ job markets covered.*
*Built by [unfenced-group](https://apify.com/unfenced-group) · Issues? Open a ticket or send a message.*