<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=fiverr-scraper"><img src="images/banner.png" alt="Fiverr Scraper API by Piloterr – scrape Fiverr data as JSON" width="100%"></a>
</p>

# Fiverr Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=fiverr-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Fiverr Scraper API** lets you extract public data from Fiverr as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Fiverr Profile Info API** — Read a public Fiverr seller page by username or URL: user details, rating, seller level, gigs and response time.
- **Fiverr Search API** — Search Fiverr gigs by keyword or search URL and get titles, links, images, seller names and levels, plus pagination details.

Use it for lead generation, CRM enrichment, market mapping, investment research or job market analytics.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Fiverr Profile Info API](#fiverr-profile-info-api) | `/v2/fiverr/profile/info` | 200 | Read a public Fiverr seller page by username or URL |
| [Fiverr Search API](#fiverr-search-api) | `/v2/fiverr/search` | 100 | Search Fiverr gigs by keyword or search URL and get titles, links, images, seller names and levels, plus pagination details. |

## Table of contents

- [How it works](#how-it-works)
- [Fiverr Profile Info API](#fiverr-profile-info-api)
- [Fiverr Search API](#fiverr-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=fiverr-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Fiverr Profile Info API

Read a public Fiverr seller page by username or URL: user details, rating, seller level, gigs and response time.

`GET | POST https://api.piloterr.com/v2/fiverr/profile/info` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Seller profile URL on fiverr.com, or the seller username. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/fiverr/profile/info",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.fiverr.com/username",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type FiverrProfileInfo = {
  user?: {
    id?: string;
    name?: string;
    address?: {
      country_code?: string;
      country_name?: string;
    };
    profile?: Record<string, unknown>;
    joined_at?: number;
    languages?: {
      code?: string;
      level?: string;
    }[];
    localization?: {
      timezone?: string;
    };
    profile_image_url?: string;
    is_activation_completed?: boolean;
  };
  agency?: Record<string, unknown>;
  is_pro?: boolean;
  rating?: {
    count?: number;
    score?: number;
  };
  benefits?: {
    hourly?: {
      eligible?: boolean;
    };
  };
  vacation?: Record<string, unknown>;
  gigs_data?: {
    title?: string;
    assets?: {
      id?: string;
      type?: string;
      cloud_img_main_gig?: string;
    }[];
    gig_id?: number;
    is_pro?: boolean;
    status?: string;
    gig_url?: string;
    price_i?: number;
    metadata?: {
      type?: string;
      value?: string[];
    }[];
    package_i?: number;
    seller_id?: number;
    extra_fast?: boolean;
    seller_img?: string;
    seller_url?: string;
    cached_slug?: string;
    category_id?: number;
    hourly_rate?: number;
    is_featured?: boolean;
    seller_name?: string;
    seller_level?: string;
    seller_online?: boolean;
    seller_rating?: {
      count?: number;
      score?: number;
    };
    seller_country?: string;
    num_of_packages?: number;
    sub_category_id?: number;
    gig_query_params?: Record<string, unknown>;
    [key: string]: unknown;
  }[];
  is_active?: boolean;
  portfolios?: {
    total_count?: number;
  };
  description?: string;
  hourly_rate?: {
    price_in_cents?: number;
  };
  intro_video?: {
    url?: string;
  };
  is_verified?: boolean;
  orders_data?: Record<string, unknown>;
  reviews_data?: {
    buying_reviews?: {
      reviews?: Record<string, unknown>[];
      user_id?: number;
      has_next?: boolean;
      breakdown?: Record<string, unknown>[];
      total_count?: number;
      star_summary?: Record<string, unknown>;
      reviews_snippet?: unknown[];
      seller_username?: string;
      filters_counters?: Record<string, unknown>;
      average_valuation?: number;
      reviews_as_seller?: boolean;
    };
    selling_reviews?: {
      reviews?: unknown[];
      user_id?: number;
      has_next?: boolean;
      total_count?: unknown;
      average_valuation?: unknown;
      reviews_as_seller?: boolean;
    };
  };
  seller_level?: string;
  testimonials?: {
    id?: string;
    text?: string;
    client?: {
      name?: string;
      role?: string;
      company?: string;
    };
    project?: {
      date?: number;
      name?: string;
    };
  }[];
  response_time?: {
    in_hours?: number;
  };
  upmarket_data?: {
    segment?: Record<string, unknown>;
  };
  certifications?: {
    year?: number;
    received_from?: string;
    certification_name?: string;
  }[];
  gig_categories?: {
    category_id?: number;
    sub_category_id?: number;
    nested_category_id?: number;
  }[];
  is_on_vacation?: boolean;
  notable_clients?: {
    company?: {
      name?: string;
      industry?: Record<string, unknown>;
      logo_image?: Record<string, unknown>;
      description?: string;
      in_fortune_list?: boolean;
    };
    ended_at?: number;
    started_at?: number;
    description?: string;
  }[];
  one_liner_title?: string;
  portfolios_data?: unknown[];
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.fiverr.com/username",
});

const response = await fetch(`https://api.piloterr.com/v2/fiverr/profile/info?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as FiverrProfileInfo;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/fiverr/profile/info
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.fiverr.com/username"}
```
</details>

### Output example

Response shape with placeholder values — field names follow the API reference.

```json
{
  "user": {
    "id": "example",
    "name": "example",
    "address": {
      "country_code": "example",
      "country_name": "example"
    },
    "profile": {},
    "joined_at": 0,
    "languages": [
      {}
    ],
    "localization": {
      "timezone": "example"
    },
    "profile_image_url": "example",
    "is_activation_completed": false
  },
  "agency": {},
  "is_pro": false,
  "rating": {
    "count": 0,
    "score": 0
  },
  "benefits": {
    "hourly": {
      "eligible": false
    }
  },
  "vacation": {},
  "gigs_data": [
    {
      "title": "example",
      "assets": [],
      "gig_id": 0,
      "is_pro": false,
      "status": "example",
      "gig_url": "example",
      "price_i": 0,
      "metadata": [],
      "package_i": 0,
      "seller_id": 0,
      "extra_fast": false,
      "seller_img": "example",
      "seller_url": "example",
      "cached_slug": "example",
      "category_id": 0,
      "hourly_rate": 0,
      "is_featured": false,
      "seller_name": "example",
      "seller_level": "example",
      "seller_online": false
    }
  ],
  "is_active": false,
  "portfolios": {
    "total_count": 0
  },
  "description": "example",
  "hourly_rate": {
    "price_in_cents": 0
  },
  "intro_video": {
    "url": "example"
  },
  "is_verified": false,
  "orders_data": {},
  "reviews_data": {
    "buying_reviews": {
      "reviews": [],
      "user_id": 0,
      "has_next": false,
      "breakdown": [],
      "total_count": 0,
      "star_summary": {},
      "reviews_snippet": [],
      "seller_username": "example",
      "filters_counters": {},
      "average_valuation": 0,
      "reviews_as_seller": false
    },
    "selling_reviews": {
      "reviews": [],
      "user_id": 0,
      "has_next": false,
      "total_count": "example",
      "average_valuation": "example",
      "reviews_as_seller": false
    }
  },
  "seller_level": "example",
  "testimonials": [
    {
      "id": "example",
      "text": "example",
      "client": {},
      "project": {}
    }
  ],
  "response_time": {
    "in_hours": 0
  },
  "upmarket_data": {
    "segment": {}
  },
  "certifications": [
    {
      "year": 0,
      "received_from": "example",
      "certification_name": "example"
    }
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `user` | object | Seller account: id, name, address, profile, join date, languages and picture. |
| `user.id` | string |  |
| `user.name` | string |  |
| `user.address` | object |  |
| `user.profile` | object |  |
| `user.joined_at` | integer |  |
| `user.languages[]` | object[] |  |
| `user.localization` | object |  |
| `user.profile_image_url` | string |  |
| `user.is_activation_completed` | boolean |  |
| `agency` | object | Team agency account the seller belongs to, or null for a solo seller. |
| `is_pro` | boolean | Whether the seller is marked Pro. |
| `rating` | object | Number of ratings and score. |
| `rating.count` | integer |  |
| `rating.score` | number |  |
| `benefits` | object | Platform benefits open to the seller, such as hourly contracts. |
| `benefits.hourly` | object |  |
| `vacation` | object | Vacation settings while the seller is away, or null. |
| `gigs_data[]` | object[] | Gigs: title, gig_id, status, price_i, seller level and rating. |
| `gigs_data[].title` | string |  |
| `gigs_data[].assets[]` | object[] |  |
| `gigs_data[].gig_id` | integer |  |
| `gigs_data[].is_pro` | boolean |  |
| `gigs_data[].status` | string |  |
| `gigs_data[].gig_url` | string |  |

## Fiverr Search API

Search Fiverr gigs by keyword or search URL and get titles, links, images, seller names and levels, plus pagination details.

`GET | POST https://api.piloterr.com/v2/fiverr/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword, or a gig search URL on fiverr.com with its filters. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/fiverr/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.fiverr.com/search/gigs?query=website+development",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type FiverrSearch = {
  results?: {
    id?: number;
    type?: string;
    title?: string;
    images?: string[];
    gig_url?: string;
    position?: number;
    seller_id?: number;
    seller_name?: string;
    seller_image?: string;
    seller_level?: string;
  }[];
  pagination?: {
    next?: number;
    total?: number;
    current?: number;
    other_pages?: number[];
    total_pages?: number;
    has_next_page?: boolean;
  };
};

const params = new URLSearchParams({
  "query": "https://www.fiverr.com/search/gigs?query=website+development",
});

const response = await fetch(`https://api.piloterr.com/v2/fiverr/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as FiverrSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/fiverr/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.fiverr.com/search/gigs?query=website+development"}
```
</details>

### Output example

Response shape with placeholder values — field names follow the API reference.

```json
{
  "results": [
    {
      "id": 0,
      "type": "example",
      "title": "example",
      "images": [],
      "gig_url": "example",
      "position": 0,
      "seller_id": 0,
      "seller_name": "example",
      "seller_image": "example",
      "seller_level": "example"
    }
  ],
  "pagination": {
    "next": 0,
    "total": 0,
    "current": 0,
    "other_pages": [
      0
    ],
    "total_pages": 0,
    "has_next_page": false
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Gigs on the page, each with id, position, title, type, gig_url, images, seller_id, seller_name, seller_level and seller_image. |
| `results[].id` | integer |  |
| `results[].type` | string |  |
| `results[].title` | string |  |
| `results[].images` | string[] |  |
| `results[].gig_url` | string |  |
| `results[].position` | integer |  |
| `results[].seller_id` | integer |  |
| `results[].seller_name` | string |  |
| `results[].seller_image` | string |  |
| `results[].seller_level` | string |  |
| `pagination` | object | current, total, total_pages, has_next_page, next (next page number) and other_pages. |
| `pagination.next` | integer |  |
| `pagination.total` | integer |  |
| `pagination.current` | integer |  |
| `pagination.other_pages` | integer[] |  |
| `pagination.total_pages` | integer |  |
| `pagination.has_next_page` | boolean |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Profile Info | Search |
|---|---|---|
| cURL (Bash) | [`profile-info`](examples/curl/profile_info.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`profile-info`](examples/php/profile_info.php) | [`search`](examples/php/search.php) |
| C# | [`profile-info`](examples/csharp/ProfileInfo.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`profile-info`](examples/go/profile_info.go) | [`search`](examples/go/search.go) |
| Java | [`profile-info`](examples/java/ProfileInfoExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`profile-info`](examples/ruby/profile_info.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`profile-info`](examples/nodejs/profile_info.mjs) | [`search`](examples/nodejs/search.mjs) |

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
- **One API key, hundreds of sources** — Fiverr plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=fiverr-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Fiverr?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/fiverr/profile/info` **200**, `/v2/fiverr/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=fiverr-scraper) for plans.

### What data does the Fiverr API return?

Each endpoint returns structured JSON: **Fiverr Profile Info** — `user`, `user.id`, `user.name`, `user.address`, `user.profile`, `user.joined_at`; **Fiverr Search** — `results[]`, `results[].id`, `results[].type`, `results[].title`, `results[].images`, `results[].gig_url`.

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
- [Franchise Direct Scraper API](https://github.com/piloterr/franchisedirect-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=fiverr-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=fiverr-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=fiverr-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=fiverr-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Fiverr is a trademark of its respective owner. This repository is not affiliated with or endorsed by Fiverr. Examples are released under the MIT license.</sub>
