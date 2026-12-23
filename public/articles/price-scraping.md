# Price scraping in 2026: how to track competitor prices with AI agents

Price scraping is easy until the price sits behind a Monthly/Annual toggle, a currency selector, or a variant picker. This guide compares the four ways to build a price scraper, tests AI extraction on a real pricing page with a billing toggle, and shows how to keep a price history and get alerts when a competitor changes its prices.

## The short answer

Price scraping is the automated collection of prices from public web pages, usually competitor product pages or SaaS pricing pages, so you can track them over time. A price scraper reads the page, finds the price and its context (plan, billing period, currency, variant, stock), and stores the result with a timestamp. For a handful of stable pages, CSS selectors or a headless browser work fine. For millions of marketplace SKUs, a dedicated e-commerce scraping API or price-intelligence tool is the better fit. For pricing pages where the number you need only appears after a click, such as a Monthly/Annual toggle, an extraction API that can operate the page, like Parallel Extract in advanced mode, returns both prices from one request.

## What a price scraper has to handle

A price scraper has to capture the price together with the conditions that produce it, because the same plan or product can show several different numbers. The conditions differ between the two kinds of pages people scrape most.

| Page type | Where the price hides | What to record with it |
| --- | --- | --- |
| SaaS pricing page | Monthly/Annual toggle, currency or region selector, seat slider, usage calculator, "Contact sales" tier | Plan, billing period, currency, per-seat or flat, tax note |
| E-commerce product page | Size and color variants, sale vs. list price, member prices, delivery location, stock status | SKU or variant, current price, "was" price, currency, availability, seller |

SaaS pricing pages often render one billing period by default and swap the numbers in the browser when a visitor clicks the toggle, so the downloaded HTML holds only half of the prices. E-commerce pages are harder at volume, with thousands of variants and offers that change with the delivery address.

## Four ways to scrape prices

There are four practical approaches to price scraping, and most teams end up combining two of them.

### 1. HTML selectors and structured data

Selector-based scraping downloads the page and reads the price from a fixed CSS selector or XPath. It is free, fast, and precise until the site changes its markup. Before writing selectors, check whether the page already publishes prices as schema.org `Offer` data in a JSON-LD block. Linear's pricing page does, for example, with `"price":10` and `"unitText":"per user per month, billed yearly"` for its Basic plan (checked December 18, 2026). Structured data like that is more stable than visible markup, though it usually covers only the default view.

### 2. Headless browsers

A headless browser such as Playwright or Puppeteer loads the page the way a visitor's browser does, runs its JavaScript, and lets your code click toggles and pick variants before reading the price. This script, tested against the public practice site books.toscrape.com, reads a product's price and stock:

### Python

```python
from playwright.sync_api import sync_playwright

URL = "https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html"

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto(URL)
    title = page.locator("div.product_main h1").inner_text()
    price = page.locator("div.product_main p.price_color").inner_text()
    stock = page.locator("div.product_main p.availability").inner_text().strip()
    print({"title": title, "price": price, "availability": stock})
    browser.close()
```

Output: `{'title': 'A Light in the Attic', 'price': '£51.77', 'availability': 'In stock (22 available)'}`. The cost is maintenance: every competitor needs its own selectors and click sequence, and every redesign breaks them.

### 3. E-commerce scraping APIs and price-intelligence tools

Scraping APIs handle proxies, rendering, and unblocking, and several offer dedicated endpoints for marketplaces like Amazon that return parsed product JSON. Price-intelligence SaaS goes a step further and adds product matching, dashboards, and repricing. Prices below come from each vendor's pricing page, checked December 18, 2026. Parallel makes one of the tools in this comparison.

