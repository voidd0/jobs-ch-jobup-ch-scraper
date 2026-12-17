# Jobs.ch & Jobup.ch Scraper: export to CSV or JSON with Python, Node.js or curl

Jobs.ch scraper for Swiss job postings from jobs.ch and jobup.ch: title, company, address, canton, workload percent, employment type, position, posting dates, weekly hours, industry, category, occupation, the employer's website and the description. Search by keyword and place or paste URLs.

This repository has ready scripts for the [Jobs.ch & Jobup.ch Scraper: Swiss Jobs | $0.90 per 1,000](https://apify.com/v0iddo/jobs-ch-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/jobs-ch-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "keywords": [
    "data analyst"
  ],
  "location": "Zürich",
  "site": "jobs.ch",
  "includeDetails": true,
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `keywords` | array | Job titles or words such as Python, Pflegefachfrau or comptable. |
| `location` | string | Optional city, canton or postcode such as Zürich, Vaud or 8001. |
| `site` | string | Where the search terms are searched. |
| `searchUrls` | array | Search result pages copied from your browser, for example https://www.jobs.ch/en/vacancies/?term=data%20analyst&location=Basel . |
| `includeDetails` | boolean | Read each posting's page for the weekly hours, industry, category, occupation, the employer's website, how many jobs the company has open, the description te... |
| `postedWithinDays` | integer | Optional. Only postings published in the last N days (by their latest publication date). |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "jobId": "7770d389-6f8f-4e7c-8a45-07bb5a7df0dc",
  "site": "jobs.ch",
  "title": "Data Analyst",
  "company": "Migros Online",
  "companyUrl": "https://www.jobs.ch/en/companies/38708-migros-online/",
  "companyWebsite": "https://www.leshop.ch",
  "companyLogo": "https://media.jobs.ch/images/5b5fbb63-926b-4f03-9cb4-db3add09d5de/124x44.png",
  "place": "Zurich",
  "street": "Limmatstrasse 152",
  "city": "Zurich",
  "postalCode": "8005",
  "canton": "ZH",
  "country": "CH",
  "latitude": 47.3854,
  "longitude": 8.53116,
  "workloadMin": 80,
  "workloadMax": 100,
  "workload": "80-100%",
  "employmentType": "temporary",
  "employmentTypes": [
    "temporary"
  ],
  "position": "employee",
  "postedAt": "2026-12-16T04:01:51Z",
  "firstPostedAt": "2026-12-16T04:03:04Z",
  "isNew": true,
  "easyApply": false,
  "weeklyHours": "33.6 - 42 hours/week",
  "industry": "Retail trade / Wholesaling",
  "category": "Technical / Information Technology / Telecom. / Project Management / Analysis",
  "occupation": "Big Data Analyst",
  "skills": [],
  "benefits": [],
  "companyOpenJobs": 1,
  "descriptionText": "Do you love turning messy data into models that people trust and insights people act on? As our Data Analyst / Analytics Engineer you sit at the intersection of ordering processes and category management: your work shapes what is on our virtual shelves and you make sure custom...",
  "url": "https://www.jobs.ch/en/vacancies/detail/7770d389-6f8f-4e7c-8a45-07bb5a7df0dc/",
  "scrapedAt": "2026-12-17T02:41:50Z"
}
```

Fields: `jobId`, `site`, `title`, `company`, `companyUrl`, `companyWebsite`, `companyLogo`, `place`, `street`, `city`, `postalCode`, `canton`, `country`, `latitude`, `longitude`, `workloadMin`, `workloadMax`, `workload`, `employmentType`, `employmentTypes`, `position`, `postedAt`, `firstPostedAt`, `isNew`, `easyApply`, `weeklyHours`, `industry`, `category`, `occupation`, `skills`, `benefits`, `companyOpenJobs`, `descriptionText`, `url`, `scrapedAt`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/jobs-ch-scraper').call({"keywords": ["data analyst"], "location": "Zürich", "site": "jobs.ch", "includeDetails": true, "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~jobs-ch-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"keywords": ["data analyst"], "location": "Zürich", "site": "jobs.ch", "includeDetails": true, "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$0.90 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
