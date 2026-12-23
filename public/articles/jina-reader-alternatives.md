# The best Jina Reader alternatives in 2026

Jina Reader, now part of Elastic, still turns any URL into markdown when you put r.jina.ai in front of it. This guide compares seven alternatives on price per 1,000 pages, free tiers, and whether they can click through a page, with prices checked December 18, 2026, a tested switch to Parallel Extract, and the cases where Jina Reader is still the better pick.

## The short answer

The right Jina Reader alternative depends on why you're leaving r.jina.ai. If you want a flat price per URL, batches of up to 20 URLs, and pages whose content only appears after a click, Parallel Extract costs $1 per 1,000 URLs in fast mode and $5 per 1,000 in advanced mode. For crawling whole sites, Firecrawl is the closest hosted option, and for self-hosting under Apache 2.0, Crawl4AI. Jina Reader is still one of the cheapest options for short pages, at $0.05 per million output tokens, and the easiest to try, with no key at 20 requests a minute.

Parallel makes one of the tools in this comparison. Every price and limit below comes from the vendor's own pricing page or docs, read on December 18, 2026, and each links to its source. We ran the same two test pages through r.jina.ai and Parallel Extract on the same day, and the results are further down.

## Jina Reader API pricing and rate limits in December 2026

Jina Reader is a hosted API that returns a page as LLM-friendly markdown, billed by the tokens in each response, and it now belongs to Elastic. Elastic [completed its acquisition of Jina AI on October 9, 2025](https://ir.elastic.co/News--Events/news/news-details/2025/Elastic-Completes-Acquisition-of-Jina-AI-a-Leader-in-Frontier-Models-for-Multimodal-and-Multilingual-Search/default.aspx). The self-serve API still runs on Jina keys at jina.ai, while purchase orders, contracts, and commercial model licenses go through Elastic Sales. Per [Jina's Reader FAQ](https://jina.ai/reader/), Elastic has sold the commercial license for Jina's models, including ReaderLM-v2, as its own SKU since August 10, 2026.

Pricing, from the price table on [jina.ai/reader](https://jina.ai/reader/) (read December 18, 2026):

- **Free, no key:** prepend `https://r.jina.ai/` to a URL. No tokens are charged, at 20 requests a minute.
- **Free key:** 10 million tokens per new key, labeled "Non-commercial use only (CC-BY-NC)", at 500 requests a minute.
- **Prototype Development:** $50 for 1 billion tokens ($0.050 per million) on a standard key, also 500 requests a minute.
- **Production Deployment:** $500 for 11 billion tokens ($0.045 per million) on a premium key, at 5,000 requests a minute.

Reader counts the tokens in the output it returns. The search endpoint, `s.jina.ai`, needs a key and charges a fixed amount per request starting at 10,000 tokens. Failed requests aren't charged, and [Jina's rate-limit table](https://jina.ai/api-dashboard/rate-limit) lists an average Reader latency of 7.9 seconds.

The feature set is wide. Headers choose the engine (`X-Engine: direct` for a plain HTTP fetch, a headless browser by default, or an experimental Cloudflare renderer), keep or drop CSS selectors (`X-Target-Selector`, `X-Remove-Selector`), wait for an element (`X-Wait-For-Selector`), cap spend (`X-Token-Budget`), caption images (`X-With-Generated-Alt`), and swap the output (`X-Respond-With: readerlm-v2` for Jina's 1.54B-parameter HTML-to-markdown model, or `jina-ocr-v1` at about 40 times the tokens). It reads PDFs, forwards cookies, and can route through your proxy.

Where teams run into limits:

- **Rate limits on cheaper keys.** A paid $50 key stays at 500 requests a minute, the same as a free key. The jump to 5,000 comes with the $500 package.
- **Commercial use.** The free 10 million tokens are labeled non-commercial, so commercial work starts at $50.
- **One URL per call.** Reader has no crawl or map endpoint. You discover the URLs yourself.
- **Interaction needs scripting.** Reader can run your JavaScript before extraction, but you write the click logic, and script injection requires an API key (our keyless call returned a 401 saying so).
- **Cost moves with page length.** A long page costs more tokens than a short one, so spend is hard to forecast before the call.

## Jina Reader alternatives at a glance

Prices are per 1,000 plain pages, from each vendor's pricing page on December 18, 2026, before extras such as JSON extraction. Jina's cost depends on page length, so two page sizes are shown.

| Tool | Best for | Price per 1,000 pages | Free tier | Clicks and forms | Open source |
| --- | --- | --- | --- | --- | --- |
| Jina Reader (reference) | One URL to markdown, keyless | $0.25 at 5,000 tokens a page, $1.00 at 20,000 ([source](https://jina.ai/reader/)) | 20 requests a minute with no key, 10M non-commercial tokens per key | Your own injected script, with a key | Reader code Apache-2.0, models CC-BY-NC |
| Parallel Extract | Agents reading known URLs, pages that need a click | $1 (fast), $5 (advanced) ([source](https://parallel.ai/pricing)) | Up to $80 in signup credits, $5 a month with a card, keyless MCP fetch | Yes, advanced mode works from an objective | No |
| Firecrawl | Crawling whole sites | $3.80 (Hobby) to $0.99 (Standard) ([source](https://www.firecrawl.dev/pricing)) | 1,000 credits a month | Yes, page actions and Interact | Yes, AGPL-3.0 |
| Cloudflare Browser Run | Teams already on Workers | Browser time, $0.09 per hour after 10 included hours ([source](https://developers.cloudflare.com/browser-run/pricing)) | 10 browser minutes a day | Yes, through Puppeteer or Playwright sessions | No |
| Tavily Extract | Search and extract from one vendor | $1.60 pay as you go to $1.00 (Growth), basic depth ([source](https://docs.tavily.com/documentation/api-credits)) | 1,000 credits a month | No | No |
| Exa contents | Teams that search with Exa | $1 per content type ([source](https://exa.ai/pricing)) | $10 a month plus a $10 bonus | No | No |
| Crawl4AI | Self-hosting | Free to run, Cloud from $10 a month ([source](https://crawl4ai.com/pricing)) | Cloud 1,000 credits a month | Yes, your own JavaScript | Yes, Apache-2.0 |
| Spider | Cheap bulk crawling | Usage-based, varies with page weight ([pricing](https://spider.cloud/pricing)) | $0.25 of credits at signup | Through its cloud browser | Engine MIT |

Check each vendor's documentation for current pricing before you commit.

## The best Jina Reader alternatives in 2026

### 1. Parallel Extract

Parallel Extract takes up to 20 URLs per request and returns each page as markdown, as excerpts focused on an `objective` you write, or both. It reads JavaScript-rendered pages and PDFs. Fast mode costs $1 per 1,000 URLs and usually answers in seconds. Advanced mode costs $5 per 1,000 URLs and uses a headless browser that clicks tabs and toggles, opens modals, paginates, and fills search bars and forms until it reaches the content the objective describes, typically in 20 seconds to 2 minutes per URL. Extract allows 600 requests a minute by default, and advanced mode 120 a minute within that. See the [Extract product page](https://parallel.ai/products/extract) and the [advanced mode launch post](https://parallel.ai/blog/introducing-advanced-mode-for-parallel-extract).

Advanced mode doesn't log in, solve CAPTCHAs, or get past paywalls, and Extract doesn't crawl sites. For one-off reads, the hosted Parallel Search MCP at `https://search.parallel.ai/mcp` exposes a `web_fetch` tool backed by Extract, with no account or key.

Who it fits: agents that read known URLs inside a request path, need predictable cost per page, or hit pages where the data loads after a click. When to stay on Jina: your pages are short, since a 5,000-token page costs about $0.25 per 1,000 on Jina against $1 on Extract fast, or you need image captions or CSS-selector control. Our [head-to-head comparison of Jina AI Reader and Parallel](https://parallel.ai/articles/jina-ai-reader-vs-parallel) covers both products in more depth.

### 2. Firecrawl

Firecrawl is the closest hosted Jina Reader alternative when you need more than one URL at a time. Scrape returns markdown, HTML, or JSON, and Crawl and Map cover whole sites from one credit balance. Per [Firecrawl's pricing page](https://www.firecrawl.dev/pricing), a scraped page costs 1 credit, the JSON format adds 4 credits a page, and Interact costs 2 credits per browser minute. The free plan gives 1,000 credits a month at 10 scrape requests a minute, Hobby is $19 a month for 5,000 credits, and Standard is $99 for 100,000. The core is open source under AGPL-3.0.

Who it fits: teams that crawl documentation sites or need screenshots, actions, and JSON from one API. When to stay on Jina: you only fetch single URLs and don't want a monthly plan. Our [Firecrawl alternatives guide](https://parallel.ai/articles/firecrawl-alternatives) compares it with others.

### 3. Cloudflare Browser Run (/markdown)

Cloudflare's headless browser service, renamed from Browser Rendering to Browser Run, has a `/markdown` Quick Action that loads a URL in a real browser and returns markdown. For single-page apps, the [docs](https://developers.cloudflare.com/browser-run/quick-actions/markdown-endpoint) suggest `gotoOptions.waitUntil: "networkidle0"` or `waitForSelector`. Billing is browser time. Per [Cloudflare's pricing page](https://developers.cloudflare.com/browser-run/pricing), Workers Free includes 10 browser minutes a day, and Workers Paid (a $5 monthly minimum) includes 10 hours a month, then $0.09 an hour. [Limits](https://developers.cloudflare.com/browser-run/limits/) are 1 Quick Action request every 10 seconds on Free and 30 a second on Paid. Cloudflare notes that its requests are always identified as a bot.

A related option: sites on Cloudflare that turn on [Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents) return markdown to any client that sends `Accept: text/markdown`, with no API at all.

Who it fits: teams already running Workers that want markdown, screenshots, and Playwright sessions on one bill. When to stay on Jina: you want a hosted endpoint without a Cloudflare account, or you're on the free tier and need more than 6 requests a minute.

### 4. Tavily Extract

Tavily Extract accepts up to 20 URLs per request and returns markdown or plain text. An optional `query` reranks the page into its most relevant chunks, from 1 to 5 per source. Per [Tavily's credits page](https://docs.tavily.com/documentation/api-credits), basic extraction costs 1 credit per 5 successful URLs and advanced extraction, which retrieves more tables and embedded content, costs 2. Credits cost $0.008 pay as you go and $0.0075 to $0.005 on monthly plans, so 1,000 basic extractions cost $1.60 pay as you go or $1.00 on Growth. The free plan gives 1,000 credits a month.

Who it fits: agents that already search with Tavily and want extraction on the same key. When to stay on Jina: you need a headless-browser wait, selector control, or keyless access. See our [Tavily alternatives guide](https://parallel.ai/articles/tavily-alternatives).

### 5. Exa contents

Exa's Contents endpoint returns full page text, highlights, or summaries for URLs or for result IDs from an Exa search, with a `maxAgeHours` setting that controls when it crawls live. Per [Exa's pricing page](https://exa.ai/pricing), contents cost $1 per 1,000 pages per content type, so text and highlights for the same page count as two. The free plan gives $10 of credits a month plus a $10 bonus, with no payment method.

Who it fits: research agents that use Exa search and want page text from the same index. When to stay on Jina: you need JavaScript rendering controls or image captions on pages Exa hasn't indexed. Our [Exa alternatives guide](https://parallel.ai/articles/exa-alternatives) covers its search side.

### 6. Crawl4AI

Crawl4AI is an open-source Python crawler under Apache 2.0, at version 0.9.6 (released November 20, 2026) with about 89,000 GitHub stars when we checked. It renders pages with Playwright, outputs markdown with a filtered "fit markdown" option, and runs your JavaScript or waits for a selector before it extracts. You run the browsers, proxies, and retries yourself. The team also runs Crawl4AI Cloud, with a free plan of 1,000 credits a month at 10 requests a minute and paid plans from $10 a month, per [crawl4ai.com/pricing](https://crawl4ai.com/pricing).

Who it fits: teams that want no per-page fee, full control, or data that stays on their hardware. When to stay on Jina: you don't want to operate browsers. Jina's own Reader service code is also [on GitHub under Apache-2.0](https://github.com/jina-ai/reader) if self-hosting Reader is the goal, though ReaderLM-v2 is licensed CC-BY-NC. See [Crawl4AI vs. Parallel](https://parallel.ai/articles/crawl4ai-vs-parallel).

### 7. Spider

Spider is a crawling and scraping API built on an open-source Rust engine under the MIT license, returning markdown, HTML, text, or JSON. It bills by usage rather than per page: bandwidth from $1 per GB plus $0.0001 per minute a request runs, per [Spider's pricing page](https://spider.cloud/pricing). Its [FAQ](https://spider.cloud/faq/) puts light static pages at about $0.02 to $0.09 per 1,000. New accounts get $0.25 of credits if signup passes Spider's checks.

Who it fits: high-volume crawls where cost per page matters most. When to stay on Jina: you want a price you can estimate from the output alone, or you read single URLs occasionally.

## We tested the switch: r.jina.ai vs. Parallel Extract

We sent two public scraping sandboxes through r.jina.ai (no key) and Parallel Extract on December 18, 2026. Two pages on one day is a spot check, not a benchmark, so treat these as observations.

| Page | r.jina.ai (no key) | Parallel Extract |
| --- | --- | --- |
| [quotes.toscrape.com/js](https://quotes.toscrape.com/js/), quotes rendered by JavaScript | First call returned a cached snapshot with no quotes, flagged with a warning. With `X-No-Cache: true`, 10 quotes in 1.5 s for 251 tokens, with the first quote's author missing | Fast mode: all 10 quotes with authors and tags, in 0.2 s and 6.2 s across two runs |
| [scrapethissite.com Oscar films](https://www.scrapethissite.com/pages/ajax-javascript/), table loads after a year is clicked | The intro paragraph only, in 2.3 s for 62 tokens | Fast mode: the page and year links, no films. Advanced mode: clicked 2015 and returned all 16 films with nominations and awards in 13.6 s |

Three things stood out. Jina's cache can serve a stale render of a JavaScript page, and `X-No-Cache` fixed it. Neither fast reader can see data that loads only after a click, which is the job advanced mode exists for. And Jina was far cheaper on these small pages: 251 tokens costs about $0.0000126, against $0.001 for one Extract fast URL. In both advanced runs, the table's Best Picture column, which the page shows as an icon, came back empty.

## How to switch from r.jina.ai to Parallel Extract

The switch replaces a GET on a prefixed URL with one POST that can carry 20 URLs. Here is the Jina call we ran, asking for JSON:

### Python

```python
import requests

url = "https://quotes.toscrape.com/js/"
resp = requests.get(
    f"https://r.jina.ai/{url}",
    headers={"Accept": "application/json", "X-No-Cache": "true"},
    timeout=60,
)
data = resp.json()["data"]
print(data["title"], resp.headers.get("x-usage-tokens"), "tokens")
print(data["content"][:300])
```

And the Parallel version, with fast mode for the quotes page and advanced mode for the page that needs a click (`pip install parallel-web`, tested with version 1.3.4):

### Python

```python
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"], timeout=600)

# fast mode: the default, for pages that render on load
fast = client.extract(
    urls=["https://quotes.toscrape.com/js/"],
    objective="Every quote on the page with its author",
    advanced_settings={"full_content": True},
)
for result in fast.results:
    print(result.title)
    print(result.full_content[:300])

# advanced mode: for content that appears only after a click
adv = client.extract(
    urls=["https://www.scrapethissite.com/pages/ajax-javascript/"],
    objective="List the 2014 Oscar-winning films with nominations and awards",
    extra_body={"mode": "advanced"},
)
for result in adv.results:
    print(result.url)
    for excerpt in result.excerpts:
        print(excerpt[:800])
print(adv.errors, adv.warnings)
```

Both calls together took about 15 seconds, and the advanced call returned the 2014 table starting with Birdman (9 nominations, 4 awards). Set the client timeout to 10 minutes for advanced mode, as the [modes docs](https://docs.parallel.ai/extract/modes) recommend.

Most Jina headers have a Parallel counterpart, and a few don't:

| Jina Reader | Parallel Extract |
| --- | --- |
| `GET https://r.jina.ai/<url>` | `POST https://api.parallel.ai/v1/extract` with `urls` (up to 20) |
| `Authorization: Bearer <key>` | `x-api-key: <key>` |
| `data.content` in JSON mode | `results[].full_content` with `advanced_settings.full_content: true` |
| `X-Target-Selector`, `X-Remove-Selector` | `objective`, which returns excerpts relevant to it (no CSS selectors) |
| `X-No-Cache`, `X-Cache-Tolerance` | `advanced_settings.fetch_policy.max_age_seconds` (minimum 600) |
| `X-Timeout` | `advanced_settings.fetch_policy.timeout_seconds` |
| `X-Wait-For-Selector`, injected scripts | `mode: "advanced"` with an objective |
| `X-Token-Budget` | `max_chars_total`, or `max_chars_per_result` in `excerpt_settings` |
| `X-With-Generated-Alt` (image captions) | No equivalent |
| `X-Set-Cookie`, `X-Proxy` | No equivalent, and advanced mode doesn't log in |

## When to stay on Jina Reader

Jina Reader remains the better choice in several common cases, and switching costs effort for no gain if none of the reasons above apply to you.

- **Your pages are short.** At $0.05 per million tokens, Jina beats a flat $1 per 1,000 URLs on any page under about 20,000 output tokens.
- **You want zero setup.** The URL prefix works in a browser address bar, with no account.
- **You need its controls.** CSS selectors, image captions, cookie forwarding, a proxy, a locale, OCR with `jina-ocr-v1`, and EU residency on `eu.r.jina.ai` don't all exist elsewhere in one place.
- **You also use Jina embeddings or reranking.** One key and one token balance cover them all.

## How to choose

- **You read known URLs inside an agent and want a predictable price per page:** Parallel Extract in fast mode.
- **The data appears after a click, a tab, a form, or pagination:** Parallel Extract in advanced mode, or your own script on Jina, Cloudflare, or Crawl4AI.
- **You need every page on a site:** Firecrawl, Crawl4AI, or Spider.
- **You already run on Cloudflare Workers:** Browser Run's `/markdown`.
- **You search with Tavily or Exa:** their own extract and contents endpoints.
- **Data must stay on your hardware:** Crawl4AI, or Jina's open-source Reader.

For a broader list that includes unblockers and structured-data tools, see [the best web extraction APIs for LLMs](https://parallel.ai/articles/best-web-extraction-apis), and for the narrower job of converting one page, our [URL to markdown API guide](https://parallel.ai/articles/url-to-markdown-api).

## Frequently asked questions

**What is the best Jina Reader alternative?**

It depends on the job. For agents reading known URLs at a flat price, Parallel Extract costs $1 per 1,000 URLs in fast mode and $5 in advanced mode, which also clicks through pages. Firecrawl suits whole-site crawls, Crawl4AI suits self-hosting under Apache 2.0, and Jina Reader itself stays inexpensive for short pages at $0.05 per million output tokens (checked December 18, 2026).

**Is Jina Reader still free?**

Yes, for basic use. Prepending https://r.jina.ai/ to a URL works with no key at 20 requests a minute and uses no tokens. Each new API key also includes 10 million tokens at 500 requests a minute, but Jina's price table labels those free tokens non-commercial (CC-BY-NC), so commercial use starts with the $50 package of 1 billion tokens.

**How much does the Jina Reader API cost?**

Jina Reader bills by the tokens in each response. Per Jina's price table on December 18, 2026, 1 billion tokens cost $50 ($0.050 per million) and 11 billion cost $500 ($0.045 per million), with the larger package raising Reader to 5,000 requests a minute. A 5,000-token page costs about $0.25 per 1,000 pages. The s.jina.ai search endpoint charges at least 10,000 tokens per request.

**Did Elastic acquire Jina AI?**

Yes. Elastic completed its acquisition of Jina AI on October 9, 2025. The hosted Reader, Embeddings, and Reranker APIs still run on Jina API keys at jina.ai. Since August 10, 2026, Elastic has sold the commercial license for Jina's models as its own SKU, and contracts, purchase orders, and on-premises deployments go through Elastic Sales.

**Is there an r.jina.ai alternative that works without an API key?**

Yes, a few. The hosted Parallel Search MCP at https://search.parallel.ai/mcp gives agents a web_fetch tool with no account or key. Sites on Cloudflare with Markdown for Agents turned on return markdown to any request that sends Accept: text/markdown. Crawl4AI and Jina's own Reader code run on your hardware with no external key at all.

**Is there an open-source Jina Reader alternative?**

Yes. Crawl4AI is an Apache 2.0 Python crawler that renders pages with Playwright and outputs markdown, and Firecrawl's core is open source under AGPL-3.0. Jina's own Reader service code is on GitHub under Apache-2.0, but the models Reader can call, such as ReaderLM-v2, are CC-BY-NC, so commercial use of those models needs a license from Elastic.

**Related reading:** [Jina AI Reader vs. Parallel](https://parallel.ai/articles/jina-ai-reader-vs-parallel) / [The best Firecrawl alternatives in 2026](https://parallel.ai/articles/firecrawl-alternatives) / [The best web extraction APIs for LLMs](https://parallel.ai/articles/best-web-extraction-apis) / [URL to markdown API](https://parallel.ai/articles/url-to-markdown-api)