| Tool | What you get | Listed price |
| --- | --- | --- |
| [Bright Data Web Scraper API](https://brightdata.com/pricing/web-scraper) | Parsed records from prebuilt scrapers, proxies and unblocking included | $1.50 per 1,000 records pay as you go. Scale plan $499/month with 384,000 records, then $1.30 per 1,000. 5,000 free records a month |
| [Oxylabs Web API /scrape](https://oxylabs.io/products/scraper-api/web/pricing) | Raw or parsed results, Amazon and Google targets | Amazon (no JS) from $0.50 per 1,000 results on the $15/month Starter plan, down to $0.25 at 10M+ results. Other targets from $1.00 per 1,000 |
| [Zyte API](https://www.zyte.com/pricing/) | Unblocked HTTP or browser-rendered responses | $0.13 to $1.27 per 1,000 HTTP responses and $1.01 to $16.08 per 1,000 browser-rendered responses, pay as you go, depending on site difficulty |
| [ScraperAPI](https://www.scraperapi.com/pricing/) | Proxy rotation, rendering, credits per request | Hobby $49/month for 100,000 credits. A standard page costs 1 credit and Amazon costs 5, which works out to about $0.49 per 1,000 standard pages or $2.45 per 1,000 Amazon pages |
| [Apify Amazon Product Scraper](https://apify.com/junglee/amazon-crawler) | A prebuilt actor with price, list price, stock, and optional variant prices | From $3.00 per 1,000 results, plus an [Apify plan](https://apify.com/pricing) from $0 to $999/month |
| [Prisync](https://prisync.com/pricing/) | Competitor price tracking dashboard, product matching, dynamic pricing | From $99/month for up to 100 products on the URL-based plan. API access adds 20% |
| [Price2Spy](https://www.price2spy.com/pricing.html) | Monitoring, MAP checks, repricing | Quoted by calculator. Starter covers 500 to 2,000 URLs with one price check a day |
| [Parallel Extract](https://docs.parallel.ai/getting-started/pricing) | Page content and objective-focused excerpts, no selectors | $1 per 1,000 URLs in fast mode, $5 per 1,000 URLs in advanced mode |

The units differ (records, results, credits, products), so compare on your own volume and check frequency rather than on headline rates.

### 4. AI extraction

AI extraction replaces per-site selectors with a plain-language objective, such as "the monthly and annual price for every plan". The extractor finds the relevant part of any page, so a redesign doesn't break the scraper. The trade-off is cost per page and the need to validate numbers before acting on them. [Parallel Extract](https://parallel.ai/products/extract) works this way, and our comparison of [AI web scrapers and extraction APIs](https://parallel.ai/articles/best-web-extraction-apis) covers the other options.

## How to scrape pricing pages with a Monthly/Annual toggle

To scrape a pricing page with a Monthly/Annual toggle, you need a tool that clicks the toggle and reads the page again, because the HTML a server sends usually holds only the default billing period. We tested this on Notion's public pricing page, which has a "Pay monthly / Pay yearly" switch and allows crawling of /pricing in its robots.txt (checked December 18, 2026).

Parallel Extract's default fast mode reads the page as it loads. It returned "Pay monthly", "Pay yearly", and "Save up to 20% with yearly" as text, then a single set of prices: Plus at $10 per seat per month and Business at $20. Nothing in the output says which billing period those numbers belong to, which is the most common way price scrapers go wrong on SaaS pages.

[Advanced mode](https://docs.parallel.ai/extract/modes) runs a headless browser that clicks tabs and toggles until it reaches the content the objective describes. This is the request we ran:

### Python

```python
import os
import requests

resp = requests.post(
    "https://api.parallel.ai/v1/extract",
    headers={"x-api-key": os.environ["PARALLEL_API_KEY"]},
    json={
        "urls": ["https://www.notion.com/pricing"],
        "objective": (
            "For every plan, the price per seat per month when billed monthly "
            "and when billed yearly. Switch the billing toggle to see both. "
            "Include the currency and which plans are contact sales only."
        ),
        "mode": "advanced",
        "advanced_settings": {"fetch_policy": {"max_age_seconds": 600}},
    },
    timeout=300,
)
resp.raise_for_status()
data = resp.json()
for result in data["results"]:
    print(result["url"])
    for excerpt in result["excerpts"]:
        print(excerpt)
print("errors:", data["errors"], "warnings:", data.get("warnings"))
```

The request took 37 seconds. The excerpts contain both states of the page and a note of the click advanced mode made. Trimmed output:

### Output

```text
https://www.notion.com/pricing
Select payment mode:
Pay monthly
Pay yearly
Save up to 20% with yearly
Price in USD
### Plus
$10 per seat / month
### Business Recommended
$20 per seat / month
### Enterprise
Custom pricing
[Contact Sales](https://www.notion.com/contact-sales)
...
Values read from the page:
click_monthly:
clicked:Pay monthly
...
Plans and features
Free $0 per seat/month
Plus $12 per seat/month
Business $24 per seat/month
Enterprise Custom pricing
errors: [] warnings: None
```

So the yearly prices are $10 (Plus) and $20 (Business), and the monthly prices are $12 and $24, with Enterprise as contact sales. Notion's "Save up to 20%" claim checks out against those numbers. Three practical notes from the test:

- **Advanced mode can't reveal a price the page doesn't offer.** On Linear's pricing page, each plan card has a "Billed yearly" switch, but the switch is marked read-only in the page's HTML. Two advanced-mode runs returned only the yearly prices ($10 and $16 per user per month), which matches what a visitor sees. Neither mode invented a monthly price.
- **Set a freshness policy for prices.** Extract can serve indexed copies of a page. `fetch_policy.max_age_seconds` (minimum 600) forces a live fetch when the cached copy is older than that, which matters when the page you are watching is the thing that changes. During our research, a cached copy of one vendor's pricing page showed different plan prices from the live page.
- **Know the limits.** Advanced mode costs $5 per 1,000 URLs, typically takes 20 seconds to 2 minutes per URL, and allows 120 requests per minute. It doesn't log in, solve CAPTCHAs, or bypass paywalls, and it isn't available on the EU endpoint. Details are in the [launch post](https://parallel.ai/blog/introducing-advanced-mode-for-parallel-extract) (pricing checked December 18, 2026).

## How do I turn scraped pages into price records?

Extract returns page text, not schema-shaped JSON, so you need a parsing step before prices go into a database. You have three options:

- **Regex for currency amounts.** Cheap and good enough for change detection, as in the scheduled job below.
- **Your own LLM call.** Pass the excerpts and a JSON schema to the model you already use.
- **Parallel's Task API.** Send the page URL, a question, and an output schema, and get JSON back with citations. Pricing starts at $5 per 1,000 runs ([pricing](https://docs.parallel.ai/getting-started/pricing), checked December 18, 2026).

We ran a Task API `base` run asking for Notion's plan prices, restricted to notion.com with a source policy:

### Python

```python
import os, json, requests

API = "https://api.parallel.ai/v1"
HEADERS = {"x-api-key": os.environ["PARALLEL_API_KEY"]}
price = {"type": "number", "description": "USD per seat per month"}
schema = {"type": "object", "properties": {"plans": {"type": "array", "items": {
    "type": "object", "properties": {
        "plan": {"type": "string"},
        "monthly_billing_price": price,
        "annual_billing_price": price,
        "contact_sales_only": {"type": "boolean"}}}}}}

run = requests.post(f"{API}/tasks/runs", headers=HEADERS, json={
    "input": "Current Notion plan prices from https://www.notion.com/pricing, "
             "billed monthly and billed yearly.",
    "processor": "base",
    "source_policy": {"include_domains": ["notion.com"]},
    "task_spec": {"output_schema": {"type": "json", "json_schema": schema}},
}).json()

result = requests.get(f"{API}/tasks/runs/{run['run_id']}/result",
                      headers=HEADERS, params={"timeout": 600}, timeout=700).json()
print(run["run_id"], json.dumps(result["output"]["content"], indent=2))
```

It returned Plus at 12.0 monthly and 10.0 annual, Business at 24.0 and 20.0, and Enterprise with `contact_sales_only: true`. It also returned 0.0 for Enterprise's prices, and its cited reasoning explained that the schema required a number. Treat the contact-sales flag as the source of truth and never read a 0 as a free plan without checking it.

## Competitor price monitoring: scheduled jobs and alerts

Competitor price monitoring means rechecking the same pages on a schedule, storing every reading, and alerting only on real changes. There are two ways to build that with Parallel.

### Option 1: a scheduled Extract job with history

This script runs from cron or any scheduler. It calls Extract in advanced mode, pulls currency amounts out of the excerpts, stores each reading in SQLite, and prints an alert when the set of prices on a page differs from the last reading:

### Python

```python
import os, re, json, sqlite3, datetime, requests

URLS = ["https://www.notion.com/pricing"]
OBJECTIVE = (
    "Price per seat per month for every plan, billed monthly and billed yearly. "
    "Switch the billing toggle to see both."
)
PRICE = re.compile(r"[$€£]\s?\d[\d,]*(?:\.\d{2})?")

db = sqlite3.connect("prices.db")
db.execute("""CREATE TABLE IF NOT EXISTS snapshots (
    url TEXT, checked_at TEXT, prices TEXT, excerpts TEXT)""")

resp = requests.post(
    "https://api.parallel.ai/v1/extract",
    headers={"x-api-key": os.environ["PARALLEL_API_KEY"]},
    json={"urls": URLS, "objective": OBJECTIVE, "mode": "advanced",
          "advanced_settings": {"fetch_policy": {"max_age_seconds": 600}}},
    timeout=300,
)
resp.raise_for_status()
now = datetime.datetime.now(datetime.timezone.utc).isoformat()

for r in resp.json()["results"]:
    text = "\n".join(r["excerpts"])
    prices = sorted(set(p.replace(" ", "") for p in PRICE.findall(text)))
    last = db.execute(
        "SELECT prices FROM snapshots WHERE url=? ORDER BY checked_at DESC LIMIT 1",
        (r["url"],)).fetchone()
    db.execute("INSERT INTO snapshots VALUES (?,?,?,?)",
               (r["url"], now, json.dumps(prices), text))
    if last and json.loads(last[0]) != prices:
        print(f"CHANGED {r['url']}: {json.loads(last[0])} -> {prices}")
    else:
        print(f"{r['url']}: {prices}")
db.commit()
```

Two consecutive runs on December 18, 2026 both printed `['$0', '$10', '$12', '$20', '$24']` and raised no false alert. The job compares the set of amounts rather than a hash of the text, because excerpt wording can vary between runs while prices stay the same. Up to 20 URLs fit in one request. At $5 per 1,000 URLs, checking 50 competitor pricing pages once a day costs about $7.50 a month.

### Option 2: a Parallel Monitor snapshot

The [Monitor API](https://parallel.ai/products/monitor) replaces the cron job and the diff logic. A snapshot monitor re-runs a completed Task API run on a schedule, compares the new output with the previous one field by field, and sends a webhook only when something material changed. The event includes `changed_output` with citations and `previous_output` for comparison. The request shape below follows the [snapshot quickstart](https://docs.parallel.ai/monitor-api/quickstart-snapshot), using the `run_id` from the Task API run described above:

### cURL

```bash
curl --request POST \
  --url https://api.parallel.ai/v1/monitors \
  --header 'Content-Type: application/json' \
  --header "x-api-key: $PARALLEL_API_KEY" \
  --data '{
    "type": "snapshot",
    "frequency": "1d",
    "processor": "lite",
    "settings": { "task_run_id": "RUN_ID_FROM_YOUR_TASK_RUN" },
    "webhook": {
      "url": "https://example.com/webhooks/prices",
      "event_types": ["monitor.event.detected"]
    },
    "metadata": { "competitor": "notion", "page": "pricing" }
  }'
```

We created this monitor on December 18, 2026. The creation response already held the baseline snapshot (Plus at 12.0 monthly and 10.0 annual, Business at 24.0 and 20.0) with citations to notion.com/pricing, and we then stopped it with `POST /v1/monitors/{monitor_id}/cancel`. Frequency can be anything from `1h` to `30d`. Monitor is priced per execution at $3, $10, or $25 per 1,000 checks for the `lite`, `base`, and `core` processors ([pricing](https://docs.parallel.ai/getting-started/pricing), checked December 18, 2026). For a broader watch, such as "any pricing change announced by these five competitors", an `event_stream` monitor takes a natural-language query instead of a task run ([quickstart](https://docs.parallel.ai/monitor-api/monitor-quickstart)). For feature launches rather than prices, see [competitor feature alerts](https://parallel.ai/articles/how-to-set-up-competitor-feature-alerts-that-tell-you-what-shipped), and for the wider monitoring tool market, see [web monitoring tools](https://parallel.ai/articles/web-monitoring-tools-a-guide-to-tracking-changes-that-matter-for-your-business).

## How to store price history

A price history table needs one row per page, plan or variant, and reading, so a price that stays flat for months still shows up as a series of checks. A schema that works for both SaaS and e-commerce:

| Column | Example | Why it matters |
| --- | --- | --- |
| `checked_at` | 2026-12-18T21:19:31Z | Time of the reading, in UTC |
| `url` and `final_url` | notion.com/pricing | `final_url` shows redirects, such as a geo redirect |
| `item` | Plus, or SKU plus variant | The thing being priced |
| `billing_period` | monthly, annual, one-time | Keeps $10 annual and $12 monthly apart |
| `price` and `currency` | 12.00, USD | Store numbers and ISO codes, not "$12" |
| `list_price` | 299.99 | The "was" price on sale items |
| `tax_included` | false | US prices usually exclude sales tax, EU consumer prices include VAT |
| `availability` | in stock, contact sales | A missing price can mean sold out, not free |
| `source_excerpt` | raw text | Lets you audit a reading later |

Keeping the raw excerpt next to the parsed number shows, when a reading looks wrong, whether the page changed or the parser did.

## Data quality: currency, tax, region, A/B tests, and personalization

Scraped prices are only as reliable as the conditions under which you collected them, so record those conditions and keep them fixed between runs.

- **Currency and region.** Many SaaS pages pick a currency from the visitor's IP, and Notion's page shows "Price in USD" as a selector. Marketplaces change offers by delivery location. The Apify Amazon actor's documentation notes that prices can differ by delivery country and even by US state. Collect from a fixed location and store the currency the page displayed.
- **Tax.** EU law defines the consumer selling price as the final price including VAT and all other taxes ([Directive 98/6/EC, Article 2](https://eur-lex.europa.eu/eli/dir/1998/6)). US retail prices usually exclude sales tax. Don't compare the two without normalizing.
- **Sale prices.** In the EU, any announced price reduction must show the lowest price the trader applied in the 30 days before the reduction ([Article 6a](https://eur-lex.europa.eu/EN/legal-content/summary/price-indications-on-consumer-products.html), in force since May 28, 2022). Capture that "prior price" as its own field rather than as the list price.
- **A/B tests and personalization.** Pricing pages run experiments, and some stores show logged-in or member prices. Logged-out, cookie-free readings from one region are the most comparable baseline. If two checks a few minutes apart disagree, sample again before you alert.
- **Billing period and seats.** Normalize everything to one unit, such as price per seat per month, and keep the original billing period in its own column.
- **Validation.** Hold back readings where the price moved more than a set percentage until a second check confirms it. A parser picking up a crossed-out or add-on price causes more big jumps than real changes do.

## When a specialist e-commerce data provider fits better

A dedicated e-commerce scraping API or price-intelligence platform is the better choice when you track thousands to millions of SKUs, need marketplace coverage, or need product matching. Oxylabs prices Amazon results from $0.25 to $0.50 per 1,000, well below advanced-mode extraction at $5 per 1,000 URLs. Prebuilt Amazon scrapers like the Apify actor return price, list price, stock, and variant prices as fields without any prompt. Prisync and Price2Spy add SKU matching, MAP monitoring, and repricing that an extraction API leaves to you.

AI extraction fits better for a smaller set of pages that look different from one another: competitor SaaS pricing pages, B2B price lists, and long-tail stores where maintaining one scraper per site isn't worth it. Our comparison of [Apify and Parallel](https://parallel.ai/articles/apify-vs-parallel) goes into that split in more detail, and [web unlocker vs. scraper vs. fetch](https://parallel.ai/articles/web-unlocker-vs-scraper-vs-fetch) explains which layer handles blocking. If you only want a personal alert on one product, a [price drop alert in ChatGPT](https://parallel.ai/articles/price-drop-alerts-in-chatgpt) is simpler than any pipeline.

## Is price scraping legal?

Collecting publicly displayed prices is common practice, and US courts have so far been reluctant to treat scraping of logged-out public pages as unauthorized access, but terms of use, contracts, and database rights still apply. This isn't legal advice, and the cases below are summarized factually.

- **hiQ Labs v. LinkedIn.** In April 2022 the Ninth Circuit [affirmed a preliminary injunction](https://cdn.ca9.uscourts.gov/datastore/opinions/2022/04/18/17-16783.pdf) and held that hiQ had raised serious questions about whether the Computer Fraud and Abuse Act applies to data on public profiles. The case later turned on breach of contract claims.
- **Meta v. Bright Data.** In January 2024 a federal court in California [granted Bright Data summary judgment](https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-00077/pdf/USCOURTS-cand-3_23-cv-00077-7.pdf) on Meta's contract claims, finding that Bright Data had not scraped non-public data while logged in.
- **X Corp. v. Bright Data.** In May 2024 the same district [dismissed X's complaint](https://www.govinfo.gov/content/pkg/USCOURTS-cand-3_23-cv-03698/pdf/USCOURTS-cand-3_23-cv-03698-1.pdf) over scraping of public data.
- **Ryanair v. PR Aviation.** In January 2015 the EU Court of Justice [ruled](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML?uri=CELEX:62014CJ0030) in a dispute over scraped flight prices that, where a database isn't protected by copyright or the database right, the EU Database Directive doesn't prevent the site owner from setting contractual limits on its use.

Practical habits that lower risk: scrape only pages anyone can see without logging in, follow robots.txt ([RFC 9309](https://www.rfc-editor.org/rfc/rfc9309)), read the site's terms, keep request rates low, and avoid collecting personal data. Our guides on [scraping legality](https://parallel.ai/articles/is-scraping-google-legal) and [GDPR for AI agents](https://parallel.ai/articles/gdpr-ai-agents-web-search-extraction) cover the case law in more depth.

## Frequently asked questions

**What is price scraping?**

Price scraping is the automated collection of prices from public web pages, such as competitor product pages, marketplace listings, or SaaS pricing pages. A price scraper fetches each page, extracts the price with its context (plan, billing period, currency, variant, stock), and stores it with a timestamp. Businesses use the resulting price history for competitive pricing, repricing, MAP enforcement, and market research.

**What is the best price scraper?**

The best price scraper depends on volume and page variety. For millions of marketplace SKUs, e-commerce scraping APIs like Oxylabs or Bright Data, or Apify's prebuilt actors, return parsed product fields cheaply. For merchants who want dashboards and repricing, Prisync or Price2Spy fit. For a few dozen dissimilar pages, such as competitor SaaS pricing pages, AI extraction avoids writing one scraper per site.

**How do I scrape a pricing page with a monthly and annual toggle?**

Use a tool that clicks the toggle and reads the page in both states, because the initial HTML usually contains only the default billing period. You can script the click with Playwright and per-site selectors, or send the URL to Parallel Extract with `mode: "advanced"` and an objective asking for both billing periods. In our test on Notion's pricing page, advanced mode returned $10 and $20 yearly and $12 and $24 monthly in one request.

**How much does price scraping cost?**

Price scraping costs range from free to hundreds of dollars a month. Open source tools like Playwright cost only your servers and maintenance time. Scraping APIs charge roughly $0.25 to $3 per 1,000 product results for common targets. Parallel Extract costs $1 per 1,000 URLs in fast mode and $5 in advanced mode. Price-intelligence platforms like Prisync start at $99 a month for 100 products (prices checked December 2026).

**Is price scraping legal?**

Scraping publicly displayed prices is widely practiced, and US rulings such as hiQ v. LinkedIn and Meta v. Bright Data have been favorable to scraping logged-out public data. Site terms, contracts, and EU database law can still apply, as Ryanair v. PR Aviation showed. Follow robots.txt, respect rate limits, and avoid personal data. This isn't legal advice, so check with counsel for commercial use.

**How often should I check competitor prices?**

Check competitor prices as often as they plausibly change. SaaS pricing pages change a few times a year, so a daily or weekly check is enough. Retail prices on competitive products can move several times a day, which is why price-intelligence tools offer up to several checks daily. Parallel Monitor supports frequencies from one hour to 30 days, priced per check.

**Related reading:** [How to automate competitor analysis with AI agents](https://parallel.ai/articles/how-to-automate-competitor-analysis-with-ai-agents) / [The best AI web scrapers and extraction APIs for LLMs in 2026](https://parallel.ai/articles/best-web-extraction-apis) / [Web monitoring tools: a guide to tracking changes that matter](https://parallel.ai/articles/web-monitoring-tools-a-guide-to-tracking-changes-that-matter-for-your-business) / [How to get price drop alerts in ChatGPT](https://parallel.ai/articles/price-drop-alerts-in-chatgpt)
