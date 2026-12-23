# Firecrawl pricing explained: plans, credits, and cost per 1,000 pages (2026)

Firecrawl sells monthly credit plans, and every endpoint draws on the same balance at a different rate. This guide lists each plan and credit cost as published on December 18, 2026, then works out what five common workloads cost per month.

## The short answer

Firecrawl pricing starts with a free plan of 1,000 credits a month, then four paid plans: Hobby at $19 a month for 5,000 credits, Standard at $99 for 100,000, Growth at $399 for 500,000, and Scale at $749 for 1,000,000. One plain page scrape costs 1 credit, a search costs 2 credits per 10 results, and JSON extraction adds 4 credits per page. That works out to $0.75 to $3.80 per 1,000 plain pages on monthly billing, or $0.60 to $3.17 billed yearly. All figures come from [Firecrawl's pricing page](https://www.firecrawl.dev/pricing) and [billing docs](https://docs.firecrawl.dev/billing), checked December 18, 2026.

Parallel makes one of the tools in the price comparison near the end of this article.

## Firecrawl pricing by plan

Firecrawl has one free plan, four self-serve paid plans, and a custom Enterprise tier, each defined by a monthly credit allotment and a concurrency limit. Firecrawl's pricing page states the current prices took effect on September 4, 2026.

| Plan | Monthly billing | Yearly billing | Credits per month | Concurrent browsers | Pay-as-you-go top-up |
| --- | --- | --- | --- | --- | --- |
| Free | $0, no card | n/a | 1,000 | 2 | Not available |
| Hobby | $19 | $190 a year (about $16 a month) | 5,000 | 5 | 1,000 credits per $5 |
| Standard | $99 | $990 a year (about $83 a month) | 100,000 | 25 | 2,000 credits per $5 |
| Growth | $399 | $3,990 a year (about $333 a month) | 500,000 | 50 | 2,500 credits per $5 |
| Scale | $749 | $7,190 a year (about $599 a month) | 1,000,000 | 100 | 5,000 credits per $5 |
| Enterprise | Custom | Custom | Custom | Custom | Custom |

Source: [firecrawl.dev/pricing](https://www.firecrawl.dev/pricing), checked December 18, 2026. Prices in USD before tax.

Yearly billing saves 16.7% on Hobby, Standard, and Growth and 20% on Scale. Enterprise adds an SLA, SSO, zero data retention, and bulk discounts. Firecrawl is also sold through AWS Marketplace and Google Cloud Marketplace, where charges land on your cloud bill and a Google Cloud private offer can draw down an existing Google Cloud spend commitment.

### Cost per 1,000 pages and searches by plan

The effective price of a credit falls as plans get larger, so the same workload costs very different amounts per unit depending on the plan you buy.

| Plan | Per 1,000 plain pages (monthly) | Per 1,000 plain pages (yearly) | Per 1,000 pages via top-up | Per 1,000 searches, 10 results (monthly) | Per 1,000 JSON pages (monthly) |
| --- | --- | --- | --- | --- | --- |
| Hobby | $3.80 | $3.17 | $5.00 | $7.60 | $19.00 |
| Standard | $0.99 | $0.83 | $2.50 | $1.98 | $4.95 |
| Growth | $0.80 | $0.67 | $2.00 | $1.60 | $3.99 |
| Scale | $0.75 | $0.60 | $1.00 | $1.50 | $3.75 |

These figures assume you use the whole monthly allotment.

## How Firecrawl credits work

Every Firecrawl endpoint draws on one shared credit balance, so a search, a scraped page, and a browser minute all come out of the same monthly allotment. Searches and scraped pages are alternatives, not separate allowances: the 100,000 credits on Standard cover 100,000 plain pages or 50,000 searches, or any mix of the two.

### Firecrawl API pricing per endpoint

| Endpoint or option | Credit cost | Notes |
| --- | --- | --- |
| Scrape | 1 credit per page | Markdown, HTML, links, and similar basic formats |
| Crawl | 1 credit per page | Same per-page option costs as Scrape |
| Map | 1 credit per call | Returns a site's URLs without their content |
| Search | 2 credits per 10 results | Rounded up, so 11 results cost 4 credits. Scraping results adds the Scrape cost per page |
| PDF parsing | +1 credit per PDF page | Applies on Scrape and Crawl |
| JSON, question, highlights formats | +4 credits per page | LLM-based formats, so a JSON page costs 5 credits |
| Prompt injection check, PII redaction, audio, video | +4 credits per page each | Opt-in options that stack |
| Zero data retention | +1 credit per page | Per-team feature |
| Enhanced proxy | +0 | Billed at the base 1 credit, including automatic escalation |
| Interact (browser sandbox) | 2 credits per browser minute, 7 with a prompt | One-minute minimum, prorated by the second |
| Monitor | 1 credit per page per check | 7 credits per page on the deterministic-extraction engine |
| Agent (preview) | 5 free runs a day, then dynamic | `maxCredits` defaults to 2,500 per run |
| LinkedIn, Instagram, TikTok, X URLs | 1 to 40 credits | Served by third-party data providers at their rates. X posts and profiles cost 5 credits |

Sources: [Firecrawl billing docs](https://docs.firecrawl.dev/billing), [Interact docs](https://docs.firecrawl.dev/features/interact), [Agent docs](https://docs.firecrawl.dev/features/agent), [Enhanced Mode docs](https://docs.firecrawl.dev/features/enhanced-mode), checked December 18, 2026.

Options stack per page: JSON format plus zero data retention costs 6 credits, and JSON plus PII redaction costs 9. The same modifiers apply on Crawl and on Search with `scrapeOptions`.

Firecrawl's docs say most Agent runs consume "a few hundred credits." The legacy `/extract` endpoint, which billed 1 credit per 15 tokens, was removed for free plans on December 10, 2026 and shut down permanently on December 17, 2026, according to Firecrawl's [migration guide](https://docs.firecrawl.dev/migrating-from-extract). Firecrawl points users to the JSON format and Agent instead.

### When Firecrawl charges for a failed request

Firecrawl charges when it returns a document, whatever HTTP status the target site sent. A page that comes back as a 403 or 404 still costs 1 credit, and a scrape that returns nothing costs 0. Interact sessions bill per minute whatever the outcome, and a prompt injection check that has run bills 5 credits even if the scrape fails.

## Is Firecrawl free?

Yes, Firecrawl is free for up to 1,000 credits a month with no credit card, which covers about 1,000 plain pages or 500 searches. The Firecrawl free tier includes every core endpoint (scrape, crawl, map, search, agent, batch scrape, interact, and monitor) at the same credit costs as paid plans.

The free plan has the lowest limits: 2 concurrent browsers, 10 requests per minute on `/scrape`, `/map`, and `/search`, and 2 per minute on `/crawl`, `/agent`, and `/interact`. Free credits reset monthly and don't roll over. Pay-as-you-go isn't available on Free, so requests return HTTP 402 once the 1,000 credits run out until the next cycle.

A keyless tier for Search, Scrape, and Parse is capped per IP address per day. Qualifying startups can apply for up to $30,000 in credits through a [startup program](https://www.firecrawl.dev/changelog) announced November 30, 2026. For a side-by-side of free tiers across vendors, see [the best free web scraping APIs](https://parallel.ai/articles/best-free-web-scraping-api).

## Billing details: yearly plans, top-ups, rollover, and expiry

Plan credits reset every month on every plan, including yearly plans, which bill once a year but refill credits on a virtual monthly renewal date. The billing rules that change the real bill are these:

- **Rollover:** Hobby, Standard, and Growth credits don't roll over. The billing docs say annual Scale plans roll unused plan credits over one month and annual Enterprise plans two months. The pricing page lists Scale rollover as one month without naming the billing period.
- **Pay-as-you-go:** On paid plans, Firecrawl adds credits in $5 increments when the balance hits zero, up to a monthly limit you set. A blank limit means no cap, and a limit of 0 turns top-ups off.
- **Purchased credit expiry:** Credits you buy stay on the account until used, but expire at the end of the billing period if you cancel the subscription.
- **Upgrades and downgrades:** Upgrades take effect immediately at the full new price with no proration, and the billing cycle resets. Downgrades wait for the next renewal, with no refund for unused time.
- **Per-key spend limits:** Any API key can carry a credit cap per day, week, or month.

## Firecrawl rate limits and concurrency by plan

Firecrawl rate limits rise with the plan, but concurrent browsers are usually the real bottleneck, because jobs past the limit wait in a queue.

| Plan | Concurrent browsers | /scrape, /map, /search per minute | /crawl and /agent per minute | /interact per minute | Max queued jobs |
| --- | --- | --- | --- | --- | --- |
| Free | 2 | 10 | 2 | 2 | 50,000 |
| Hobby | 5 | 100 | 20 | 20 | 50,000 |
| Standard | 25 | 500 | 100 | 100 | 50,000 |
| Growth | 50 | 5,000 | 1,000 | 1,000 | 100,000 |
| Scale | 100 | 10,000 | 2,000 | 1,500 | 200,000+ |

Source: [Firecrawl rate limits docs](https://docs.firecrawl.dev/rate-limits) and pricing page, checked December 18, 2026. Limits are per team, shared by all its API keys. Batch scrape shares the crawl limit.

## What Firecrawl costs for five common workloads

The cheapest Firecrawl plan for a workload is often a smaller plan plus pay-as-you-go top-ups, so the table below compares both routes at monthly list prices.

| Workload | Credits used | Cheapest Firecrawl option | Monthly cost | Effective cost per 1,000 units |
| --- | --- | --- | --- | --- |
| 10,000 pages scraped a month | 10,000 | Hobby plus 5 top-ups of $5 | $44 | $4.40 per 1,000 pages |
| 100,000 pages scraped a month | 100,000 | Standard | $99 ($83 yearly) | $0.99 per 1,000 pages |
| 1,000 searches plus 5 pages scraped from each | 7,000 | Hobby plus 2 top-ups | $29 | $29 per 1,000 searches with pages |
| One crawl of a 2,000-page docs site (map plus crawl) | 2,001 | Hobby | $19 | $9.50 per 1,000 pages, with 2,999 credits left over |
| JSON extraction on 5,000 pages | 25,000 | Standard | $99 ($83 yearly) | $19.80 per 1,000 pages, with 75,000 credits left over |

Calculated from Firecrawl list prices and credit costs checked December 18, 2026, using the script below.

Hobby plus top-ups beats Standard until about 20,000 pages a month, after which Standard wins. The search row assumes 5 results per search (2 credits, since results round up to the next 10) plus 5 scraped pages. Recrawling the docs site weekly comes to about 8,700 credits, or $39 a month on Hobby with top-ups. On Hobby with top-ups, the JSON workload would cost $119 instead of $99.

This Python script reproduces the table and works for your own numbers. It only does arithmetic and calls no API.

### Python

```python
import math

# Firecrawl list prices, monthly billing, checked December 18, 2026.
# (name, USD per month, credits per month, credits per $5 pay-as-you-go increment)
PLANS = [
    ("Hobby", 19, 5_000, 1_000),
    ("Standard", 99, 100_000, 2_000),
    ("Growth", 399, 500_000, 2_500),
    ("Scale", 749, 1_000_000, 5_000),
]

def credits_needed(pages=0, json_pages=0, search_results=0, crawl_pages=0, map_calls=0):
    return (
        pages                                 # scrape: 1 credit per page
        + crawl_pages                         # crawl: 1 credit per page
        + map_calls                           # map: 1 credit per call
        + 4 * json_pages                      # JSON format: +4 credits per page
        + 2 * math.ceil(search_results / 10)  # search: 2 credits per 10 results
    )

def cheapest_plan(credits):
    if credits <= 1_000:
        return ("Free", 0)
    options = []
    for name, price, included, per_increment in PLANS:
        extra = max(0, credits - included)
        increments = math.ceil(extra / per_increment)
        options.append((name, price + 5 * increments))
    return min(options, key=lambda o: o[1])

workloads = {
    "10,000 pages scraped": credits_needed(pages=10_000),
    "100,000 pages scraped": credits_needed(pages=100_000),
    "1,000 searches + 5 pages each": 1_000 * credits_needed(search_results=5, pages=5),
    "2,000-page docs crawl (map + crawl)": credits_needed(crawl_pages=2_000, map_calls=1),
    "JSON extraction on 5,000 pages": credits_needed(pages=5_000, json_pages=5_000),
}
for label, credits in workloads.items():
    plan, usd = cheapest_plan(credits)
    print(f"{label}: {credits:,} credits -> {plan} at ${usd}/month")
```

Running it prints `10,000 pages scraped: 10,000 credits -> Hobby at $44/month` and the four other rows from the table.

## Self-hosting Firecrawl: what it costs instead

Self-hosting Firecrawl costs no license fee, because the core is open source under AGPL-3.0, but you pay for servers, proxies, any LLM calls, and the engineering time to run it. The [self-hosting guide](https://docs.firecrawl.dev/contributing/self-host) runs the API with Docker Compose alongside Redis, PostgreSQL, RabbitMQ, and a Playwright service, and Kubernetes manifests and a Helm chart cover larger deployments.

The self-hosted stack covers scrape, crawl, map, and search routes. Several Cloud features are not included, according to Firecrawl's docs:

- **Anti-bot handling:** Fire-engine, Firecrawl's advanced anti-bot service, is not included and has to be run and configured separately. Screenshots and page actions also depend on it.
- **LLM formats:** JSON and other LLM-based formats need an OpenAI-compatible provider or Ollama that you connect and pay for.
- **Cloud-only products:** Agent, Interact, Alexandria data providers, and some specialized formats stay on Firecrawl Cloud.

AGPL-3.0 carries source-sharing terms for modified versions offered over a network, so check those with your legal team before building a hosted product on a modified fork. This isn't legal advice. For a broader look at the run-it-yourself route, see [Crawl4AI vs. Parallel](https://parallel.ai/articles/crawl4ai-vs-parallel).

## How Firecrawl compares on price

Firecrawl is one of the cheaper options per page at volume, and it is the only tool below that bundles crawl, map, search, and a browser sandbox under one balance. Parallel makes one of the tools in this comparison.

| Tool | Billing model | Cost per 1,000 plain pages | Free allowance | What you get back |
| --- | --- | --- | --- | --- |
| Firecrawl Scrape | Monthly credit plan | $0.60 to $3.80 by plan and billing period | 1,000 credits a month | Markdown, HTML, links, screenshots, JSON |
| [Parallel Extract](https://parallel.ai/products/extract) | Per request, no plan | $1 fast mode, $5 advanced mode | $5 a month with a card, up to $80 at signup | Objective-focused excerpts or full markdown |
| [Jina Reader](https://jina.ai/reader/) | Prepaid tokens | About $0.10 at 2,000 output tokens a page | 10M tokens per new key, non-commercial use | Markdown |
| [Tavily Extract](https://docs.tavily.com/documentation/api-credits) | Credits | $1.60 basic, $3.20 advanced (pay-as-you-go) | 1,000 credits a month | Page content as text |
| [ScrapingBee](https://www.scrapingbee.com/pricing/) | Monthly credit plan | About $0.50 to $1.27 with JavaScript rendering | 1,000 trial credits | HTML by default |

Prices checked December 18, 2026 on each vendor's pricing page or docs. Jina sells [1 billion tokens for $50](https://jina.ai/api-dashboard/pricing) and bills Reader by output tokens, so cost scales with page length. Tavily Extract costs 1 credit per 5 URLs (basic) or 2 per 5 (advanced) at $0.008 a credit. ScrapingBee's range covers its $19 plan (75,000 credits) and $99 plan (1,000,000 credits) at 5 credits per JavaScript-rendered request, and premium or stealth proxies cost 25 to 75 credits.

Where Firecrawl is cheaper: at 100,000 pages a month or more, Firecrawl Standard, Growth, or Scale on yearly billing ($0.60 to $0.83 per 1,000) undercuts Parallel's $1 fast mode, and Firecrawl's search on Standard ($1.98 per 1,000) is cheaper than Parallel's $5 basic and advanced search modes. Jina Reader is the cheapest of the group for plain markdown from known URLs.

Where Parallel is cheaper: low and uneven volumes, since there is no plan to buy and no allowance to expire. The 10,000-page workload costs $10 on Parallel Extract fast mode against $44 on Firecrawl, and the 1,000 searches with 5 pages each comes to $6 ($1 for fast search plus $5 for 5,000 URLs on Extract) against $29. Parallel's advanced mode ($5 per 1,000 URLs) handles pages that need clicks, tabs, or forms to reveal content, which Firecrawl covers with Interact at 2 to 7 credits per browser minute.

Parallel doesn't fit every workload in this article. Extract doesn't crawl or map sites, so the docs-site crawl needs a URL list from a sitemap first, and Extract doesn't return schema-shaped JSON. For the JSON workload, Parallel's Task API starts at $5 per 1,000 runs ($25 for 5,000 pages) against $99 for Firecrawl Standard, though teams already on Standard pay only about $4.95 per 1,000 extra JSON pages. The [Firecrawl vs. Parallel compare page](https://parallel.ai/compare/firecrawl-vs-parallel) covers accuracy and features, and [Firecrawl vs. Parallel](https://parallel.ai/articles/firecrawl-vs-parallel) explains which jobs suit a scraping platform and which suit a search API.

## Frequently asked questions

**How much does Firecrawl cost per month?**

Firecrawl costs $0 on the free plan (1,000 credits), $19 on Hobby (5,000 credits), $99 on Standard (100,000), $399 on Growth (500,000), and $749 on Scale (1,000,000), billed monthly. Yearly billing works out to about $16, $83, $333, and $599 a month. Enterprise pricing is custom. Figures are from firecrawl.dev/pricing, checked December 18, 2026.

**How many credits does a Firecrawl scrape use?**

A basic Firecrawl scrape uses 1 credit per page. JSON, question, and highlights formats add 4 credits, PDF parsing adds 1 credit per PDF page, and zero data retention adds 1 credit. Enhanced proxies cost nothing extra as of December 2026. Options stack, so a JSON scrape with PII redaction costs 9 credits per page.

**Is Firecrawl free?**

Firecrawl is free for 1,000 credits a month with no credit card, which covers about 1,000 plain pages or 500 searches. The free tier includes every core endpoint but caps scraping at 10 requests per minute and 2 concurrent browsers. Requests return HTTP 402 when the credits run out, because pay-as-you-go top-ups need a paid plan.

**Do Firecrawl credits roll over?**

Firecrawl plan credits don't roll over on Free, Hobby, Standard, or Growth, and reset every month. Firecrawl's billing docs say annual Scale plans roll unused credits over one month and annual Enterprise plans two months. Credits bought through pay-as-you-go or manual top-ups stay on the account until used, unless you cancel the subscription.

**What happened to the Firecrawl /extract endpoint?**

Firecrawl deprecated `/extract`, removed it for free plans on December 10, 2026, and shut it down permanently on December 17, 2026, after which calls return HTTP 410. It billed 1 credit per 15 tokens. Firecrawl's migration guide points users to the JSON format on Scrape (5 credits per page) or to the Agent endpoint.

**Is self-hosting Firecrawl cheaper than the cloud plans?**

Self-hosting Firecrawl has no license fee under AGPL-3.0, but you pay for servers, proxies, any LLM provider for JSON formats, and the time to operate Redis, PostgreSQL, RabbitMQ, and Playwright. The self-hosted stack excludes Fire-engine anti-bot handling, Agent, and Interact. It tends to pay off for teams with existing infrastructure and simple target sites.

**Related reading:** [The best Firecrawl alternatives in 2026](https://parallel.ai/articles/firecrawl-alternatives) / [How to switch from Firecrawl to Parallel Search API](https://parallel.ai/articles/firecrawl-to-parallel-search-api) / [Jina AI Reader vs. Parallel](https://parallel.ai/articles/jina-ai-reader-vs-parallel) / [ScrapingBee vs. Parallel](https://parallel.ai/articles/scrapingbee-vs-parallel)
