# Microsoft Web IQ vs. Parallel: web grounding APIs for AI agents compared

Microsoft Web IQ and Parallel both sell web retrieval to AI agents, but they differ on price, on what you may do with results, and on how much of the agent workflow each one covers. This guide compares their search endpoints, published benchmarks, pricing and limits, terms of use, and compliance options, and says which workloads fit each.

## TL;DR

- Microsoft Web IQ is a set of grounding APIs built on Bing's search infrastructure. It became available to all Azure customers on November 17, 2026. Its core `/web` endpoint costs $7 per 1,000 calls, and Microsoft reports a 154 ms P95 latency.
- Parallel Search costs $1 per 1,000 requests in `turbo` and `fast` modes and $5 in `basic` and `advanced`. Parallel adds Extract, Task, FindAll, and Monitor for agent workflows beyond a single search call.
- The two differ most in their terms. Web IQ results may only be used in a search experience, can't be stored beyond a single workflow, and are capped at 200 displayed characters per source. Parallel's terms limit sharing outputs across end customers and building resale databases, but they don't cap display length.
- On compliance, Web IQ is excluded from Microsoft's Data Protection Addendum and has no SLA or data-residency commitment. Parallel offers a DPA, zero data retention, a HIPAA BAA, and an uptime SLA on Scale or Enterprise plans, and EU data residency for all customers.
- Pick Web IQ if you build user-facing grounded chat inside Azure and want Microsoft billing and Bing coverage. Pick Parallel for agents that keep, process, or quote what they find, or when price per call and compliance paperwork decide it.

## What each product is

