# URL to markdown: comparing APIs that turn web pages into LLM-ready markdown (2026)

Turning a URL into clean markdown is the first step in most LLM pipelines that read the web. This guide compares the hosted APIs, open-source libraries, and free one-off tools that do the conversion, with prices per 1,000 pages and what we saw when we ran five of them on the same three URLs.

## The short answer

A URL to markdown API fetches a web page, renders it if it needs JavaScript, strips navigation and other boilerplate, and returns the main content as markdown an LLM can read. For a free, keyless start, Jina Reader (`r.jina.ai`) and markdown.new convert a URL when you prefix it in the address bar. For production, Firecrawl, Parallel Extract, Tavily Extract, Exa Contents, and Cloudflare's Browser Run `/markdown` endpoint all cost roughly $0.10 to $5 per 1,000 pages. If you'd rather run the conversion yourself, Crawl4AI, trafilatura, and Readability plus Turndown are open source.

Parallel makes one of the tools in this comparison. Every price and limit below was checked on the vendor's own pricing or documentation page on December 18, 2026. The hands-on section is a small spot check on three URLs, not a benchmark.

## What does a URL to markdown API do?

A URL to markdown API does three jobs in one call: it fetches the page, finds the main content, and serializes that content as markdown. The fetch step decides whether JavaScript-rendered content shows up at all. The content step decides how much navigation, cookie text, and footer links reach your model. The serialization step decides whether tables, headings, and links survive.

Markdown is the usual target because it keeps document structure in very few characters. On our test page, the Wikipedia article on Markdown, 336 KB of raw HTML became 41 to 55 KB of markdown from the APIs below.

