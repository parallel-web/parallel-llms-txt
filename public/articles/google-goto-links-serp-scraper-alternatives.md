# Google's /goto links and SERP data changes: the best alternatives to SERP scrapers

Since August 2026, Google has routed search result links through a /goto redirect, and since September rank-tracking vendors have reported results pages that differ from what searchers see. This guide covers how both changes work, what they mean for teams that build on SERP data, and which alternatives fit rank tracking, AI agents, and monitoring.

Google now routes the links on its results page through a google.com/goto redirect, so the page's HTML no longer contains the destination URL. Together with the end of 100-result pages and the swapped results that SEO vendors have reported since September, that adds steps to collecting and validating SERP data. If you need what Google showed a searcher, use a managed SERP API that validates its data and pair it with Search Console. If you need web results for an AI agent, a search API built for models returns ranked URLs and page text in one call.

## What are Google's /goto links?

A /goto link is a redirect that Google now places in front of each search result. When you hover over a result, the link reads `google.com/goto?url=` followed by an encoded token instead of the page's address. Clicking it still takes you to the right page after one extra hop through Google.

Brodie Clark first reported the format on [July 2, 2026](https://searchenginewatch.com/google-google-com-goto-tracking-url-nears-full-rollout), and Google confirmed the rollout to [Search Engine Land on August 26, 2026](https://searchengineland.com/google-confirms-deploying-goto-url-redirects-to-search-results-links-485926). A Google spokesperson said: "We have a long history of deploying technical measures against evolving forms of abuse, and we regularly take steps to protect our services and users." The same day, Derek Perkins of Nozzle told [Search Engine Roundtable](https://www.seroundtable.com/google-search-goto-tracking-41957.html) he was seeing a near 100% rollout across several residential IP providers.

The token can't be decoded with a standard transformation. SerpApi [describes it](https://serpapi.com/blog/googles-new-goto-redirect-urls-resolution-in-progress) as the destination encrypted and packed into Protocol Buffers, and the reliable way to learn the destination is to follow the redirect. In a [test of 493 links](https://growtika.com/blog/google-goto-links-study) across organic results, videos, AI Overview sources, "People also ask," and ads, Growtika found that every one used the redirect format.

For people searching, almost nothing changes. They land on the same page, and [Search Console](https://rankwises.com/blog-google-goto-links) still reports clicks, impressions, and position the same way. The visible result text, including the site name and the start of the path, also stays on the page, so a tool that only needs to know which domain ranks where can still read it.

## What /goto links mean for SERP scrapers

The change lands on anything that reads Google's results page with code and needs exact URLs: rank trackers, SEO platforms, citation extraction, competitor monitoring, and AI agents or RAG pipelines that use Google results as their search step.

- **Each link needs an extra request.** To get the full URL, a tool now has to resolve each link on the page. A page of results with ads, videos, and an AI Overview can carry dozens of links.
- **Domain filters can fail silently.** If a pipeline treats the link as the destination, every result reads google.com. [DemandSphere](https://www.demandsphere.com/blog/google-goto-redirects) lists the symptoms: your own pages stop matching your domain, share of voice is calculated against the wrong sites, and historical series break on the rollout date.
- **SERP features lag behind organic results.** Vendors fixed organic links first. DemandSphere said it was still rolling its fix out to SERP feature links the day after Google confirmed the change, and AI Overview sources were the slowest to resolve.

The large SERP data providers adapted. SerpApi [said on September 5](https://serpapi.com/blog/we-have-resolved-the-google-goto-url-redirect-rollout) that it was returning direct destination URLs again, and DemandSphere said its ranking metrics continued to work. Teams that run their own scrapers have to build and maintain the same resolution logic themselves.

## Swapped results: what SEO vendors have reported since September

A few weeks after /goto, several rank-tracking vendors reported a second change. Some of the pages their tools collected were complete and normal-looking, but listed different sites from the ones searchers usually see, with no captcha or error. A tool that gets an error knows to retry. A tool that gets a page with swapped results has to check it against other data before storing it.

Each vendor measures this differently, so the figures aren't directly comparable:

| Source | What it reported | Date |
| --- | --- | --- |
| [Nozzle](https://nozzle.io/research/poisoned-google-serps) | 22.6% of SERPs judged on pages 1 and 2 had swapped results since September 13, against 0.28% before; daily peak of 43.5% on September 30 | Data through October 21, 2026 |
| [AccuRanker](https://ppc.land/google-feeds-rank-trackers-swapped-results-on-8-of-pages-nozzle-finds) | 30.2% of desktop page-one checks flagged on September 25; below 1% after its validation changes | October 19, 2026 |
| [Ahrefs](https://ppc.land/ahrefs-says-google-poisons-5-to-20-of-results-served-to-seo-data-tools) | 5% to 20% of results affected, depending on the data provider | October 22, 2026 |
| [Semrush](https://searchengineland.com/semrush-confirms-poisoned-google-results-499199) | Confirmed the problem and called it industry-wide | October 27, 2026 |

Google hasn't commented on these reports. Nozzle also found that the sites swapped in were disproportionately social sites and forums, and that 67.9% of affected SERPs returned to their usual results within three days. That's why vendors now re-fetch pages that look unusual and compare them against each keyword's recent history before storing a result.

For an SEO team, this means a ranking drop in a report is worth confirming before anyone acts on it. An AI agent usually has no ranking history to compare against, so it needs a search source that's built to be read by software.

## How Google SERP access has changed since 2025

/goto links are one step in a sequence. Our guide to [Google Custom Search API alternatives for AI agents](https://parallel.ai/articles/the-best-google-custom-search-api-alternative-for-ai-agents) covers the API side in more detail.

| Date | Change | Effect on scrapers |
| --- | --- | --- |
| January 2025 | JavaScript required to load results (SearchGuard) | Plain HTTP scrapers stopped working |
| September 2025 | `num=100` parameter removed | Ten requests to see the top 100 instead of one |
| December 19, 2025 | Google sues SerpApi | The case is pending; SerpApi disputes the claims |
| January 2026 | Custom Search JSON API closed to new customers | Google set January 1, 2027 as the end date for existing customers |
| August 26, 2026 | /goto redirects confirmed | An extra hop for each link that needs its URL |
| September 2026 | Vendors report more blocked requests, then swapped results | Results need validating before they're stored |

The lawsuit is unresolved. The court dismissed Google's original DMCA claims on July 20, 2026, with leave to amend. Google filed an amended complaint on August 10, and SerpApi moved to dismiss it on August 24. On November 9 the court [granted that motion with leave to amend](https://www.courtlistener.com/docket/72059948/google-llc-v-serpapi-llc/), and on December 10 Google filed a second amended complaint naming Getty Images and Musixmatch as licensing partners. SerpApi's response is due January 11, 2027. All three rulings so far came at the pleading stage, and SerpApi disputes the claims. Our guide to [whether scraping Google is legal](https://parallel.ai/articles/is-scraping-google-legal) covers the legal theories and the separate Reddit case.

## Do you need Google's results page, or web results?

Most decisions about a SERP scraper alternative come down to this question.

You need Google's results page itself if the job is to measure Google: rank tracking, share of voice, ad monitoring, local pack positions, Shopping prices, or what a searcher in a given city saw. No other source can tell you where you rank on Google.

You need web results if the job is to answer a question or ground a model: an agent's search tool call, RAG over fresh pages, lead enrichment, research, or monitoring news about a company. Here the results page is a way to find URLs, and you then still have to fetch and clean the pages. A search API built for agents returns ranked URLs with page text in one call.

Many teams started with a SERP scraper for the second job because it was the familiar option. That's also the use case where switching takes the least work.

## Alternatives to SERP scrapers compared

Prices are list prices from each vendor's page, checked October 30, 2026.

| Option | What you get | Price | Best for | Limits |
| --- | --- | --- | --- | --- |
| [Google Search Console API](https://developers.google.com/webmaster-tools/v1/searchanalytics/query) | Clicks, impressions, CTR, and average position for your own site | Free | Your own rankings | Your verified properties only; up to 50,000 rows per day per search type |
| Managed SERP API (such as [SerpApi](https://parallel.ai/compare/serpapi-vs-parallel) or [DataForSEO](https://parallel.ai/articles/dataforseo-vs-parallel)) | Structured copy of Google's results page | SerpApi from $150 for 15,000 searches a month | Competitor rank tracking, ads, local, Shopping | Ask how the vendor resolves /goto links and validates results |
| [Grounding with Google Search](https://ai.google.dev/gemini-api/docs/google-search) | Gemini answers grounded in Google results | $14 per 1,000 search queries (Gemini 3), 5,000 free a month | Gemini apps that only need a cited answer | Designed for user-facing answers shown with their sources |
| [Parallel Search API](https://docs.parallel.ai/search/search-quickstart) | Ranked URLs with excerpts from page bodies, from our own index | $1 per 1,000 (Turbo, Fast) or $5 per 1,000 (Basic, Advanced), 10 results included | AI agents, RAG, enrichment | No SERP features or Google rank data |
| [Brave Search API](https://api-dashboard.search.brave.com/documentation/pricing) | Web results and an LLM context endpoint from Brave's own index | $5 per 1,000 requests | Independent index with high burst capacity | Terms restrict storing results beyond transient use |
| [Exa](https://exa.ai/pricing) | Search results with optional page contents from Exa's index | $4 per 1,000 (Lite) to $7 per 1,000 (Auto), contents $1 per 1,000 pages | Semantic and research-style queries | Page text billed separately |
| [Parallel Monitor API](https://parallel.ai/pricing) | New events matching a query, on an hourly, daily, or weekly schedule | $3 to $10 per 1,000 requests | Replacing scheduled scrapes that watch for changes | Returns new events, not a results page |

Two Google options aren't in the table because they aren't open to new signups. The Custom Search JSON API is closed to new customers, and Google set January 1, 2027 as the end date for existing ones. The Web Search Service API is offered through a partner agreement. Our [Custom Search API alternatives guide](https://parallel.ai/articles/the-best-google-custom-search-api-alternative-for-ai-agents) covers both.

### For SEO and rank tracking

Keep a managed SERP API for competitor and keyword-level data, because that's the job it's built for. Ask your vendor three questions: how it resolves /goto links in SERP features as well as organic results, how it detects swapped results before storing them, and whether it has reprocessed data from late September and October. Then use the Search Console API as the source of truth for your own site: it reports Google's own data directly, so neither change affects it. Annotate reports from late August through October so nobody later reads a data change as a ranking event.

### For AI agents and RAG

Use a search API built for models. It replaces the redirect resolution, retries, validation, and fetch-and-clean steps with one request. With the [Parallel Search API](https://parallel.ai/products/search), one call returns ranked URLs with excerpts pulled from page bodies, and the Extract API returns a full page when the agent needs more. Our comparison of [web scraping and search APIs](https://parallel.ai/articles/web-scraping-vs-search-api) covers when each fits, and [Parallel vs. SerpApi vs. Brave vs. Bing](https://parallel.ai/articles/parallel-vs-serpapi-vs-brave-vs-bing) has a worked cost example.

### For monitoring

If you scrape Google on a schedule to catch news about competitors, customers, or regulations, a monitoring API does the job without the results page. You describe what to watch once, and it returns new events with sources when something changes.

## How to move an agent off a SERP scraper

1. List what your code reads from each result. If it uses only the URL, title, and snippet to decide what to fetch next, a search API replaces both the scraper and the fetcher.
2. Turn your Google query into keyword `search_queries` and add a one-sentence `objective` that says what the agent is trying to find.
3. Drop the fetch-and-clean stage for pages whose excerpts already answer the question, and call Extract only for pages that need full text.
4. Pick a mode per call: Fast for interactive agents, Turbo for high-volume lookups, Advanced for multi-hop research.
5. Run your old and new pipelines side by side on a sample of real queries and compare the answers as well as the URLs.

### Replace a Google scrape with one Parallel Search call

```python
from parallel import Parallel

client = Parallel()  # reads PARALLEL_API_KEY

search = client.search(
    mode="fast",
    objective="Find the latest Search Console API row limits from Google's documentation",
    search_queries=["Search Console API row limit", "searchanalytics query rowLimit"],
)
for result in search.results:
    print(result.url)
    print(result.excerpts[0][:200] if result.excerpts else "")
```

## Frequently asked questions

**What is google.com/goto?**

It's a redirect Google places in front of search result links. The link carries an encoded token instead of the destination URL, and Google forwards the click to the real page. Google confirmed the rollout on August 26, 2026 and described it as a technical measure against abuse.

**Do /goto links affect my rankings or Search Console data?**

No. Google hasn't described /goto as a ranking change, visitors land on the same pages, and Search Console reports clicks, impressions, and position as before. The change affects tools that read Google's results page with code.

**Can you decode a Google /goto link?**

Not with a standard transformation such as base64. The destination is encrypted inside the token, so a tool has to follow the redirect to learn it. Large SERP API vendors say they resolve these links for you, with SERP features such as AI Overviews taking longer than organic results.

**Why do rank trackers sometimes show swapped results?**

Since September 2026, Nozzle, AccuRanker, Ahrefs, and Semrush have all reported collecting results pages that look complete but list different sites from the usual ones. The reported rates vary by vendor and method, and Google hasn't commented. Vendors handle it by re-fetching unusual pages and checking them against each keyword's history.

**What is the best SerpApi alternative?**

It depends on the job. For Google rank data, the alternatives are other managed SERP APIs plus the Search Console API for your own site. For AI agents that need web results rather than Google's page, an independent search API such as Parallel, Brave, or Exa is cheaper per call and returns page text directly.

## Start building

Create an API key on the [Parallel Platform](https://platform.parallel.ai/), which includes free credits, and follow the [Search quickstart](https://docs.parallel.ai/search/search-quickstart) to run your first query. The [Monitor API docs](https://docs.parallel.ai/) cover scheduled monitoring.