[Microsoft Web IQ](https://www.microsoft.com/en-us/webiq) is Microsoft's web search and grounding service for AI applications. Microsoft describes it as "built on twenty years of Bing search infrastructure and re-architected for an era of LLMs and multi-step agents," and says it powers grounding in Microsoft Copilot and ChatGPT. It was first announced in June 2026 and reached broad availability on November 17, 2026, when Microsoft also launched Auto, Places, Weather, and a Commerce preview. Since the Bing Search APIs retired on August 11, 2025, Web IQ is the API Microsoft points new projects to. Grounding with Bing Search remains for existing Foundry customers at $14 per 1,000 transactions, and its outputs aren't returned to developers for use elsewhere.

[Parallel](https://parallel.ai) runs its own web index and sells a suite of APIs for agents. Search returns ranked URLs with excerpts, and Extract returns page content for given URLs. Task runs multi-step research with structured output, and FindAll builds lists of entities. Monitor watches the web for new events, and Places, Shopping, Images, Flights, and Hotels return typed results. All of them are self-serve with pay-as-you-go billing.

|  | Microsoft Web IQ | Parallel |
| --- | --- | --- |
| Web search | `/web`, $7 per 1,000 | Search, $1 (`turbo`, `fast`) or $5 (`basic`, `advanced`) per 1,000 |
| Page content | `/browse`, $1 per 1,000 | Extract, $1 per 1,000 URLs |
| Multi-step retrieval in one call | `/auto` $8, `/auto` advanced $9 per 1,000 | Search `advanced`, $5 per 1,000; Task API from $5 per 1,000 runs |
| News | `/news`, $7 per 1,000 | Through Search (no separate news endpoint) |
| Images and video | `/images` and `/video`, $7 per 1,000 each | Images API, $1 or $5 per 1,000; no video endpoint |
| Places | `/places`, $7 per 1,000 (207 million places) | Places API, $1 or $5 per 1,000 |
| Shopping | Commerce, $7 per 1,000 (private preview) | Shopping API, $5 per 1,000 |
| Weather | Through Auto | Not offered |
| Research, lists, monitoring | Not offered | Task, FindAll, Monitor |
| MCP server | Yes (`api.microsoft.ai/v3/mcp`) | Yes, including a free keyless server |

## Search quality and benchmarks

Both vendors publish benchmarks, both pick their own setup, and no independent leaderboard yet includes Web IQ. As of December 7, 2026, Web IQ doesn't appear on the Artificial Analysis Search Index, Openbenchmarks, the Vals AI Web Search Index, or AIMultiple's agentic search benchmark. The numbers below are what's public, with their setups.

| Benchmark | Run by | Web IQ | Parallel | Setup notes |
| --- | --- | --- | --- | --- |
| P95 latency (Nov 8, 2026) | Microsoft | 154 ms | 2,160 ms | Mode not stated; 2,160 ms fits Parallel `advanced` (~3 s), not `turbo` (~200 ms) or `fast` (~700 ms) |
| FreshSearch freshness score (Nov 2026) | Microsoft | 87.5 (Auto), 81.2 (Web) | 82.4 | Public MIT harness; Parallel called in `advanced` mode, index only, raw question as both objective and query |
| NEEDLE accuracy (7-day mean to Dec 7, 2026) | Keenable, a competing vendor | 65% | 72% (`advanced`), 67% (`fast`), 64% (`turbo`) | Judge not validated against human graders |

Microsoft's latency number is the strongest claim in its launch, and it's credible on its face: 154 ms at P95 is fast for any search API. Its chart compares Web IQ against one Parallel configuration that runs a slower multi-hop pipeline. Parallel's `turbo` mode targets about 200 ms at the median, so a like-for-like latency comparison would test the fast modes against each other.

Microsoft's freshness benchmark is the one you can rerun, because the code is on [GitHub](https://github.com/microsoft/web-grounding-evals). In Microsoft's own results, Parallel scored 82.4 against 81.2 for Web IQ's `/web` endpoint, and Web IQ Auto led at 87.5. The harness sends Parallel the user's question unchanged as both `objective` and the only search query, without live fetching. Parallel's [evaluation guide](https://docs.parallel.ai/search/evaluating-search) recommends a goal-style objective and short keyword queries, so treat the Parallel number as a floor.

Microsoft also published a quality-versus-tokens chart over 2,850 queries comparing Web IQ with Perplexity, Parallel, Brave, and Exa. It doesn't give a table, a grader model, or the Parallel mode, so we can't restate figures from it. Parallel's own [benchmarks](https://parallel.ai/benchmarks) (SimpleQA Verified, BrowseComp, and WideSearch, run September 9, 2026) don't include Web IQ either. If you're choosing between the two, run your own queries through both with each vendor's recommended settings.

## Pricing

Web IQ bills per call through an Azure resource, and Parallel bills per request through its own platform.

|  | Microsoft Web IQ | Parallel |
| --- | --- | --- |
| Web search per 1,000 | $7 (`/web`) | $1 (`turbo`, `fast`), $5 (`basic`, `advanced`) |
| Results per call | 10 by default, up to 50 | 10 included; each extra 10 results add $0.01 per request |
| Page content per 1,000 | $1 (`/browse`) | $1 (Extract) |
| Free usage | None; Azure credits and free trials don't apply | Up to $80 in free credits plus $5 a month with a card on file; free keyless MCP server |
| How you pay | Paid Azure subscription; counts toward Azure commitments | Pay as you go; Scale plan at $1,000 a month; Enterprise contracts |
| 100,000 web searches | $700 | $100 (`fast`) or $500 (`advanced`) |

Web IQ's pricing has one advantage that doesn't show in the per-call number: spend counts toward a Microsoft Azure Consumption Commitment, and Azure discounts apply. For a company that has already committed spend to Azure, the effective cost of Web IQ can be lower than list price, and procurement may be simpler.

## Rate limits, latency, and reliability

|  | Microsoft Web IQ | Parallel |
| --- | --- | --- |
| Default rate limit | 15 queries per second per AppID (about 900 a minute); raise by support request | Search 600 a minute (Build), 3,000 a minute on Scale (excluding `turbo`); custom on Enterprise |
| Published latency | 154 ms P95 (Microsoft's benchmark) | ~200 ms `turbo` p50, ~700 ms `fast`, ~1 s `basic`, ~3 s `advanced` |
| SLA | None published (the FAQ lists no SLA, RTO, or RPO) | Uptime SLA on Enterprise |
| Content per result | Passages, up to 3,000 characters without full document access | Excerpts sized by `max_chars_total`; full page content through Extract |

Web IQ returns passages by default. Full page text, Markdown, and HTML output need "full document access," which you request through Azure support, and the Places reference says the same access is required for Places calls. Parallel's Extract returns full page content to any account.

## Terms of use

This is where the two differ most, and it matters for how you design an agent. The quotes below come from the [Web IQ Terms of Use](https://www.microsoft.com/en-us/webiq/webiq-legal) and its [FAQ](https://learn.microsoft.com/en-us/web-iq/resources/faq), and from Parallel's [Customer Terms](https://parallel.ai/customer-terms), effective November 10, 2026.

**What results can be used for.** Web IQ: "All data returned in Responses may only be used by Customer in a search experience that helps end users find and navigate to the Response's data sources," and grounding content is used "to augment the specific Application output of the model for that single query and End User." Parallel lets customers "modify, adapt, or create derivative works based on Customer Output and incorporate Customer Output... into materials that Customer provides to its End Customers," with output "primarily for the use of one End Customer."

**Storage.** Web IQ prohibits customers to "copy, store, cache, archive, or create a database of Content," except to keep it "in a transient processing state solely to the extent strictly necessary to complete a single logical request or workflow." Model summaries can be kept in a user's chat history and in internal work product such as memos and presentations. Parallel's terms say output shall not be "copied, cached, stored, or made available to other End Customers or other third parties," and they prohibit using output to "create databases, data brokerage, data selling/reselling businesses."

**Display.** Web IQ limits displayed grounding content from any single source to "the lesser of 200 characters or the maximum specified by the website owner or webmaster," requires a source link near the answer, and doesn't allow third-party ads near results. Parallel's terms set no display length.

**Training and evaluation.** Web IQ content can't be used "to train, evaluate or improve any model" or "to evaluate or improve new or existing services." Parallel's terms prohibit using output to train a language model or other machine learning model.

In practice, Web IQ is designed for one pattern: an LLM answers a user's question in a chat or assistant interface, cites short snippets, and links to sources. Agents that enrich CRM records, write reports quoting long passages, or build up a research corpus across many runs don't fit that pattern under the standard terms. Parallel's terms are written around a customer's own end users: they restrict sharing output across end customers, resale databases, and model training, but they don't limit storage to a single request or cap display length. If your use case sits near either line, have counsel read both documents.

## Compliance and data handling

|  | Microsoft Web IQ | Parallel |
| --- | --- | --- |
| Data Protection Addendum | Excluded from Microsoft's DPA | Standard [DPA](/legal/dpa) available; custom DPA on Enterprise |
| Query logging | Logged by default; Zero Query Logging by request, reviewed per use case | Hybrid zero data retention on Scale with a signed agreement; custom retention on Enterprise |
| Data residency | "None today"; no EU Data Boundary commitment | EU endpoint (`eu.parallel.ai`) for all customers: Search in `turbo`, `fast`, or `basic` mode, Extract in `fast` mode |
| HIPAA | Not covered by Microsoft's BAA | HIPAA BAA on Enterprise |
| Certifications | None listed in Web IQ docs | SOC 2 Type II on Build, Scale, and Enterprise |
| Compliance boundary | Foundry docs: data "might be sent outside the Azure compliance boundary" | Parallel's own platform |

Microsoft's terms also make both parties "independent data controllers." For regulated buyers, that and the DPA exclusion usually decide the question before latency or price comes up.

## Developer experience

Web IQ needs an Azure resource of type `microsoft.webiq/accounts`, which you then connect in the Web IQ developer portal to get an AppID. The `/web` endpoint takes a query (with `site:` operators), language, region, optional latitude and longitude, a freshness window, and up to 50 results. Requests authenticate with an API key in the `x-apikey` header or a Microsoft Entra ID token, against `api.microsoft.ai/v3`. Microsoft publishes SDKs and an MCP server that exposes `web`, `news`, `images`, `videos`, `browse`, and `places` tools, filtered to the endpoints your AppID can access.

Parallel needs an API key from [platform.parallel.ai](https://platform.parallel.ai). Python and TypeScript SDKs are available, and a hosted MCP server works with no key at all. A search call in `fast` mode:

### Parallel Search in fast mode

```python
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

search = client.search(
    mode="fast",
    objective="Find when Microsoft Web IQ became generally available and what it costs per 1,000 calls.",
    search_queries=["Microsoft Web IQ general availability", "Web IQ pricing per 1,000 calls"],
)

for result in search.results:
    print(result.title, result.url, result.publish_date)
    for excerpt in result.excerpts[:1]:
        print("  ", excerpt[:200])
```

Run on December 7, 2026, it returned Microsoft's pricing page (dated November 16), the November 17 launch post, and the Azure blog announcement, each with excerpts.

## When to use each

**Choose Microsoft Web IQ when:**

- You're building a user-facing assistant or chat product that cites sources, and the 200-character display rule fits your interface.
- Your company buys through Azure and wants web grounding to count toward an existing Azure commitment.
- You need news, video, weather, or Microsoft's places and commerce data from one vendor.
- Sub-200 ms latency on every call matters more than price per call.

**Choose Parallel when:**

- Your agent stores, processes, or quotes what it retrieves: enrichment, due diligence, reports, or monitoring.
- You need a DPA, zero data retention, EU data residency, a HIPAA BAA, or an uptime SLA.
- Price per call matters: `fast` mode is $1 per 1,000 against $7 for Web IQ's `/web`.
- You want research, list building, and monitoring APIs alongside search, or full page content without a support request.

You can also use both. Some teams ground a chat interface with one provider and run background research agents on another. The terms of each apply to its own results.

_Note: For the latest pricing, always check official documentation._

## Frequently asked questions

### Is Microsoft Web IQ the replacement for the Bing Search API?

Yes, for most new projects. The Bing Search APIs retired on August 11, 2025, and Microsoft now directs developers to Web IQ, which also powers the web search tool in Azure AI Foundry. Grounding with Bing Search still exists for existing customers at $14 per 1,000 transactions, but it doesn't return results to developers for use in other applications.

### How much does Microsoft Web IQ cost?

The `/web`, `/news`, `/images`, `/video`, and `/places` endpoints cost $7 per 1,000 calls, `/browse` costs $1, and `/auto` costs $8 ($9 in advanced mode). There's no free tier, and you need a paid Azure subscription.

### Is Web IQ faster than Parallel?

Microsoft reports a 154 ms P95 for Web IQ, and Parallel documents about 200 ms at the median for `turbo`. Microsoft's own comparison measured Parallel at 2,160 ms, which matches Parallel's slower `advanced` mode rather than its fast modes. No independent board has measured both in comparable modes yet.

### Can I store Web IQ results in a database?

Not under the standard terms. Web IQ prohibits copying, storing, caching, or building a database of results beyond what's needed to complete a single request or workflow. Model-generated summaries may be kept in a user's chat history and in internal work product.

### Does Web IQ work with non-Microsoft models?

Yes. Microsoft describes Web IQ as model-agnostic, and the terms don't restrict which LLM you ground. They do restrict how results are displayed and stored, whichever model you use.

**Related reading:** [Bing Search API alternatives](https://parallel.ai/articles/bing-api-comparison) / [How we evaluate web search APIs](https://parallel.ai/articles/how-we-evaluate-web-search-apis) / [Best free web search APIs](https://parallel.ai/articles/best-free-web-search-api)