This guide is narrower than our [roundup of web extraction APIs](https://parallel.ai/articles/best-web-extraction-apis). It covers only the conversion job: you have a URL, and you want markdown back. If you're publishing your own site and want agents to find a markdown version, see [llms.txt](https://parallel.ai/learn/llms-txt) instead.

## URL to markdown APIs compared

The table below lists hosted services that take a URL and return markdown. Prices are per 1,000 pages at list price, checked December 18, 2026, with sources linked in the sections that follow.

| Service | Price per 1,000 pages | JS rendering | PDFs | Objective-focused excerpts | Free tier | Rate limit | Pages that need clicks |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Parallel Extract](https://docs.parallel.ai/extract/modes), fast mode | $1 | Yes | Yes | Yes (`objective`, `search_queries`) | Up to $80 signup credits, $5/month with a card on file | 600/min | No, use advanced mode |
| Parallel Extract, advanced mode | $5 | Yes | Yes | Yes | Same as above | 120/min | Yes, driven by your objective |
| [Jina Reader](https://jina.ai/reader) | About $0.05 per million output tokens ($50 for 1 billion), so roughly $0.25 at 5,000 tokens a page | Yes | Yes | No (CSS selector targeting) | Keyless use, 10M tokens per new key | 20 RPM keyless, 500 with a key | No |
| [Firecrawl /scrape](https://www.firecrawl.dev/pricing) | $0.99 on Standard, $3.80 on Hobby | Yes | Yes, +1 credit per PDF page | Highlights format, +4 credits | 1,000 credits/month, keyless tier | 10/min free, 500/min Standard | Yes, scripted actions |
| [Cloudflare Browser Run /markdown](https://developers.cloudflare.com/browser-run/quick-actions/markdown-endpoint) | $0.09 per browser hour after 10 included hours | Yes | Use Workers AI `toMarkdown()` for files | No | 10 browser minutes/day | 1 request/10 s free, 30/s paid | Through your own Puppeteer or Playwright session |
| [markdown.new](https://markdown.new/) | Free | With `method=browser` | Not in our test | No | Free, no signup | 500/day per IP | No |
| [Tavily Extract](https://docs.tavily.com/documentation/api-credits) | $1.00 to $1.60 basic, $2.00 to $3.20 advanced | Advanced depth | Not stated in the Extract reference | Yes (`query`, `chunks_per_source`) | 1,000 credits/month | 100 RPM free, 1,000 paid | No |
| [Exa Contents](https://exa.ai/pricing) | $1 per content type | Yes | Yes, OCR up to 50 pages | Yes (highlights, billed separately) | $10 credits/month | 100 QPS on /contents | No |
| [Spider /scrape](https://spider.cloud/api/scrape) | Usage-based (bandwidth plus compute), varies with page weight ([pricing](https://spider.cloud/pricing)) | Yes, browser mode | Yes | No | 2,500 credits at signup, keyless tier | 4 RPM keyless, higher with a key | Not covered here |

Notes on the math: Firecrawl's figures divide plan price by included credits at 1 credit per page. Tavily bills 1 credit per 5 successful URLs on basic depth and 2 on advanced, at $0.005 to $0.008 per credit. Cloudflare bills browser time, so at 5 seconds of browser time per page, 1,000 pages cost about $0.13 past the included hours (our arithmetic, not a Cloudflare figure).

## Hosted URL to markdown APIs, one by one

### Parallel Extract

[Parallel Extract](https://parallel.ai/products/extract) takes up to 20 URLs per request and returns markdown for each, including JavaScript-rendered pages and PDFs. Set `full_content` for the whole page, or pass an `objective` and up to five `search_queries` to get only the excerpts that answer it. On the Wikipedia test page, an objective about table syntax returned about 18,000 characters of excerpts instead of 41,000 of full content. The free path is the [Parallel Search MCP](https://parallel.ai/mcp), whose `web_fetch` tool is backed by Extract and needs no account. Extract doesn't crawl or map sites, and it isn't an unblocker or proxy.

### Jina Reader

[Jina Reader](https://jina.ai/reader) has the simplest interface in this list: put `https://r.jina.ai/` in front of any URL. It works with no key at 20 requests per minute, renders JavaScript in a headless browser by default, reads PDFs, and bills keyed requests by the tokens in the response. Every new key includes 10 million free tokens, and the [rate limit table](https://jina.ai/api-dashboard/rate-limit) lists 500 RPM for free and paid keys and 5,000 for premium. Behavior is set through headers such as `X-Engine` and `X-No-Cache`. Our [Jina Reader vs. Parallel](https://parallel.ai/articles/jina-ai-reader-vs-parallel) comparison covers token billing in more detail.

### Firecrawl

Firecrawl's `/scrape` endpoint returns markdown, HTML, links, screenshots, or JSON, and it can run browser actions before scraping. The [free plan](https://docs.firecrawl.dev/billing) gives 1,000 credits a month, scrape also works with no key (capped per IP per day), and Standard is $99 a month for 100,000 credits. PDF parsing adds 1 credit per PDF page. Firecrawl also offers crawl and map endpoints and a self-hostable open-source core. See [Firecrawl vs. Parallel](https://parallel.ai/articles/firecrawl-vs-parallel) for a fuller comparison.

### Cloudflare Browser Run and markdown.new

Cloudflare's Browser Run (previously Browser Rendering) has a `[/markdown](https://developers.cloudflare.com/browser-run/quick-actions/markdown-endpoint)`[ endpoint](https://developers.cloudflare.com/browser-run/quick-actions/markdown-endpoint) that loads a URL in a real browser and returns markdown, or converts HTML you send it. It fits well if you already run on Cloudflare Workers, since a Worker can call it through a binding with no API token. [Pricing](https://developers.cloudflare.com/browser-run/pricing/) and [limits](https://developers.cloudflare.com/browser-run/limits/) follow your Workers plan, as listed in the table.

[markdown.new](https://markdown.new/) is a free service that describes itself as Cloudflare-powered. It first asks the site for `text/markdown`, then falls back to Workers AI conversion, then to a headless browser. It allows 500 requests per day per IP with no signup.

### Tavily Extract and Exa Contents

Both come from search API companies, and both can focus the output on a query. [Tavily Extract](https://docs.tavily.com/api-reference/endpoint/extract) returns markdown by default for up to 20 URLs, and its advanced depth handles JavaScript-rendered pages and tables. Its free 1,000 monthly credits cover 5,000 basic extractions. [Exa Contents](https://exa.ai/docs/contents/quickstart) bills each content type (full text, highlights, or summary) separately at $1 per 1,000 pages.

### Spider, ScrapingBee, ScraperAPI, and Diffbot

[Spider](https://spider.cloud/pricing) bills by bandwidth and compute rather than per page, so cost varies with page weight (Spider's own estimates for light static pages differ between its pricing page and FAQ), and it has a keyless free tier. It also has a `[/transform](https://spider.cloud/api/transform)`[ endpoint](https://spider.cloud/api/transform) for HTML you already hold, a true HTML to markdown API at $0.0001 per document.

Two proxy-based scraping APIs also return markdown with one parameter. ScrapingBee uses `return_page_markdown`, and its [FAQ](https://www.scrapingbee.com/faq) lists JavaScript-rendered requests at $1.27 per 1,000 on Hobby down to $0.24 on its largest plan. ScraperAPI uses `output_format=markdown`, and `render=true` costs [10 credits](https://docs.scraperapi.com/getting-started/quick-start/credits-and-requests-costs), or $4.90 per 1,000 rendered pages on the $49 Hobby plan.

[Diffbot's Extract API](https://www.diffbot.com/docs/extract) returns clean article text and normalized HTML inside JSON, not markdown, at 1 credit per page. Its Startup plan is $299 for 250,000 credits, about $1.20 per 1,000 pages.

## A small spot check on three URLs

We ran five hosted services on the same three public URLs on December 18, 2026: a long static article (the [Wikipedia article on Markdown](https://en.wikipedia.org/wiki/Markdown)), a page whose content is rendered by JavaScript ([quotes.toscrape.com/js](https://quotes.toscrape.com/js/), a public scraping sandbox), and a 15-page PDF ([arXiv 1706.03762](https://arxiv.org/pdf/1706.03762)). We used keyless tiers for Jina, markdown.new, Firecrawl, and Spider, and an API key for Parallel. Each URL ran once or twice, so treat this as a spot check. Several responses came from the vendor's cache, which makes latency numbers hard to compare.

| Service | Wikipedia article | JavaScript quotes page | 15-page PDF |
| --- | --- | --- | --- |
| Parallel Extract, fast | Main content only, tables kept as pipe tables, some stray spaces before punctuation | All 10 quotes, tags missing on 4 | Full text with superscripts kept, tables flattened to lines of text |
| Jina Reader | Main content only, tables kept | Cached default: no quotes. With `X-No-Cache`: all 10 quotes, no tags, first author missing | Full text, tables flattened |
| Firecrawl | Main content only, tables kept | All 10 quotes, tag words run together | Tables rebuilt as markdown tables, though exponents lost formatting ("1020" for 10²⁰) |
| markdown.new | Kept "Jump to content", navbox tables padded into very long lines, and a JSON-LD block, about twice the size | Default: no quotes. With `method=browser`: all quotes and tags | Default method returned raw PDF bytes |
| Spider (keyless) | Kept the site header and category links | No quotes, including with `request: "chrome"` on the free tier | Full text, tables flattened |

Latency on live fetches was 6.1 seconds for Parallel with all three URLs in one request, 2.4 to 3.7 seconds per URL for Jina, and 0.7 to 1.3 seconds per URL for Firecrawl. Cached responses from Parallel and Firecrawl came back in under a second.

What we took from it: on ordinary articles, the established APIs produce similar, clean output, and differences show up at the edges. Firecrawl handled PDF tables better than the rest. Caching changed the JavaScript page result for two services, and keyless tiers may fetch more lightly than paid keys, so check both before you judge output.

## How do I convert a website to markdown myself?

You can convert a website to markdown with open-source libraries if you're willing to fetch and render pages yourself. The tools split into two groups: those that pick out the main content, and those that only convert HTML you give them.

- **Crawl4AI** is an Apache 2.0 Python crawler that renders pages in a browser and emits LLM-oriented markdown, with optional content filters. See [Crawl4AI vs. Parallel](https://parallel.ai/articles/crawl4ai-vs-parallel).
- **trafilatura** (Apache 2.0 since v1.8.0) extracts the main text and metadata and outputs markdown. It fetches without a browser, so in our test it returned no quotes from the JavaScript page.
- **Mozilla Readability plus Turndown** is the common JavaScript pairing. [Readability](https://github.com/mozilla/readability) (Apache 2.0) isolates the article, and [Turndown](https://github.com/mixmark-io/turndown) (MIT) converts it, with a plugin for GitHub-style tables.
- **markitdown** from Microsoft (MIT) converts PDF, Word, Excel, HTML, and other files you already have to markdown.
- **html2text** (GPL-3.0) and **pandoc** (GPL) convert HTML you supply. Check the license before you ship either inside a closed product.

For one page by hand, browser extensions and free web converters, such as those Firecrawl and urltomarkdown.com host, need no code. Self-hosting removes the per-page fee, and you take on browser infrastructure, retries, and sites that block datacenter traffic.

## PDF to markdown for LLMs

Most hosted URL to markdown APIs accept a PDF URL the same way they accept a web page, and Parallel, Jina, Firecrawl, Exa, and Spider all returned or document PDF text. Tables are the weak spot. In our spot check, only Firecrawl rebuilt the PDF's tables as markdown tables. If your PDFs are table-heavy, such as filings or spec sheets, test a few first or look at dedicated document parsers. For scanned PDFs, Exa documents OCR on up to 50 pages.

## When does advanced mode matter?

Advanced mode matters when the content you need appears only after someone clicks, opens a tab, pages through results, or submits a form. A standard URL to markdown call returns the page as loaded, which on those pages means the menu and an empty container.

We tested this on the [scrapethissite.com AJAX page](https://www.scrapethissite.com/pages/ajax-javascript/), where films load only after you click a year. Fast mode, Jina, and Firecrawl's plain scrape returned the year links with no films. Advanced mode, given an objective asking for the 2012 winners, clicked 2012 and returned all 15 films with nominations and awards as a markdown table in 17 to 19 seconds. The Best Picture column came back empty because the site marks it with an icon.

Advanced mode costs $5 per 1,000 URLs, typically takes 20 seconds to 2 minutes per URL, and is limited to 120 requests a minute, per the [modes docs](https://docs.parallel.ai/extract/modes). It doesn't log in, solve CAPTCHAs, get past paywalls, or make purchases. Firecrawl's actions and Cloudflare's browser sessions can reach the same content if you script the clicks yourself. The [launch post](https://parallel.ai/blog/introducing-advanced-mode-for-parallel-extract) has more examples.

## When is markdown conversion the wrong tool?

Markdown conversion is the wrong tool when your code needs fields, not prose. If you want a price, a list of executives, or a product spec as typed values, ask for JSON against a schema. Parallel's [Task API](https://parallel.ai/pricing) returns schema-shaped JSON with citations from $5 per 1,000 runs, and Firecrawl's JSON format and Diffbot's page-type APIs do similar jobs. Our [article extraction API guide](https://parallel.ai/articles/article-extraction-api-a-developers-guide-to-structured-web-data) covers that path.

It's also the wrong first step when you don't yet know which URLs to read (a search API finds them), or when you want a whole site (a crawler's job).

## How to choose

- **A prototype or a low-volume agent with no signup:** Jina Reader keyless, markdown.new, Firecrawl keyless, or the Parallel Search MCP's `web_fetch`.
- **Agents that need only the relevant part of each page:** Parallel Extract with an `objective`, Tavily Extract with `query`, or Exa highlights.
- **Whole-site ingestion or scripted browser steps:** Firecrawl, Spider, or Crawl4AI.
- **Content behind tabs, pagination, or forms, with no scripts to maintain:** Parallel Extract advanced mode.
- **Fields rather than text:** a structured extractor such as the Task API.

## Convert a URL to markdown with Parallel Extract

The Python example below returns full-page markdown. We ran it on December 18, 2026.

### Python

```python
import os
import requests

resp = requests.post(
    "https://api.parallel.ai/v1/extract",
    headers={"x-api-key": os.environ["PARALLEL_API_KEY"]},
    json={
        "urls": ["https://en.wikipedia.org/wiki/Markdown"],
        "advanced_settings": {"full_content": True},
    },
    timeout=120,
)
resp.raise_for_status()
for result in resp.json()["results"]:
    print(result["title"])
    print(result["full_content"][:500])
```

For content behind a click, add `mode` and an objective, and allow a longer timeout. `full_content` and `fetch_policy` must sit inside `advanced_settings` on `/v1/extract`, or the API returns a 422.

### cURL

```bash
curl https://api.parallel.ai/v1/extract \
  -H "Content-Type: application/json" \
  -H "x-api-key: $PARALLEL_API_KEY" \
  --max-time 300 \
  -d '{
    "urls": ["https://www.scrapethissite.com/pages/ajax-javascript/"],
    "objective": "List the 2012 Oscar-winning films with nominations and awards",
    "mode": "advanced",
    "advanced_settings": {"fetch_policy": {"timeout_seconds": 90}}
  }'
```

## Frequently asked questions

**Is there a free URL to markdown API with no key?**

Yes. Jina Reader works with no key at 20 requests per minute when you prefix a URL with `https://r.jina.ai/`. markdown.new allows 500 requests a day per IP. Firecrawl and Spider offer keyless tiers with daily or per-minute caps, and the Parallel Search MCP's `web_fetch` tool needs no account. Keyless tiers can use lighter fetching or caching, so test the pages you care about.

**What is a good alternative to r.jina.ai?**

markdown.new uses the same prefix pattern with no signup, at 500 requests per day per IP. Firecrawl's scrape endpoint has a keyless tier and adds crawling and browser actions. Parallel Extract adds objective-focused excerpts and an advanced mode for content behind clicks, at $1 or $5 per 1,000 URLs. Self-hosting Jina's open-source Reader code is another option. Our [Jina Reader alternatives guide](https://parallel.ai/articles/jina-reader-alternatives) compares seven options in detail.

**How do I convert a PDF to markdown for an LLM?**

Pass the PDF's URL to a URL to markdown API that documents PDF support, such as Parallel Extract, Jina Reader, Firecrawl, or Exa Contents. Text usually converts well. Tables vary: in our test only Firecrawl rebuilt PDF tables as markdown tables. For local files, Microsoft's markitdown converts PDFs, Word, and Excel documents to markdown.

**Why convert HTML to markdown before sending it to an LLM?**

Markdown keeps headings, lists, links, and tables while dropping tags, scripts, and styles, so it uses far fewer tokens. On our Wikipedia test page, 336 KB of HTML became 41 to 55 KB of markdown. Smaller input lowers cost, leaves room in the context window for more sources, and gives the model less irrelevant text to read.

**What's the difference between an HTML to markdown API and a URL to markdown API?**

An HTML to markdown API converts HTML you already have and fetches nothing, like Spider's `/transform` endpoint or Cloudflare's `/markdown` with an `html` body. A URL to markdown API also fetches and renders the page. Use the first when you already crawl pages yourself, and the second when you want one call from URL to markdown.

**Related reading:** [The best AI web scrapers and extraction APIs for LLMs in 2026](https://parallel.ai/articles/best-web-extraction-apis) / [Jina Reader alternatives](https://parallel.ai/articles/jina-reader-alternatives) / [Firecrawl vs. Parallel](https://parallel.ai/articles/firecrawl-vs-parallel) / [llms.txt](https://parallel.ai/learn/llms-txt)
