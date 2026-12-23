# How to switch from Exa to Parallel Search API

Exa and Parallel are close substitutes at the search layer, which makes most of this migration a matter of mapping one parameter tree onto another. This guide covers what the two cost, how each parameter maps, the two places the models differ, the code change, and rate limits.

Exa and Parallel are the closest thing this category has to direct substitutes at the search layer: both run their own index, both return compressed excerpts rather than SERP snippets, and both expose speed tiers you pick per call. Exa charges **$7 per 1,000 searches** with contents included; Parallel charges **$1 per 1,000** on Turbo or Fast and $5 per 1,000 on Basic and Advanced.

## **What the two cost**

| Workload | Exa | Parallel |
| --- | --- | --- |
| Search, 1,000 requests | $7.00 (10 results, contents included) | $1.00 Turbo / $5.00 Basic or Advanced |
| Deep search, 1,000 requests | $12.00 | Task API from $5.00 per 1,000 runs |
| Deep-reasoning search, 1,000 | $15.00 | Task API up to $2,400 per 1,000 runs |
| Standalone contents, 1,000 pages | $1.00 | $1.00 (Extract) |
| Answer endpoint, 1,000 | $5.00 | $10.00 to $250.00 (Responses) / $5.00 (Chat) |
| Monitoring, 1,000 runs | $15.00 | $3.00 (lite) / $10.00 (base) |
| Additional results | $1.00 per 1,000 | $1.00 per 1,000 |

Extraction is identical at $1 per 1,000. The gaps are at the search layer, where Turbo and Fast are a seventh of Exa's rate, and on monitoring, where Parallel is a fifth of Exa's.

_Note: For the latest pricing, always check official documentation._

## **Parameter mapping**

| Exa | Parallel |
| --- | --- |
| query | objective, optionally with search_queries |
| type: "instant" | mode: "turbo" |
| type: "fast" or "auto" | mode: "basic" |
| type: "deep-lite", "deep", "deep-reasoning" | mode: "advanced", or the Task API for real depth |
| numResults | 10 included; more at $1 per 1,000 results |
| contents.highlights | excerpts (returned by default) |
| contents.highlights.maxCharacters | advanced_settings.excerpt_settings.max_chars_per_result |
| contents.text | Extract API |
| includeDomains / excludeDomains | source_policy include / exclude |
| startPublishedDate / endPublishedDate | source_policy.after_date (no end-date equivalent) |
| contents.maxAgeHours: 0 | fetch_policy set to live crawl |
| outputSchema | Task API output schema |
| Monitors | Monitor API |
| Websets | FindAll API |

A convenience note if you are moving Python code: Exa's SDK uses snake_case keys inside nested dicts while its JSON and JavaScript SDK use camelCase, which is a common source of silent bugs. Parallel's Python SDK is snake_case throughout.

## **The two real differences**

First, Exa supports neural and embeddings-based retrieval alongside keyword matching, plus category filters that tap specialised indexes for companies, people, research papers, news, personal sites, and financial reports. If your queries lean on semantic similarity where keyword overlap is poor, or you rely on those category filters, test carefully rather than assuming parity. Parallel steers retrieval through the objective instead, and the behaviour is not identical.

Second, Exa consolidates deep research into the search endpoint through its deep and deep-reasoning types, with output_schema for structured JSON. Parallel splits that out into the Task API, which gives you nine processor tiers from $5 to $2,400 per 1,000 runs and attaches a Basis to every field: citations, reasoning, source excerpts, and a confidence rating (low, medium, or high). That is more surface area to learn and more granular control over what you spend per task.

Things you gain that Exa has no equivalent for: a Fetch Policy that forces live crawling per request, Entity Search for real-time company and people lookup at $5 per 1,000, and the OpenAI-compatible Responses API.

## **The code change**

### before: exa

```python
from exa_py import Exa

exa = Exa(os.environ["EXA_API_KEY"])

result = exa.search(
    "latest developments in LLM retrieval",
    type="instant",
    num_results=10,
    contents={"highlights": True},
)
```

### after: parallel

```python
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

search = client.search(
    objective="find the latest developments in LLM retrieval",
    search_queries=["LLM retrieval developments", "retrieval augmented generation advances"],
    mode="turbo",
)
```

## **Rate limits**

Exa defaults to 10 requests per second on search and 100 on contents, with 50 concurrent Agent runs. Parallel defaults to 600 requests per minute on Search, Extract, and Entity Search, 300 on Monitor, and 25 per hour on FindAll runs, with GET polling excluded and custom limits available on enterprise plans. Parallel is SOC 2 Type II certified and offers a Data Processing Addendum. Under the standard [Customer Terms](https://parallel.ai/customer-terms), Parallel may use inputs and outputs, not linked to any individual, to train and improve the models behind its services. Enterprise plans with zero data retention exclude that use.

## **Get started**

Map Instant to Turbo first, since that is the pairing where the price gap is largest and the behaviour closest, and map auto and fast to Parallel's fast mode, the best fit for most agent loops. On the independent [Artificial Analysis Search Index](https://artificialanalysis.ai/agents/search-api) (December 2026 data), Parallel advanced scores 83, against 82 for both Exa auto and Exa lite. On the [Vals AI Web Search Index](https://www.vals.ai/benchmarks/web_search) (updated November 17, 2026), with GPT-5.6 Sol on both, Parallel Advanced scored 48.3% at $2.27 per task against 45.2% for Exa at $18.97, and on [Openbenchmarks' multi-turn company search board](https://openbenchmarks.com/multi-turn-company-search) Parallel Basic scored 46.5 F1 from search results alone against 45.4 for Exa Deep. Run both against a sample of production queries before switching anything. The $5 monthly free credit covers 5,000 Turbo searches. Move semantic-heavy queries last, and check those specifically, because neural retrieval is the one place Exa does something structurally different.

**Related reading: **[Exa vs. Parallel](https://parallel.ai/compare/exa-vs-parallel) / [Switching from Tavily](https://parallel.ai/articles/tavily-to-parallel-search-api) / [Switching from OpenAI web search](https://parallel.ai/articles/openai-to-parallel-search-api) / [The best Exa alternatives](https://parallel.ai/articles/exa-alternatives).
