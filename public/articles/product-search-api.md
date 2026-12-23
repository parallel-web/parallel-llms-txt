# Product search APIs for AI shopping agents (2026)

Picking a product search API for an AI shopping agent comes down to one choice: query each retailer's own API, or get results from many stores in a single call. This guide covers retailer APIs from Amazon, eBay, Best Buy, and Walmart, Google's Merchant API, and Parallel's cross-store Shopping API, with prices and access rules as of December 2026.

A product search API returns products a shopper can buy, as structured data: title, store, price, condition, availability, and a link to the product page. For an AI shopping agent, the useful question is how many stores one call covers. Single-retailer APIs from Amazon, eBay, Best Buy, and Walmart each return one catalog. Parallel's Shopping API searches across stores and returns up to 40 products with links to buy, for $5 per 1,000 requests.

Google's own Shopping APIs work in the other direction. The Merchant API is how retailers send and manage their product data in Google Merchant Center, so it's the right tool for a store, and a different one from what a shopping agent needs to search across stores.

## What an AI shopping agent needs from a product API

A user asks their agent for "a new Switch 2 under $500 that ships now" or "the cheapest refurbished iPad mini in the UK." To answer well, the agent needs a short list of fields per product, from more than one store:

- **Price and currency** for the market the user is in, so it can compare offers and respect a budget.
- **Condition** (new, used, refurbished), because a used listing at $470 and a new one at $499 aren't the same offer.
- **Availability**, when the store publishes it.
- **The store and a product page URL**, so the user (or a [browser agent](https://parallel.ai/learn/browser-agent)) can buy.
- **Rating and review count**, as a quick quality signal.

Catalog depth matters less here than breadth and freshness. An [AI shopping assistant](https://parallel.ai/learn/personal-ai-agent) that only knows one store's prices can't tell the user where the best offer is.

## Product search APIs compared

| Option | What it searches | Access | Price (as of December 2026) | Results per call |
| --- | --- | --- | --- | --- |
| Amazon Creators API | Amazon's catalog | Accepted Amazon Associate with 10 qualified sales in the past 30 days | No fee published; access tied to affiliate sales | Not compared here |
| eBay Browse API | eBay listings | Production use through eBay Partner Network approval | No fee published; 5,000 calls a day by default | Up to 10,000 items per result set, paged |
| Best Buy Products API | Best Buy's catalog | Free API key by email sign-up | No fee published | 10 per page by default, up to 100 |
| Walmart Affiliate Marketing API | Walmart.com items for sale online | Walmart.com account, registered app, and public key | No fee published | Up to 25 per page, top 1,000 per search |
| Google Merchant API | Your own Merchant Center product data | Merchant Center account and Google Cloud project | Not applicable: a merchant tool for managing your own listings | n/a |
| Parallel Shopping API | Live listings from many stores | API key, pay per request | $5 per 1,000 requests | Up to 40 |

Prices and access rules come from each provider's own pages, read December 10, 2026.

## Single-retailer APIs

These are the most direct source for one store's catalog. Each is built for affiliates or partners who send traffic to that store, and each covers that store only, so an agent comparing prices would call all four and merge the results itself.

### Amazon Creators API (formerly Product Advertising API)

Amazon has replaced the Product Advertising API 5.0 with the [Creators API](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/introduction). Amazon's [deprecation notice](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/paapiv5-deprecation) says PA-API 5 calls now return `403 AccessDenied` with a pointer to the migration guide, and the old PA-API docs gave April 30, 2026 as the deprecation date. The Creators API uses OAuth 2.0 credentials and offers the same catalog functions, with offers moved to an `OffersV2` resource.

Access follows the Associates program. You need an accepted Associates account for the target marketplace and at least 10 qualifying sales in the past 30 days, and Amazon's [rate page](https://affiliate-program.amazon.com/creatorsapi/docs/en-us/concepts/api-rates) says an account loses access after 30 consecutive days without qualified referring sales. That fits a publisher whose links already sell. A new agent product with no affiliate history can't start there.

### eBay Browse API

The [Browse API](https://developer.ebay.com/api-docs/buy/browse/overview.html) searches eBay listings by keyword, category, GTIN, product ID, or image, with filters on item aspects, field values, and delivery country. By default it returns fixed-price (Buy It Now) items, and a result set tops out at 10,000 items.

Sandbox access is open, but eBay's [Buy API requirements](https://developer.ebay.com/api-docs/buy/static/buy-requirements.html) say production use is intended for eBay partners: you apply through the eBay Partner Network, and eBay says it responds within 10 business days. The default limit is 5,000 Browse calls a day.

### Best Buy Products API

Best Buy's [Products API](https://bestbuyapis.github.io/api-documentation/) is the easiest of the four to start with: sign up with an email address and activate a key. It covers more than one million current and historical products with pricing, availability, specs, and images, and Best Buy says most product data, including prices, updates in near real time. A separate Buying Options API lists open-box offers with condition grades. The terms ask developers not to cache content except temporarily. Checkout runs through a separate, invite-only Commerce API.

### Walmart Affiliate Marketing API

Walmart's [Affiliate Marketing API](https://www.walmart.io/docs/affiliates/v1/introduction) lets developers earn referral fees by helping users find and buy products on Walmart.com. Setup takes a Walmart.com login, a registered app, and an uploaded public key. The [search endpoint](https://www.walmart.io/docs/affiliates/v1/search) returns up to 25 items per page and pages through the top 1,000 for a query, with an optional Impact publisher ID for affiliate tracking. Walmart notes that several categories are excluded from the API.

## Google's merchant-side APIs

Searches for "Google Shopping API" mostly land on Google's merchant documentation. Google's [Content API for Shopping](https://developers.google.com/shopping-content/guides/deprecation-and-sunset) reached its sunset on August 18, 2026, and the [Merchant API](https://developers.google.com/merchant/api/overview) is its successor. The Merchant API lets a retailer automate account, product, and inventory management in Merchant Center, the data that feeds its Shopping ads and free listings. It's a redesign of the Content API with modular sub-APIs and real-time notifications for product data changes.

If you run a store, that's the API to use. It reads and writes your own Merchant Center account, which is a different job from searching other merchants' products for a shopper.

## Parallel Shopping API

Parallel's [Shopping API](https://docs.parallel.ai/shopping-search/shopping-search-quickstart) takes keyword queries and an optional plain-language `objective`, fetches live listings from many stores, and returns up to 40 products. Each result links to the store's own product page and carries title, merchant, brand, price, currency, rating, review count, image, condition, availability, and an `offers` list. You can filter by `min_price` and `max_price` and by `condition` (new by default; used, refurbished, or any), and set the market with `advanced_settings.location`: `"gb"` searches UK stores, with prices in pounds.

It costs $5 per 1,000 requests, results beyond the included count cost nothing extra, and the default rate limit is 120 requests a minute. Parallel's docs list typical latency as 3 to 4 seconds.

### Parallel Shopping API: new Switch 2 under $500, US stores

```python
from parallel import Parallel

client = Parallel()  # reads PARALLEL_API_KEY

resp = client.shopping.search(
    search_queries=["Nintendo Switch 2"],
    objective="A new Nintendo Switch 2 console under $500 that ships now",
    max_price=500,
    condition="new",
    advanced_settings={"location": "us", "max_results": 5},
)

for p in resp.results:
    stock = p.availability or "unknown"
    print(f"{p.merchant}: {p.price} {p.currency} / {p.condition or '?'} / stock: {stock}")
    print(f"  {p.url}")
```

We ran this on December 10, 2026 with the `parallel-web` Python SDK 1.8.0. It returned five products in about 3 seconds: Best Buy at $499.99, Walmart at $499, an eBay listing at $475, Amazon at $499, and Macy's at $499.99. Here's the first result, trimmed:

### One result from the live run (trimmed)

```json
{
  "title": "Switch 2 System",
  "url": "https://www.bestbuy.com/product/switch-2-system/J7GSL57TGH",
  "merchant": "bestbuy.com",
  "brand": "Nintendo",
  "price": 499.99,
  "currency": "USD",
  "condition": "new",
  "availability": "in_stock",
  "rating": 4.8,
  "review_count": 4931,
  "offers": []
}
```

### Treat missing fields as unknown

Parallel's docs say fields that aren't known for a product are left out, and in our runs availability was the one most often missing. In an earlier single run the same day, with a similar query and no condition filter, `availability` was present on 1 of 5 results and `condition` on 3 of 5. In the run above, each appeared on 2 of 5 (the `condition` filter still applied; the field just wasn't returned for every product). So an agent shouldn't read a missing `availability` as "in stock" or a missing `condition` as "new."

A simple rule works: show the product, label stock as unknown when the field is absent, and confirm price and stock on the store page before the user pays. That confirmation step belongs to whatever does the purchase.

### Restocks and price drops

A single search answers "where can I buy this now?" Shoppers also ask "tell me when it's back" or "tell me if it drops under $450." Parallel's [Monitor API](https://parallel.ai/products/monitor) covers that half: you describe the change in plain language, pick a frequency from hourly to weekly, and get a webhook only when something new turns up. That turns a shopping agent into a [proactive agent](https://parallel.ai/learn/proactive-agent). For a worked example on the consumer side, see [price-drop alerts in ChatGPT](https://parallel.ai/articles/price-drop-alerts-in-chatgpt).

### Where checkout fits

Parallel doesn't check out, hold inventory, or process payments. It's the research layer: it finds the right product and returns the store link. Buying is a separate step, handled by a cloud browser acting for the user or by the payment protocols covered in [agentic commerce](https://parallel.ai/learn/agentic-commerce). Many teams find the option with an API call and hand the link to a browser only when it's time to act.

## How to choose

- **You already earn affiliate revenue from one retailer.** Use that retailer's API. The Amazon Creators API, eBay Browse API, and Walmart Affiliate Marketing API are built around affiliate links, and their catalogs are as deep as it gets for that store.
- **You want one store's catalog with no affiliate history.** Best Buy's Products API takes an email sign-up.
- **You run a store and want your products on Google.** Use Google's Merchant API.
- **You're building a shopping agent that compares stores in one call.** Parallel's Shopping API returns cross-store products with store links, condition and market filters, and flat per-request pricing, and pairs with Monitor for alerts. It's also available as the `products.search` vertical in the signed-in [Parallel MCP server](https://parallel.ai/mcp).

Most production agents end up combining two of these. A typical pattern is a cross-store search for discovery plus one retailer's API where the business has an affiliate relationship.

## FAQ

**Does Google Shopping have an API?**

Google's Shopping APIs are built for merchants. The Merchant API, which succeeded the Content API for Shopping after its August 18, 2026 sunset, lets retailers manage their own products and inventory in Merchant Center. Parallel's Shopping API does the other job: it searches live listings across many stores and returns products with links for an agent to compare.

**Is the Amazon Product Advertising API still available?**

Amazon has deprecated PA-API 5.0 and replaced it with the Creators API. Access requires an accepted Amazon Associates account with at least 10 qualifying sales in the past 30 days, per Amazon's documentation as of December 2026.

**What is the best product search API for an AI shopping agent?**

It depends on how many stores the agent needs to cover. For one retailer, use that retailer's API. For cross-store results in one call with store links, filters for price and condition, and a market setting, Parallel's Shopping API returns up to 40 products for $5 per 1,000 requests.

**Does a product search API tell you if an item is in stock?**

Some fields depend on what each store publishes. Parallel's Shopping API returns `availability` when it's known and leaves it out otherwise, so agents should treat a missing value as unknown and confirm on the store page before purchase.

**Can a product search API buy the item?**

Search APIs, including Parallel's, return products and links; they don't check out. Purchase happens on the store's site, through a browser agent, or through a commerce protocol. Best Buy offers checkout through its invite-only Commerce API.

**How do I get alerts when a product's price drops?**

Run a search for the current price, then create a Parallel Monitor with a plain-language query such as "Nintendo Switch 2 new under $450 at a major US retailer." It checks on the schedule you set and sends a webhook when it finds a match.

Start with the [Shopping API quickstart](https://docs.parallel.ai/shopping-search/shopping-search-quickstart) or see [Parallel for Personal Agents](https://parallel.ai/solutions/personal-agents).

Related reading: [Flight search APIs](https://parallel.ai/articles/flight-search-api) / [Hotel search APIs](https://parallel.ai/articles/hotel-search-api) / [Places API for AI agents](https://parallel.ai/articles/places-api-for-ai-agents) / [How to build a personal AI agent](https://parallel.ai/articles/how-to-build-a-personal-ai-agent) / [Agentic commerce](https://parallel.ai/learn/agentic-commerce)
