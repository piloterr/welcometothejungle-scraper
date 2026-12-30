<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=welcometothejungle-scraper"><img src="images/banner.png" alt="Welcome to the Jungle Scraper API by Piloterr – scrape Welcome to the Jungle data as JSON" width="100%"></a>
</p>

# Welcome to the Jungle Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=welcometothejungle-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Welcome to the Jungle Scraper API** lets you extract public data from Welcome to the Jungle as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Welcome to the Jungle Company API** — Get a Welcome to the Jungle company profile by slug, name or URL: headcount, sectors, offices, website, links and gender equality index.
- **Welcome to the Jungle Search API** — Search Welcome to the Jungle job offers by keyword or search URL, in French or English, with contract, salary, city, company and pagination.

Use it for lead generation, CRM enrichment, market mapping, investment research or job market analytics.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Welcome to the Jungle Company API](#welcome-to-the-jungle-company-api) | `/v2/welcometothejungle/company` | 100 | Get a Welcome to the Jungle company profile by slug, name or URL |
| [Welcome to the Jungle Search API](#welcome-to-the-jungle-search-api) | `/v2/welcometothejungle/search` | 100 | Search Welcome to the Jungle job offers by keyword or search URL, in French or English, with contract, salary, city, company and pagination. |

## Table of contents

- [How it works](#how-it-works)
- [Welcome to the Jungle Company API](#welcome-to-the-jungle-company-api)
- [Welcome to the Jungle Search API](#welcome-to-the-jungle-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=welcometothejungle-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Welcome to the Jungle Company API

Get a Welcome to the Jungle company profile by slug, name or URL: headcount, sectors, offices, website, links and gender equality index.

`GET | POST https://api.piloterr.com/v2/welcometothejungle/company` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Company slug, company name, or a Welcome to the Jungle URL that contains /companies/. |
| `language` | string | — | fr (default) or en; en-gb and en-us count as en. Selects the language of the profile text and URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/welcometothejungle/company",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "alan",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WelcomeToTheJungleCompany = {
  url?: string;
  name?: string;
  slug?: string;
  links?: {
    url?: string;
    kind?: string;
  }[];
  labels?: unknown[];
  offices?: {
    city?: string;
    address?: string;
    country?: string;
    latitude?: number;
    zip_code?: string;
    longitude?: number;
    is_headquarter?: boolean;
  }[];
  sectors?: {
    name?: string;
    parent?: string;
  }[];
  website?: string;
  logo_url?: string;
  cover_url?: string;
  employees?: number;
  reference?: string;
  updated_at?: string;
  description?: string;
  equality_index?: number;
  equality_index_year?: number;
};

const params = new URLSearchParams({
  "query": "alan",
});

const response = await fetch(`https://api.piloterr.com/v2/welcometothejungle/company?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WelcomeToTheJungleCompany;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/welcometothejungle/company
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "alan"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www.welcometothejungle.com/en/companies/alan",
  "name": "Alan",
  "slug": "alan",
  "links": [
    {
      "url": "https://www.welcometothejungle.com/en/companies/alan",
      "kind": "canonical"
    },
    {
      "url": "https://www.welcometothejungle.com/en/companies/alan",
      "kind": "alternate"
    }
  ],
  "labels": [],
  "offices": [
    {
      "city": "Paris",
      "address": "117 Quai de Valmy",
      "country": "FR",
      "latitude": 48.87544,
      "zip_code": "75010",
      "longitude": 2.36335,
      "is_headquarter": true
    },
    {
      "city": "Brussels",
      "address": "Brussels",
      "country": "BE",
      "latitude": 50.84439,
      "zip_code": "1000",
      "longitude": 4.35609,
      "is_headquarter": false
    }
  ],
  "sectors": [
    {
      "name": "FinTech / InsurTech",
      "parent": "Banking / Insurance / Finance"
    }
  ],
  "website": "https://alan.com/",
  "logo_url": "https://cdn-images.welcometothejungle.com/9328mOxCAEq-4wFUg5LlLDkXZLLxIu1AZ-m93WhZqUM/rs:auto:400/q:85/czM6Ly93dHRqLXByb2R1Y3Rpb24vdXBsb2…",
  "cover_url": "https://cdn-images.welcometothejungle.com/LsvS1ejrz95JwWILFuMmUc65SMuLrvkbdSw-kAU6kRk/rs:auto:2000:450/g:fp:0:0.5/q:85/czM6Ly93dHRqLXByb2…",
  "employees": 400,
  "reference": "0dgXRez",
  "updated_at": "2026-12-28T01:03:44.812195Z",
  "description": "**🐼Who we are** **Alan is the healthcare super-app offering personalised healthcare & wellbeing to our members.** …",
  "equality_index": 92,
  "equality_index_year": 2025
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string | Profile URL in the requested language. |
| `name` | string | Company name. |
| `slug` | string | Identifier used in profile URLs. |
| `links[]` | object[] | Links of the profile: kind and url. |
| `links[].url` | string |  |
| `links[].kind` | string |  |
| `labels` | any[] | Labels attached to the profile. |
| `offices[]` | object[] | Offices: city, country, address, zip_code, is_headquarter, latitude and longitude. |
| `offices[].city` | string |  |
| `offices[].address` | string |  |
| `offices[].country` | string |  |
| `offices[].latitude` | number |  |
| `offices[].zip_code` | string |  |
| `offices[].longitude` | number |  |
| `offices[].is_headquarter` | boolean |  |
| `sectors[]` | object[] | Sectors: name and parent. |
| `sectors[].name` | string |  |
| `sectors[].parent` | string |  |
| `website` | string | Website given on the profile, or null. |
| `logo_url` | string | Logo image URL, or null. |
| `cover_url` | string | Cover image URL, or null. |
| `employees` | integer | Number of employees, or null. |
| `reference` | string | Welcome to the Jungle reference. |
| `updated_at` | string | Last update of the profile. |
| `description` | string | Profile text, or null. |

## Welcome to the Jungle Search API

Search Welcome to the Jungle job offers by keyword or search URL, in French or English, with contract, salary, city, company and pagination.

`GET | POST https://api.piloterr.com/v2/welcometothejungle/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Job keyword, or a jobs-search URL of welcometothejungle.com that carries a query or q value. |
| `language` | string | — | fr (default) or en; en-gb and en-us count as en. A /fr/ or /en/ path in the URL takes precedence. |
| `page` | number | — | Page number from 1, 30 offers per page. A page value in the URL takes precedence. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/welcometothejungle/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "python",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WelcomeToTheJungleSearch = {
  results?: {
    url?: string;
    city?: string;
    slug?: string;
    title?: string;
    remote?: string;
    company?: {
      name?: string;
      slug?: string;
      logo_url?: string;
      reference?: string;
    };
    country?: string;
    sectors?: string[];
    position?: number;
    reference?: string;
    profession?: string;
    salary_max?: number;
    salary_min?: number;
    published_at?: string;
    contract_type?: string;
    salary_period?: string;
    salary_currency?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "python",
});

const response = await fetch(`https://api.piloterr.com/v2/welcometothejungle/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WelcomeToTheJungleSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/welcometothejungle/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "python"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.welcometothejungle.com/fr/companies/edf/jobs/stage-developpement-robustesse-qualification-d-incertitudes-dans-la-librairie-py…",
      "city": "Chatou",
      "slug": "stage-developpement-robustesse-qualification-d-incertitudes-dans-la-librairie-python-precisio-edf-f-h_chatou",
      "title": "STAGE-DEVELOPPEMENT, ROBUSTESSE, QUALIFICATION D'INCERTITUDES DANS LA LIBRAIRIE PYTHON PRECISIO-EDF F/H",
      "remote": "unknown",
      "company": {
        "name": "EDF",
        "slug": "edf",
        "logo_url": "https://cdn-images.welcometothejungle.com/ecRXuEuk7FqVKaQxzkr8OptgwkBB_2CYftFokmmv--g/rs:auto:400/q:85/czM6Ly93dHRqLXByb2R1Y3Rpb24vdXBsb2…",
        "reference": "a8KoLro"
      },
      "country": "FR",
      "sectors": [
        "Environnement / Développement durable",
        "Energie"
      ],
      "position": 2,
      "reference": "79852f1f-c22b-4148-997c-00e9fed7d462",
      "profession": "Ingénieur logiciel",
      "salary_max": 1582,
      "salary_min": 1250,
      "published_at": "2026-12-23T04:02:28Z",
      "contract_type": "internship",
      "salary_period": "monthly",
      "salary_currency": "EUR"
    },
    {
      "url": "https://www.welcometothejungle.com/fr/companies/web-atrio/jobs/consultant-e-python-flask-cdi-ou-freelance-full-remote",
      "city": "Lyon",
      "slug": "consultant-e-python-flask-cdi-ou-freelance-full-remote",
      "title": "Consultant.e Python / IA – CDI",
      "remote": "fulltime",
      "company": {
        "name": "Web-atrio",
        "slug": "web-atrio",
        "logo_url": "https://cdn-images.welcometothejungle.com/OT8xBdaDryNtkrGGUlFZyGlqRXEVg1k5oYGNHN5j0J0/rs:auto:400/q:85/czM6Ly93dHRqLXByb2R1Y3Rpb24vdXBsb2…",
        "reference": "rwrrAc"
      },
      "country": "FR",
      "sectors": [
        "Logiciels",
        "SaaS / Cloud Services"
      ],
      "position": 3,
      "reference": "c3502d72-3937-402a-8bce-70ec5866ad58",
      "profession": "Ingénieur en intelligence artificielle",
      "salary_max": 48000,
      "salary_min": 44000,
      "published_at": "2026-12-24T15:06:37Z",
      "contract_type": "full_time",
      "salary_period": "yearly",
      "salary_currency": "EUR"
    }
  ],
  "pagination": {
    "next": "https://www.welcometothejungle.com/fr/jobs?query=python&page=2",
    "page": 1,
    "per_page": 30,
    "total_pages": 34,
    "total_results": 6678
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Offers of the page: position, reference, title, slug, url, contract_type, remote, published_at, salary_min, salary_max, salary_currency, salary_period, city, co |
| `results[].url` | string |  |
| `results[].city` | string |  |
| `results[].slug` | string |  |
| `results[].title` | string |  |
| `results[].remote` | string |  |
| `results[].company` | object |  |
| `results[].country` | string |  |
| `results[].sectors` | string[] |  |
| `results[].position` | integer |  |
| `results[].reference` | string |  |
| `results[].profession` | string |  |
| `results[].salary_max` | integer |  |
| `results[].salary_min` | integer |  |
| `results[].published_at` | string |  |
| `results[].contract_type` | string |  |
| `results[].salary_period` | string |  |
| `results[].salary_currency` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next (URL of the following search page). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Company | Search |
|---|---|---|
| cURL (Bash) | [`company`](examples/curl/company.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`company`](examples/php/company.php) | [`search`](examples/php/search.php) |
| C# | [`company`](examples/csharp/Company.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`company`](examples/go/company.go) | [`search`](examples/go/search.go) |
| Java | [`company`](examples/java/CompanyExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`company`](examples/ruby/company.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`company`](examples/nodejs/company.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Lead generation** — Build target account lists from public company data.
- **CRM enrichment** — Keep firmographics, websites and descriptions up to date.
- **Market mapping** — Map competitors and segments across countries and industries.
- **Investment research** — Screen companies, funding and signals for deal flow.
- **Job market analytics** — Track hiring, roles and salaries where available.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Welcome to the Jungle plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=welcometothejungle-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Welcome to the Jungle?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/welcometothejungle/company` **100**, `/v2/welcometothejungle/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=welcometothejungle-scraper) for plans.

### What data does the Welcome to the Jungle API return?

Each endpoint returns structured JSON: **Welcome to the Jungle Company** — `url`, `name`, `slug`, `links[]`, `links[].url`, `links[].kind`; **Welcome to the Jungle Search** — `results[]`, `results[].url`, `results[].city`, `results[].slug`, `results[].title`, `results[].remote`.

### How do I paginate Welcome to the Jungle results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `language` — see the parameter tables above for accepted values.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Capterra Scraper API](https://github.com/piloterr/capterra-scraper)
- [ClearedJobs Scraper API](https://github.com/piloterr/clearedjobs-scraper)
- [Company Database Scraper API](https://github.com/piloterr/company-data-api)
- [Crunchbase Scraper API](https://github.com/piloterr/crunchbase-scraper)
- [Europages Scraper API](https://github.com/piloterr/europages-scraper)
- [Fiverr Scraper API](https://github.com/piloterr/fiverr-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=welcometothejungle-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=welcometothejungle-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=welcometothejungle-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=welcometothejungle-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Welcome to the Jungle is a trademark of its respective owner. This repository is not affiliated with or endorsed by Welcome to the Jungle. Examples are released under the MIT license.</sub>
