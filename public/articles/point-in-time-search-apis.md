# Point-in-time search APIs compared: Parallel Lookback, Exa Snapshot, Perplexity Time Machine, and Keenable

Four search APIs now let an agent search the web as it stood on a past date, and they differ more than their near-identical parameter names suggest. This comparison covers how each one applies the cutoff, which endpoints it covers, how far back it reaches, who can use it today, what it costs, and which fits RL training, backtests, and reproducible evals.

## What point-in-time search does

A [point-in-time search](https://parallel.ai/learn/point-in-time-search) answers from stored copies of pages captured at or before a cutoff, and leaves out anything captured later, including later edits to older pages. That is stricter than a publication-date filter, which keeps pages by their claimed publish date but returns today's version of each one. The difference matters whenever the answer to a question was published after the date you are simulating: [RL training](https://parallel.ai/articles/web-search-for-reinforcement-learning) with web search, [backtests of forecasting and trading agents](https://parallel.ai/articles/backtest-ai-agents-without-look-ahead-bias), and evals that need to give the same result next month.

Between September and December 2026, four search API providers shipped a version of it. Exa launched Snapshot on September 17, Perplexity launched Time Machine on November 25, Parallel launched Lookback on December 1, and Keenable offers a `query_time` parameter on its Search API plus a separate Time Machine API in early access.

## The four at a glance

|  | Parallel Lookback | Exa Snapshot | Perplexity Time Machine | Keenable |
| --- | --- | --- | --- | --- |
| Parameter | `as_of` in `fetch_policy` | `snapshotAsOf` | `snapshot_as_of` | `query_time` (Search); `as_of` (Time Machine API) |
| Search endpoint | /v1/search | /search | /search | /v1/search; /v1/time-machine/search |
| Page-read endpoint | /v1/extract | /contents | Context API | /v1/time-machine/fetch |
| Ranking at the cutoff | Current ranking; content from stored copies | Current signals; content from stored versions | Query scored against the stored text | Index as it stood at `query_time` |
| Cutoff precision | Rounded down to the hour, UTC | Instant (ISO 8601) | Instant (RFC 3339 with time zone) | Instant |
| Published history window | About 3 years | 5 months on pay as you go; full history on enterprise | 365 days | Not published |
| Self-serve access | No, contact sales | 100 trial requests on pay as you go | Yes, 50 requests per API on usage tiers 1 to 5 | `query_time` yes; Time Machine API by request |
| Price | $1 per 1,000 requests | Talk to sales after the trial | Same as standard: $5 per 1,000 searches ($1 with Fast Search), $1 per 1,000 Context URLs | $4 per 1,000 for Search; Time Machine billed under its own SKUs |

Prices and limits are from each provider's documentation and launch posts as of December 1, 2026.

## Parallel Lookback

Lookback adds an `as_of` cutoff to Parallel's standard [Search and Extract APIs](https://docs.parallel.ai/search/lookback). Set it inside `advanced_settings.fetch_policy`, and each result's content comes from the newest stored copy of the page at or before that time. Pages with no stored copy from before the cutoff are left out, so a search can return fewer results, and Extract reports the URL under `errors`. With `as_of` set, neither endpoint fetches the live page. The cutoff governs content, not ranking: Search ranks with its current ranking, and every result and excerpt it returns comes from a copy stored before the cutoff. Lookback's history currently reaches back about three years.

### Parallel Lookback: search and read the web as of March 31, 2026

```python
from parallel import Parallel

client = Parallel()
policy = {"fetch_policy": {"as_of": "2026-03-31"}}

search = client.search(
    mode="fast",
    objective="Find the latest news about the Artemis II launch date.",
    search_queries=["Artemis II latest news", "Artemis II launch date"],
    advanced_settings={"max_results": 10, **policy},
)
pages = client.extract(
    urls=[r.url for r in search.results[:3]],
    objective="What was the planned launch date?",
    advanced_settings=policy,
)
```

Parallel published leakage and coverage numbers with the launch. Its [launch post](https://parallel.ai/blog/parallel-for-model-labs) reports 22,455 dated searches across eight verticals, with zero confirmed leaks in 224,550 results, and evidence needed to answer present at the cutoff for 94% to 98% of questions depending on the vertical (98% for coding, 95% for finance and markets). That is Parallel's own benchmark rather than an independent one.

The other differences are aimed at training workloads. Lookback costs $1 per 1,000 requests, Parallel offers reserved capacity for the burst of requests at the start of a rollout batch, and the model calls the same Search and Extract APIs, ranking, and excerpt format at inference that it trained on. Parallel's index holds more than 170 billion pages. Access goes through the [Parallel team](https://contact.parallel.ai/).

## Exa Snapshot

[Exa Snapshot](https://exa.ai/docs/search/snapshot) adds `snapshotAsOf` to Exa's /search (inside `contents`) and /contents endpoints, and returns the newest stored version of each page at or before that instant. Exa says Snapshot draws on more than 400 billion stored page versions spanning two decades, with dedicated coverage of GitHub code, issues, pull requests, and commits, plus package managers and documentation, which makes it a strong candidate for coding evals on real PRs.

Exa's docs are explicit that on Search the cutoff bounds the content but not the ranking: Exa uses current retrieval signals to discover candidate URLs, then keeps only pages with a stored version from before the cutoff. Exa recommends treating results as evidence bounded by the cutoff rather than an exact reconstruction of what a search would have returned then. Requests that set `livecrawl`, `maxAgeHours`, or `subpages` alongside `snapshotAsOf` are rejected, and Snapshot works with the auto, fast, instant, and lite search types but not deep or deep-reasoning.

On pay as you go, Snapshot is a 100-request trial at 10 QPS with a rolling five-month window, up to 10 search results or one contents URL per request. The free Starter plan doesn't include it. Enterprise contracts can include full history.

## Perplexity Time Machine

[Perplexity Time Machine](https://docs.perplexity.ai/docs/search/time-machine) adds `snapshot_as_of` to the Search API and the Context API, and to the `web_search` and `fetch_url` tools in the Agent API. Perplexity describes the ranking behavior directly: retrieval considers only pages published or first crawled by the cutoff, each candidate is swapped for its latest copy saved at or before the cutoff, and ranking scores the query against that older text.

It is the easiest of the four to try. It works with an existing API key, and Perplexity charges the same price with or without a cutoff. Two limits shape what it's for. The cutoff can be no more than 365 days in the past, and on usage tiers 1 to 5 an account gets 50 Time Machine requests in total for each API, with higher limits through sales. `snapshot_as_of` can't be combined with recency or date filters or with People Search.

Perplexity's launch post includes a useful measurement of why this matters: on held-out Polymarket questions, a model scored 0.94 searching the live web and 0.77 with Time Machine, against 0.79 for the market price on the day each question was asked.

## Keenable

Keenable offers point-in-time search two ways. The `query_time` parameter on its standard [Search API](https://docs.keenable.ai/api-reference/search) searches the index as it stood at that moment and excludes pages acquired after it. It sets no lower bound, and relative date filters in the same request resolve against `query_time` rather than the request time. It is billed like any other search, at $4 per 1,000 after Keenable's 100,000 free monthly requests.

The separate [Time Machine API](https://docs.keenable.ai/api-reference/time-machine), in early access, has search, fetch (up to 10 pages per call), and a `versions` endpoint that lists every time Keenable captured a given page, which is useful for auditing what an agent could have seen. Each result carries `acquired_at`, the capture time, always at or before `as_of`. It has to be enabled per organization and bills under its own SKUs, with prices set per organization.

## How to choose

- **RL post-training at scale.** Parallel Lookback. It prices each request at $1 per 1,000, publishes leakage and coverage numbers, offers reserved capacity for rollout bursts, and serves the model through the same API at inference. See [web search for reinforcement learning](https://parallel.ai/articles/web-search-for-reinforcement-learning).
- **Coding evals against long GitHub history.** Exa Snapshot, on an enterprise contract that covers the history you need. Exa claims two decades of stored versions, against about three years for Lookback today.
- **Trying point-in-time search this week, on the last year.** Perplexity Time Machine. It's self-serve at standard prices, within its 50-request default and 365-day window.
- **Auditing capture history page by page.** Keenable's Time Machine `versions` endpoint lists capture times directly, and `query_time` is available on standard Search.

Whichever you pick, test coverage on your own tasks before a full run. A point-in-time search that blocks every leak but has no copy of the evidence your questions need will score the agent as wrong for reasons that have nothing to do with the agent.

_Note: For the latest pricing, always check official documentation._

## FAQ

**Is point-in-time search the same as the Wayback Machine?**

No. The Wayback Machine archives individual URLs for people to browse. Point-in-time search runs a search query against a whole index as it stood at the cutoff and returns ranked results and excerpts an agent can use.

**Why not filter results by publication date?**

A date filter returns the current version of each page, including edits made after the cutoff. A 2026 ACL study found that date-filtered results revealed the answer outright for 41% and 55% of forecasting questions on the two engines it tested.

**Does the cutoff also apply to the page an agent opens after searching?**

On all four, yes, if you send the same cutoff to the page-read endpoint: Extract for Parallel, /contents for Exa, the Context API for Perplexity, and Time Machine fetch for Keenable. A page-read tool that reads the live page reopens the leak.

Related reading: [Exa vs. Parallel](https://parallel.ai/compare/exa-vs-parallel) / [Perplexity vs. Parallel](https://parallel.ai/compare/perplexity-vs-parallel) / [Keenable vs. Parallel](https://parallel.ai/articles/keenable-vs-parallel) / [Point-in-time search](https://parallel.ai/learn/point-in-time-search)
