---
name: web-search
description: The web data through the web-search MCP tools (Web search, Website crawler, Contact details). Use when the user wants the web data looked up, searched, exported, monitored or summarised.
---

# Web Search MCP

3 the web tools plus Apify's run and dataset tools, served by the `web-search` MCP server. Each the web tool starts a paid run on the user's Apify account. The run record comes back in the tool response; the rows are read from the run's dataset.

| Tool (client prefixes vary) | Use for |
|---|---|
| `laptime--web-search` | Web search: Results with title, URL, snippet, position and date, and the top pages as Markdown. |
| `laptime--website-content-crawler` | Website crawler: Websites, docs and blogs to clean Markdown and text: menus, footers and cookie banners removed, JavaScript pages and PDFs included. |
| `laptime--contact-details-scraper` | Contact details: Emails, phone numbers and social profiles from company websites. |
| `get-dataset-items` | Read the rows of a finished run |
| `get-actor-run` | Check a run that is still going |
| `fetch-actor-details` | Full input reference and README of any tool |

If only Apify's generic `call-actor` is available, call it with `actor: "laptime/<name>"` (for example `laptime/web-search`) and the same input; the run flow is the same.

## Run flow

1. **Start.** Call the tool with an input from the recipes below. The response is the run record: `runId`, `status`, `statusMessage` and `storages.datasets.default` with `id` and `itemCount`. Most Laptime runs finish within this first call.
2. **Wait if needed.** While `status` is `READY` or `RUNNING`, call `get-actor-run` with the `runId` and tell the user the run is still going. Never start a second run for the same question: a running run keeps working, and a new one is billed again.
3. **Fetch.** Call `get-dataset-items` with the dataset `id`, `limit` 20 to 50 and a `fields` projection of the main fields listed per tool. Page with `offset` until you have what the question needs.
4. **Answer.** Summarise with links. Read `statusMessage`: it says how many rows came back, and why when none did (rows that filters drop and runs that return nothing are not charged).

`FAILED` means the run broke: report `statusMessage` and change the input before retrying. `TIMED-OUT` and `ABORTED` can hold partial rows: fetch them and say the result is partial.

## Cost

Every returned row is billed to the user's Apify account (prices below are free-plan list prices; paid plans pay less). Start small (the limits in the recipes) unless the user asks for more, and say what a bigger run would cost before starting it.

## Tools and input recipes

### Web search (`laptime--web-search`)

$1 per 1,000 searches, empty searches free. Results in under a second per query (median, 30 Nov 2026). No API key. Bing web results with title, URL, snippet, position and date, Bing News and Wikipedia filling in, top pages as Markdown. Search tool for AI agents, MCP, RAG, SEO.

Through MCP this tool sends one HTTP request to the Actor's server: pass `method`, `path` and `query`. It answers in the response itself: no run starts in the user's account, and each request is charged per event.

- `GET /`: Search the web. Query parameters:
  - `query` (required)
  - `maxResults`
  - `readPages`
  - `outputFormats`: Comma-separated, e.g. `markdown,text`.
  - `countryCode`
  - `languageCode`
  - `allowedDomains`: Comma-separated, e.g. `wikipedia.org,github.com`.
  - `blockedDomains`: Comma-separated, e.g. `pinterest.com,quora.com`.
  - `provider`

Example call:

```json
{"method": "GET", "path": "/", "query": {"query": "openai api pricing", "maxResults": 5}}
```

Output: Main fields: query, position, title, url, snippet, siteName, date, domain, status, reason.

Cost: pay per result, no start fee (Free-plan prices; paid Apify plans pay less): Search $1 per 1,000, Page read $1 per 1,000.

### Website crawler (`laptime--website-content-crawler`)

$1 per 1,000 pages, JavaScript pages included, no start fee. 20 pages in about 3 s. No login. Websites, docs, blogs or URL lists to clean Markdown and text for LLMs, RAG and AI agents: menus, footers and cookie banners removed, title, language, headings, RAG chunks, sitemaps, PDFs.

Inputs (other fields: `fetch-actor-details`):

- `startUrls`: Websites, sections or pages to crawl, e.g. https://docs.example.com/, example.com/blog/ or one article
- `maxCrawlPages` (default 100): Most pages saved in this run (all start URLs together); crawlScope (one of path|site|domain|pages): Which links to follow: path (default) = pages under the start URL (https://example.com/docs/ reads only /docs/... pages); site = every page of that host, www or not…
- `chunkSize` (default 0): Split each page into chunks of at most this many characters for embeddings, each with the headings above it (field chunks, view Chunks)
- `chunkOverlap` (default 0): Each chunk starts with up to this many characters from the end of the one before, cut at a word

the input the Store form opens with:

```json
{"startUrls": ["https://docs.apify.com/academy/scraping-basics-javascript"], "maxCrawlPages": 20}
```

documentation site to Markdown chunks for RAG:

```json
{"startUrls": ["https://docs.python.org/3/tutorial/"], "maxCrawlPages": 50, "chunkSize": 1500, "chunkOverlap": 150}
```

whole website to text for an AI chatbot:

```json
{"startUrls": ["https://paulgraham.com/articles.html"], "crawlScope": "site", "maxCrawlPages": 100}
```

Output: Main fields: url, title, wordCount, language, renderedWith, markdown.

Cost: pay per result, no start fee (Free-plan prices; paid Apify plans pay less): Page $1 per 1,000.

### Contact details (`laptime--contact-details-scraper`)

$0.99/1K websites, no start fee, dead sites free. 10 websites in 4.9 s, fastest of 4 contact scrapers we timed (18 Nov 2026). No login. Input website URLs or domains: emails with source page, phones, LinkedIn, X, Facebook, Instagram, YouTube, TikTok, address, contact page. Email verification.

Inputs (other fields: `fetch-actor-details`):

- `domains`: Company domains (stripe.com), website URLs (https://www.stripe.com/pricing) or email addresses (jane@stripe.com, which means stripe.com); startUrls (format [{"url": "https://..."}]): The same as Domains, in the format of vdrmota/contact-info-scraper, so its saved inputs work here unchanged
- `maxPagesPerDomain` (default 3): Pages read after the homepage to find emails, phones and the address: contact, imprint/legal notice, about and privacy pages, in that order (found from the homepage's…
- `deepEmailSearch` (default true): When the homepage and the extra pages show no email, read up to 3 more pages (help, terms, press, careers, /contact-us, /impressum…) before giving up
- `verifyEmails` (default false): Checks each email found (up to 10 per domain): syntax, does its domain exist and accept email (MX), disposable inbox, role address (info@) and free webmail

the input the Store form opens with:

```json
{"domains": ["basecamp.com", "allbirds.com", "hubspot.com"]}
```

emails, phones and socials of local businesses, verified:

```json
{"domains": ["joesbarbershop.com", "smithlawfirm.com", "fabfinds.co.uk"], "verifyEmails": true}
```

fastest contact pass: homepage only:

```json
{"domains": ["stripe.com", "figma.com", "notion.so"], "maxPagesPerDomain": 0, "deepEmailSearch": false}
```

Output: Main fields: domain, status, companyName, description, email, phone, socials.linkedin, socials.x, socials.facebook, socials.instagram, country, language.

Cost: pay per result, no start fee (Free-plan prices; paid Apify plans pay less): Website enriched $0.99 per 1,000, Google ads check $1 per 1,000, Email verified $0.50 per 1,000, Blocked site recovered $2 per 1,000, AI company labels $0.30 per 1,000, AI custom question $0.05 per 1,000.
