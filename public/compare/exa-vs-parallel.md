1. [Compare](/ai/compare)
2. /
3. Parallel vs. Exa

# Parallel vs. Exa

Parallel and Exa both run their own web index for AI agents. Choose Parallel for search at $1 per 1,000 requests against $4 on Exa Lite, multi-step research, and citations on every research field. Choose Exa for $2 monitoring, inline summaries, subpage crawling, and people or company lists with several filters.

[Start building for free](https://platform.parallel.ai/) 

[Artificial Analysis Search Index, December 2026: 83 vs. 82](#accuracy) [Search, per 1,000 requests: $1 vs. $4](#cost) [BrowseComp, July 2026: 51% vs. 33.7%](#accuracy) [Search latency, BrowseComp p50, July 2026: 216ms vs. 361ms](#performance)

Last updated December 23, 2026

Trusted by

* Harvey
* Pfizer
* Dropbox
* Modal
* Opendoor
* Attio
* Granola
* Manus

* [At a glance](#at-a-glance)
* [Which to choose](#decision)
* [Accuracy](#accuracy)
* [Why results differ](#why-results-differ)
* [Cost](#cost)
* [Features](#features)
* [Use cases](#use-cases)
* [Prices](#exa-pricing)
* [Switching](#migration)
* [FAQ](#faq)

## Parallel vs. Exa at a glance

List prices and documented capabilities checked December 22, 2026\. Each benchmark row carries its own date.

__Parallel and Exa compared at a glance__
| Dimension                                              | Parallel                                                                                  | Exa                                                           |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Artificial Analysis Search Index, December 2026        | 83 (Advanced), 82 (Fast) (Leads)                                                          | 82 (Auto), 82 (Lite)                                          |
| Search list price, per 1,000 requests                  | $1 (Turbo or Fast) (Leads)                                                                | $4 on Lite, $7 on Auto                                        |
| Multi-step research (BrowseComp), Parallel’s 2026 runs | 51% (Turbo, July); 91% (Task Core, August) (Leads)                                        | 33.7% (Instant, July); 78% (Agent Max, August)                |
| Field-level citations on agentic runs                  | Research Basis on Task, FindAll, and Monitor: URL, excerpt, reasoning, confidence (Leads) | Grounding when a run emits it                                 |
| Batch research orchestration                           | Task Groups over reusable Task Specs (Leads)                                              | No documented equivalent                                      |
| Change monitoring, per 1,000 executions                | $3 to $25, event stream plus snapshot value diffs                                         | $2, recurring deduplicated search (Leads)                     |
| People and company search                              | Entity Search for quick lists, FindAll for verified ones                                  | Company and People Search, Websets for verified lists (Leads) |
| Framework ecosystem                                    | Vercel AI SDK, n8n, LangChain, LlamaIndex, and more                                       | LangChain, LlamaIndex, CrewAI, and 25+ more (Leads)           |

Sources: [Artificial Analysis search API benchmark](https://artificialanalysis.ai/agents/search-api), [Parallel pricing](https://parallel.ai/pricing), [Parallel Search Turbo benchmark run](https://parallel.ai/blog/parallel-search-turbo), [Parallel benchmarks, August and September 2026](https://parallel.ai/benchmarks), [Research Basis docs](https://docs.parallel.ai/task-api/guides/access-research-basis), [Parallel Responses docs](https://docs.parallel.ai/responses-api/responses-quickstart), [Parallel Task docs](https://docs.parallel.ai/task-api/task-quickstart), [Parallel FindAll docs](https://docs.parallel.ai/findall-api/findall-quickstart), [Parallel Entity Search docs](https://docs.parallel.ai/findall-api/entity-search)

### Independent tests: who wins which task

Results from evaluators neither company runs. A filled square marks the winner and hollow squares mark a tie. Openbenchmarks figures are from its Parallel vs. Exa page, read December 23, 2026, the day it published a new version of its company search test (100 new questions, search only). An earlier version with page fetching, now retired, favored Exa Deep, 48.2 F1 to 42.3.

__Parallel and Exa, winner by task__
| Task                                                                | Parallel                                   | Exa                                    |
| ------------------------------------------------------------------- | ------------------------------------------ | -------------------------------------- |
| Finance and legal research, GPT-5.6 Sol (Vals AI, December 2026)    | 48.3% at $2.27 per task (Advanced) (Leads) | 45.2% at $18.97 per task               |
| Company search, F1 (Openbenchmarks)                                 | 51.4 (Advanced), 50.4 (Fast)               | 51.3 (Lite), a statistical tie         |
| Company search, median cost per task (Openbenchmarks)               | $0.40 (Advanced)                           | $0.33 (Lite) (Leads)                   |
| Factual lookup accuracy (Openbenchmarks)                            | 100%                                       | 100%                                   |
| Factual lookup speed, median (Openbenchmarks)                       | 785ms (Fast)                               | 249ms (Instant) (Leads)                |
| Coding documentation tasks (Openbenchmarks)                         | 86.4% passed                               | 90.7% passed, a statistical tie        |
| People and company lists, one to five filters (Effi Flo, July 2026) | 72.6% (FindAll), 54.0% (Entity Search)     | 91.5% (Websets), 85.7% (Agent) (Leads) |

Sources: [Vals AI web search leaderboard](https://www.vals.ai/benchmarks/web%5Fsearch), [Openbenchmarks Parallel vs. Exa](https://openbenchmarks.com/web-search/parallel-vs-exa), [Effi Flo people and company search test](https://www.effiflo.com/blog/parallel-vs-exa-ai-search-recruiting)

## Exa or Parallel: which should you choose?

Match the job to the row. You can also run both and route each workload to the one that fits.

__When to choose Parallel and when to choose Exa__
| If you need                                              | Choose   | Why                                                                                                              |
| -------------------------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------- |
| High search volume at the lowest price                   | Parallel | $1 per 1,000 requests on Turbo or Fast, against $4 on Exa Lite.                                                  |
| Structured research you can audit                        | Parallel | Source URLs, excerpts, reasoning, and confidence on every output field.                                          |
| Batch enrichment or deep research over thousands of rows | Parallel | Task Groups, fixed-price processors, and 2,000 runs per minute.                                                  |
| Warehouse connectors or a terminal CLI                   | Parallel | Snowflake, BigQuery, and DuckDB connectors, plus a CLI for search, research, and monitoring.                     |
| Search held to a past date at RL volume                  | Parallel | Lookback reaches back about three years at $1 per 1,000 requests, through sales.                                 |
| Recurring web monitors at the lowest price               | Exa      | $2 per 1,000 executions, against $3 to $25.                                                                      |
| LLM summaries inside search results                      | Exa      | Returned inline for an extra $1 per 1,000 pages. Parallel returns ranked excerpts.                               |
| Subpage crawling or a prebuilt framework wrapper         | Exa      | Contents crawls subpages, and Exa ships 25+ framework integrations.                                              |
| People or company lists with three or more filters       | Exa      | 91.5% of Websets results matched the brief, against 72.6% for FindAll, in Effi Flo’s July 2026 test.             |
| Point-in-time search over a very long history            | Exa      | Enterprise plans can query all of Exa’s stored history, for work such as coding evals on years of pull requests. |

## Parallel vs. Exa accuracy: benchmark results

On the Artificial Analysis Search Index (December 10, 2026 data), Parallel Advanced scores 83, including the highest AA-Omniscience score of any product (74), compared with 82 for both Exa Auto and Exa Lite. Parallel Fast scores 82.

Vals AI tests finance and legal agents on the same model and harness (updated December 16, 2026). Holding GPT-5.6 Sol constant across both providers, Parallel Advanced scored 48.3% at $2.27 per task against 45.2% for Exa at $18.97\. Each provider’s highest entry used a different model: 57.5% at $2.27 for Parallel Fast with Claude Opus 5.5, and 48.5% at $3.48 for Exa Auto with Claude Fable 5.

Two other independent boards narrow the gap. Openbenchmarks’ December 23 company search board puts Parallel Advanced (51.4 F1), Exa Lite (51.3), and Parallel Fast (50.4) in a statistical tie, with Exa Lite the cheapest of the three at $0.33 per task. On its October version, Exa Deep pulled ahead once the agent fetched pages (48.2 to 42.3). On AIMultiple’s November 10 benchmark (120 questions), Parallel Advanced hit 87.0% and Exa Fast 82.6% with overlapping confidence intervals. Parallel Fast scored 79.7% at a third of the cost per correct answer ($0.0063 vs. $0.0193), though Exa Fast had lower median API latency (0.47s vs. 0.78s).

In Parallel’s July 2026 run, the two sat close on single-hop SimpleQA (91% to 89.3%) and split on multi-hop BrowseComp: 51% for Parallel Turbo against 33.7% for Exa Instant, with OpenAI Web Search at 57.7%. Teams running professional research at [Harvey](/ai/blog/case-study-harvey) and [Kepler](/ai/blog/case-study-kepler) built on Parallel for those multi-step chains.

Newer Parallel runs use stronger agents. In the August 26 deep research run (100 BrowseComp questions), Task Core scored 91% at $25 per 1,000 questions and Task Lite 88% at $5, against 78% at $1,043.50 for Exa Agent Max. In the September 9 search run, Parallel Advanced led Exa Auto on BrowseComp (74% to 70%), SimpleQA Verified (97% to 91%), and WideSearch (57.6 to 55.9). With a smaller agent, Exa Auto led Parallel Fast on WideSearch, 53.0 to 45.5.

Sources: [Artificial Analysis search API benchmark](https://artificialanalysis.ai/agents/search-api), [Parallel Search Turbo benchmark run](https://parallel.ai/blog/parallel-search-turbo), [Parallel benchmarks, August and September 2026](https://parallel.ai/benchmarks), [Openbenchmarks multi-turn company search](https://openbenchmarks.com/multi-turn-company-search), [Vals AI web search leaderboard](https://www.vals.ai/benchmarks/web%5Fsearch), [Parallel Task docs](https://docs.parallel.ai/task-api/task-quickstart), [Harvey case study](https://parallel.ai/blog/case-study-harvey), [Kepler case study](https://parallel.ai/blog/case-study-kepler), [AIMultiple agentic search benchmark](https://aimultiple.com/agentic-search)

+17.3 points on BrowseComp, Turbo against Instant

Artificial Analysis Search Index

Higher is better

Parallel: 83 (Advanced)

Exa: 82 (Auto)

Vals AI web search leaderboard, same GPT-5.6 Sol model

Higher is better

Parallel: 48.3% (Advanced)

Exa: 45.2%

BrowseComp, agentic multi-hop

Higher is better

Parallel: 51%

Exa: 33.7%

SimpleQA, single-hop factual

Higher is better

Parallel: 91%

Exa: 89.3%

Artificial Analysis: Search Index data dated November 19, 2026 (Parallel) and December 9 to 10, 2026 (Exa), fixed GPT-5.6 Luna (medium) agent, mean of DeepSearchQA F1, BrowseComp, and AA-Omniscience on a 0 to 100 scale. Vals AI: leaderboard updated December 16, 2026, 450 finance and 208 legal tasks, GPT-5.6 Sol with each search tool. BrowseComp and SimpleQA: Parallel-run eval, July 2026, all 1,266 BrowseComp questions, GPT-5.4 agent and grader, up to 20 calls, Parallel Turbo vs. Exa Instant. August and September 2026 runs: Parallel-run evals on 50 to 100 questions, costs per 1,000 questions. AIMultiple gave Parallel’s agent Extract while Exa ran search with highlights only. Exa publishes its own runs with different configurations.

Reproduce on your own queries[parallel-search-evals](https://github.com/parallel-web/parallel-search-evals)

Run our MIT-licensed benchmark harness on DeepSearchQA and HLE using your own dataset files and API keys to inspect answers, scores, and costs.

## Why Exa’s benchmark numbers differ

Exa publishes its own comparison, updated December 13, 2026, that puts Exa ahead of Parallel on FRAMES, SealQA, and SealQA-Hard. On FRAMES it reports 0.46 for Exa Auto against 0.295 for Parallel Advanced, and on SealQA 0.27 against 0.135\. Those results and the ones above measure different things.

The setups differ. Exa describes scoring each API configuration against a dataset’s answers and pairs tiers by latency: Lite with Parallel Basic, Auto with Parallel Advanced. Artificial Analysis, Vals AI, and Parallel’s own runs score a full agent that can search many times before it answers, which is closer to how an agent uses a search API.

The datasets and dates differ too. Exa ran its tests from July 8 to 24, 2026\. Parallel’s [current benchmarks](/ai/benchmarks) cover BrowseComp, SimpleQA Verified, WideSearch, and DeepSearchQA, and do not include FRAMES or SealQA, so there is no like-for-like Parallel score to set beside Exa’s on those two.

Exa also cites 58% on BrowseComp for Parallel’s Ultra8x processor against 74% for Exa Agent High. In Parallel’s August 26 run, Task Lite scored 88% and Task Ultra4x 94%, against 78% for Exa Agent Max. Both companies run these tests on their own products, so weigh the independent boards first and run the open-source harness on your own questions.

Sources: [Parallel benchmarks, August and September 2026](https://parallel.ai/benchmarks), [Artificial Analysis search API benchmark](https://artificialanalysis.ai/agents/search-api), [Vals AI web search leaderboard](https://www.vals.ai/benchmarks/web%5Fsearch), [parallel-search-evals on GitHub](https://github.com/parallel-web/parallel-search-evals)

## Parallel vs. Exa pricing: $1 vs. $4 per 1,000 searches

Parallel Turbo and Fast list at $1 per 1,000 searches against $4 for Exa Lite and $7 for Exa Auto. Exa wins on scheduled monitoring at $2 per 1,000 executions versus $3 to $25 on Parallel.

Because an agent fans one prompt into many retrieval calls, the per-search gap compounds quickly. Parallel prices each mode separately so you can route broad sweeps to $1 tiers and save $5 tiers for harder lookups. [Nooks](/ai/blog/case-study-nooks) cut its web search spend 70.5% after switching.

Artificial Analysis measured search spend per 1,000 benchmark tasks at $4.63 for Parallel Fast and $23.00 for Parallel Advanced (November 19, 2026), compared with $23.26 for Exa Lite and $41.12 for Exa Auto (December 2026). Including model tokens, 1,000 Parallel Fast tasks cost $14.03 against $31.55 on Exa Lite.

Sources: [Parallel pricing](https://parallel.ai/pricing), [Parallel Monitor docs](https://docs.parallel.ai/monitor-api/monitor-quickstart), [Artificial Analysis search API benchmark](https://artificialanalysis.ai/agents/search-api), [Nooks case study](https://parallel.ai/blog/case-study-nooks)

4× lower list price per 1,000 searches than Exa Lite

Search, per 1,000 requests

Lower is better

Parallel: $1

Exa: $4 (Lite)

Monitoring, per 1,000 executions

Lower is better

Parallel: $3 to $25

Exa: $2

Artificial Analysis search spend per 1,000 tasks

Lower is better

Parallel: $4.63 (Fast)

Exa: $23.26 (Lite)

Published list prices, December 22, 2026\. Exa Lite includes up to 10 results at $4 per 1,000 and charges $1 per 1,000 per extra result. Artificial Analysis row shows search spend only: Parallel Fast (November 19, 2026) against Exa Lite (December 9, 2026). Enterprise pricing differs on both platforms.

## Parallel vs. Exa features compared

Pricing, capabilities, performance, integrations, and compliance side by side.

### Pricing and billing

Neither platform requires a monthly subscription. Exa draws every product, including Websets, from prepaid credits and bills Contents per content type.

__Pricing and billing: Parallel compared with Exa__
| Feature                          | Parallel                                        | Exa                                                                  |
| -------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------- |
| Search, per 1,000 requests       | $1 Turbo or Fast, $5 Basic or Advanced (Leads)  | $4 Lite, $7 Auto, $12 Deep                                           |
| Results included                 | 10, then $1 per 1,000 per extra result          | 10, then $1 per 1,000 per extra result                               |
| Extraction, per 1,000            | $1 per URL, excerpts and full markdown included | $1 per page, per content type                                        |
| Deep research, per 1,000 runs    | $5 to $2,400 across 9 fixed-price processors    | $12–$1,000, plus search tool calls and enrichment                    |
| Monitoring, per 1,000 executions | $3 to $25                                       | $2, plus $1 per 1,000 results above 10 (Leads)                       |
| Pricing model                    | Pay per request per 1,000                       | Prepaid credits per 1,000; Websets usage-based from the same credits |
| Free tier                        | Up to $80 at signup, plus $5 every month        | $10 every month, plus a one-time $10 onboarding bonus                |

Sources: [Parallel pricing](https://parallel.ai/pricing), [Parallel pricing docs](https://docs.parallel.ai/getting-started/pricing)

### Core capabilities

Both cover search, extraction, research, and monitoring. Both also search the web as of a past date. Both accept a plain-language objective with a query. Parallel adds per-field Research Basis citations and batch Task Groups, while Exa adds inline LLM summaries and subpage crawling.

__Core capabilities: Parallel compared with Exa__
| Feature                       | Parallel                                                                                                                          | Exa                                                                                                                             |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Search input                  | An objective plus up to five keyword queries                                                                                      | One query plus an optional objective; deep tiers accept additional queries                                                      |
| Citations on agentic runs     | Research Basis per field on Task, FindAll, and Monitor, with calibrated confidence (Leads)                                        | Grounding on text or fields when a run emits it                                                                                 |
| Sources on search and extract | Ranked pages and excerpts with source URLs, no Basis                                                                              | Results and contents with source URLs and highlights                                                                            |
| AI summaries in search        | Not offered; Search returns ranked excerpts                                                                                       | LLM summaries available at extra cost (Leads)                                                                                   |
| Research tiers                | 9 fixed-price Task processors, Lite through Ultra8x                                                                               | 5 fixed effort levels, plus metered auto and ultra modes                                                                        |
| Batch orchestration           | Task Groups with group status and bulk retrieval (Leads)                                                                          | Not documented                                                                                                                  |
| Monitoring model              | Event stream, plus snapshot diffs on structured values                                                                            | Recurring search, deduplicated, delivered by webhook                                                                            |
| People and company lists      | Entity Search: ranked matches in seconds, not checked against every filter. FindAll: each match verified and cited, takes minutes | Company and People Search in seconds; Websets for verified lists                                                                |
| Profile shape                 | The fields you ask for, to your own schema                                                                                        | Fixed profile records from its own indexes                                                                                      |
| Content type filters          | Entity Search API for specialized people and company search; additional types via natural language                                | Company, people, news, papers, financial reports at query time                                                                  |
| Point-in-time search          | Lookback: as\_of on Search and Extract, about 3 years of history, $1 per 1,000 requests through sales                             | Snapshot: snapshotAsOf on Search and Contents at standard prices, last 8 months on paid plans, all stored history on Enterprise |
| Site crawl and map            | Crawler is internal to the index, not an endpoint                                                                                 | Subpage crawling within Contents (Leads)                                                                                        |

Sources: [Parallel Search docs](https://docs.parallel.ai/search/search-quickstart), [Parallel Extract docs](https://docs.parallel.ai/extract/extract-quickstart), [Parallel FindAll docs](https://docs.parallel.ai/findall-api/findall-quickstart), [Parallel Entity Search docs](https://docs.parallel.ai/findall-api/entity-search), [Parallel Monitor docs](https://docs.parallel.ai/monitor-api/monitor-quickstart), [Parallel Lookback docs](https://docs.parallel.ai/search/lookback)

### Performance and scale

Exa lists about 200ms for Lite and 1s for Auto. In Parallel’s July 2026 run from us-central, Turbo averaged 216 to 240ms p50 across five suites against 335 to 361ms for Exa Instant (now legacy). Parallel also allows higher concurrent research throughput.

__Performance and scale: Parallel compared with Exa__
| Feature                                          | Parallel                                     | Exa                                                         |
| ------------------------------------------------ | -------------------------------------------- | ----------------------------------------------------------- |
| Search latency, advertised                       | 200ms p50 (Turbo)                            | \~200ms Lite, \~1s Auto, 4 to 15s Deep                      |
| Search latency, measured p50                     | 216–240ms (Turbo) across five suites (Leads) | 335–361ms (Instant) across the same five suites             |
| Artificial Analysis time per task, December 2026 | 14.7s (Fast)                                 | 13.3s (Lite) (Leads)                                        |
| Own web index                                    | Yes                                          | Yes                                                         |
| Search rate limit                                | 600 RPM (10 QPS)                             | 10 QPS free, 25 QPS pay-as-you-go, 50 QPS on Growth (Leads) |
| Research rate limit                              | 2,000 RPM (Leads)                            | 12 new Agent runs a second on pay-as-you-go, 50 active      |

Sources: [Parallel Search Turbo benchmark run](https://parallel.ai/blog/parallel-search-turbo), [Artificial Analysis search API benchmark](https://artificialanalysis.ai/agents/search-api), [Parallel rate limits](https://docs.parallel.ai/getting-started/rate-limits)

### Integrations and ecosystem

Exa ships prebuilt wrappers for 25+ agent frameworks. Parallel focuses on OpenAI-compatible Responses, a CLI, a free keyless MCP server, and warehouse connectors.

__Integrations and ecosystem: Parallel compared with Exa__
| Feature                 | Parallel                                                                           | Exa                                                            |
| ----------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| SDKs                    | Python and TypeScript                                                              | Python and TypeScript                                          |
| CLI                     | Search, extraction, research, enrichment, and monitoring from the terminal (Leads) | Not documented                                                 |
| Framework coverage      | Vercel AI SDK, n8n, LangChain, LlamaIndex, and more                                | LangChain, LlamaIndex, CrewAI, Vercel AI SDK, 25+ more (Leads) |
| MCP                     | Free keyless hosted server, plus Parallel Skills (Leads)                           | MCP and Websets MCP; Agent and Connect in MCP                  |
| OpenAI-compatible route | Synchronous Responses API with streaming and follow-ups                            | /responses maps to the asynchronous Agent API                  |
| Warehouse connectors    | Snowflake, BigQuery, DuckDB                                                        | Exa Connect premium data partners                              |
| Agent-native payments   | x402                                                                               | x402                                                           |

Sources: [Parallel Responses docs](https://docs.parallel.ai/responses-api/responses-quickstart), [Parallel MCP docs](https://docs.parallel.ai/integrations/mcp/quickstart), [Parallel CLI docs](https://docs.parallel.ai/integrations/cli)

### Security, compliance, and EU residency

Both hold SOC 2 Type II, HIPAA compliance, and SSO. Zero data retention is an Enterprise option on Parallel and comes with Growth and Enterprise on Exa. Both also offer EU data residency for search: Parallel lets all customers use its eu.parallel.ai endpoint with their existing API key. It serves Search (turbo, fast, and basic modes, up to 20 results from the EU index) and Extract (fast mode, up to 20 URLs) in the EU without retaining content. Search makes no live fetches. Extract can fetch pages live. Advanced mode is unavailable for both APIs. Results and pricing match the default endpoint. Extract sends only the URL to Parallel’s page cache outside the EU without saving it, other APIs return an error instead of forwarding to the US, and content-free billing, metrics, and edge logs go to the US. Exa added EU residency in AWS Stockholm on November 13, 2026 (checked November 22, 2026) for auto/lite Search and Contents on a sales-provisioned EU team with default ZDR, excluding Agents, Websets, and Monitors. See our [EU search APIs guide](/ai/articles/best-web-search-apis-eu-data-residency).

__Security, compliance, and EU residency: Parallel compared with Exa__
| Feature               | Parallel                                       | Exa                                             |
| --------------------- | ---------------------------------------------- | ----------------------------------------------- |
| SOC 2 Type II         | Yes                                            | Yes                                             |
| Zero data retention   | Enterprise                                     | Growth and Enterprise                           |
| HIPAA compliance      | Yes                                            | Yes                                             |
| SSO and DPA           | Yes                                            | Yes                                             |
| Published SLA numbers | Enterprise contract only                       | Enterprise contract only                        |
| EU data residency     | Search (turbo, fast, basic) and Extract (fast) | Search (auto, lite) and Contents, on an EU team |

Sources: [Parallel pricing](https://parallel.ai/pricing), [Parallel Trust Center](https://trust.parallel.ai), [Parallel privacy policy](https://parallel.ai/privacy-policy), [Parallel guide to EU search APIs](https://parallel.ai/articles/best-web-search-apis-eu-data-residency)

## Parallel vs. Exa by use case

Where each one fits, with the numbers behind it. Exa has the stronger case on the last three.

### High-volume agent search

One prompt can fan out into dozens of searches, so the unit price sets the bill. Parallel Turbo and Fast cost $1 per 1,000 requests. On Artificial Analysis, 1,000 benchmark tasks used $4.63 of search on Parallel Fast (November 2026 data).

**How Exa compares:** Lite costs $4 per 1,000 and Auto $7\. The same 1,000 tasks used $23.26 of search on Exa Lite (December 2026 data), and Lite finished each task about a second sooner, 13.3s to 14.7s.

### Multi-step research

Parallel’s Task API plans and runs the research loop for you at a fixed price per run, from $5 to $2,400 per 1,000\. In Parallel’s August 2026 run, Task Core answered 91% of 100 BrowseComp questions at $25 per 1,000\. An engineering lead who uses both told [Sacra](https://sacra.com/research/ex-employee-exa-ai-data-pipelines/) in February 2026 that “Parallel is better at doing agentic runs.”

**How Exa compares:** Exa Agent runs research at fixed effort levels from $12 to $1,000 per 1,000 runs, and Exa Agent Max scored 78% in the same August run. The engineer quoted above rated the two about even on plain search and used Exa where a job needed thousands of results.

### Research you have to audit

Task, FindAll, and Monitor attach a Research Basis to every output field: source URLs, excerpts, reasoning, and a confidence level. A reviewer can check one cell without rereading the whole report.

**How Exa compares:** Exa returns grounding with citations and confidence on structured deep search, and on Agent runs when the run produces it.

### Web monitoring

Parallel Monitor sends an event stream and can diff structured values between snapshots, at $3 to $25 per 1,000 executions.

**How Exa compares:** Exa Monitors cost $2 per 1,000 requests and deliver recurring, deduplicated search results by webhook. For simple recurring searches, Exa is cheaper.

### People and company search

Entity Search returns a ranked list in seconds and suits briefs with one or two filters. FindAll checks each candidate against your conditions and cites the match, which takes minutes and costs more.

**How Exa compares:** Exa did better on harder briefs. In [Effi Flo’s July 2026 test](https://www.effiflo.com/blog/parallel-vs-exa-ai-search-recruiting) of 849 results, 91.5% of the names Exa Websets returned matched the brief and 85.7% of Exa Agent’s, against 72.6% for FindAll and 54.0% for Entity Search. Entity Search scored 88% or better with one or two filters, then fell to 8% on people searches with three.

### Academic papers and bulk results

Parallel Search covers papers through general web search, returns up to 20 results per call, and has no publication category.

**How Exa compares:** Exa has a publication category over an index it puts at hundreds of millions of works, and returns up to 100 results per search. On its own 1,472-query test, Exa reports 86.4% recall against 50.0% for Parallel Advanced.

## Exa pricing explained

Exa bills pay-as-you-go from prepaid credits with no subscription or minimum. Search costs $4 per 1,000 requests on Lite and $7 on Auto, including up to 10 results with page text and highlights. Every account gets $10 in monthly credits plus a $10 onboarding bonus with no card required.

__Exa list prices by endpoint and search type__
| Endpoint or type                | List price      | Billed per                    | Notes                                             |
| ------------------------------- | --------------- | ----------------------------- | ------------------------------------------------- |
| Search, lite                    | $4              | 1,000 requests                | Up to 10 results, cached content only             |
| Search, auto (default)          | $7              | 1,000 requests                | Up to 10 results                                  |
| Search, deep-lite or deep       | $12             | 1,000 requests                | Multi-step search with structured output          |
| Search, deep-reasoning (legacy) | $15             | 1,000 requests                | Exa points new work to deep or Agent              |
| Extra results above 10          | $1              | 1,000 results                 | Search and Monitors                               |
| AI page summaries               | $1              | 1,000 pages                   | Not available on lite                             |
| Contents                        | $1              | 1,000 pages, per content type | Text, highlights, and summary bill separately     |
| Answer                          | $5              | 1,000 requests                | LLM answer with citations                         |
| Monitors                        | $2              | 1,000 requests                | Down from $15 on October 29, 2026                 |
| Agent                           | $0.012 to $1.00 | Run, at a fixed effort        | Metered auto effort caps at $5 per run by default |

Base rates as Exa lists them. Enterprise pricing is custom.

Legacy instant and fast types still run at $4 and $7 while Exa steers new traffic to lite and auto. The free Starter plan allows 10 search requests per second, and pay-as-you-go allows 25, rising to 50 for 90 days after buying $1,000 in credits within 30 days. The Growth plan, billed annually upfront, includes 50 requests per second and zero data retention.

Parallel bills per request with no credit prepay: $1 per 1,000 on Turbo or Fast and $5 on Basic or Advanced, with 10 results included. New accounts receive up to $80 at signup plus $5 each month. For other options beyond these two, see [Exa alternatives](/ai/articles/exa-alternatives).

Sources: [exa.ai/pricing](https://exa.ai/pricing), [exa.ai/docs/changelog](https://exa.ai/docs/changelog), [exa.ai/docs/admin/billing](https://exa.ai/docs/admin/billing), [parallel.ai/pricing](https://parallel.ai/pricing), [docs.parallel.ai/getting-started/pricing](https://docs.parallel.ai/getting-started/pricing), checked December 22, 2026.

## What does Parallel do?

Parallel is one developer platform covering search, extraction, research, entity discovery, and monitoring. On the agentic endpoints, every field comes back with a citation and a confidence score.

## Switching from Exa to Parallel

Exa’s Search, Contents, Agent, and Monitors map directly to Parallel endpoints. Answer and Websets land near Responses and FindAll with different schemas, so port the core four first.

[Start your migration](https://platform.parallel.ai/) [Talk to our team](https://contact.parallel.ai/)

1. 01  
### Map the four core endpoints  
Exa Search becomes Parallel Search, Contents becomes Extract, Agent becomes Task, and Monitors becomes Monitor. Exa retired /research and deprecated findSimilar, so move those calls to Task and objective-led Search.
2. 02  
### Swap the client and add an objective  
Both ship Python and TypeScript SDKs plus OpenAI-compatible Responses routes. Pass a plain-language objective alongside your keyword queries so Parallel ranks and trims excerpts for your task.
3. 03  
### Run both on your own query mix  
New accounts receive up to $80 at signup plus $5 a month, enough to shadow-test your production queries before cutting over.

### Exa Search parameters in Parallel

__Exa Search parameters in Parallel__
| Exa                                | Parallel                                      | What changes                                                                                 |
| ---------------------------------- | --------------------------------------------- | -------------------------------------------------------------------------------------------- |
| query                              | search\_queries                               | Send two or three short keyword queries instead of one. At least one is required.            |
| objective                          | objective                                     | Same idea on both: the goal behind the search, in plain language.                            |
| type                               | mode                                          | lite maps to turbo or fast, and auto to basic or advanced. Move deep to the Task API.        |
| numResults                         | advanced\_settings.max\_results               | Defaults to 10 on both. Parallel caps at 20, Exa at 100.                                     |
| includeDomains, excludeDomains     | advanced\_settings.source\_policy             | Use include\_domains and exclude\_domains, up to 200 entries combined.                       |
| startPublishedDate                 | advanced\_settings.source\_policy.after\_date | A date in YYYY-MM-DD form.                                                                   |
| endPublishedDate                   | No direct equivalent                          | State the date range in the objective, or use Lookback for a fixed past date.                |
| category                           | No direct equivalent                          | Name the content type in the objective. For company or people, use Entity Search or FindAll. |
| userLocation                       | advanced\_settings.location                   | A two-letter country code.                                                                   |
| contents.highlights, contents.text | Included in every result                      | Set max\_chars\_total to size the excerpts. Use Extract for a full page.                     |

### Before (Exa) (Python: Exa Search to Parallel Search)

```python
import os
from exa_py import Exa

exa = Exa(os.environ["EXA_API_KEY"])

result = exa.search(
    "latest developments in LLM retrieval",
    type="lite",
    num_results=10,
    contents={"highlights": True},
)
```

### After (Parallel) (Python: Exa Search to Parallel Search)

```python
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

search = client.search(
    objective="Find the latest developments in LLM retrieval",
    search_queries=["LLM retrieval developments", "RAG advances"],
    mode="fast",
    advanced_settings={"max_results": 10},
)
```

## Parallel vs. Exa FAQ

* **Is Parallel better than Exa?**  
For multi-step research and search cost, yes. Parallel Search outscores Exa on Artificial Analysis (December 2026) at 83 to 82, starts at $1 per 1,000 requests against $4 on Exa Lite, and returns per-field citations and confidence on Task runs. Exa wins on $2 monitoring, subpage crawling, and framework wrappers.
* **Is Parallel more accurate than Exa?**  
On most agent benchmarks, by a varying margin. Parallel Advanced leads Exa 83 to 82 on Artificial Analysis (December 2026) and 48.3% to 45.2% on Vals AI with the same model (December 2026). Openbenchmarks (read December 2026) ties them on factual lookup, coding documentation, and company search (51.4 F1 to 51.3).
* **Is Parallel faster than Exa?**  
It depends on the test. In Parallel’s July 2026 run, Turbo returned in 216 to 240ms p50 against 335 to 361ms for Exa Instant. Openbenchmarks measured Exa Instant at 249ms and Parallel Fast at 785ms on factual lookups (read December 23, 2026). Exa lists about 200ms for Lite. Measure both from your own region.
* **Is Parallel cheaper than Exa?**  
Yes, on search: $1 per 1,000 requests on Turbo or Fast against $4 on Exa Lite and $7 on Exa Auto. Exa is cheaper on monitoring at $2 per 1,000 executions against $3 to $25\. Deep research pricing overlaps across tiers, so compare the specific processor or effort level you need.
* **Why do Exa’s benchmarks differ from Parallel’s?**  
They test different things. Exa’s comparison (updated December 13, 2026) scores API configurations on FRAMES and SealQA, paired by latency. Parallel’s runs score a full agent on BrowseComp, SimpleQA Verified, WideSearch, and DeepSearchQA. Each company tests its own product, so check the independent boards and your own queries.
* **Can Parallel search for people or companies?**  
Yes. Entity Search returns ranked people or companies in seconds, and FindAll verifies each match against your conditions with citations. For briefs with three or more filters, Exa Websets did better in Effi Flo’s July 2026 test, 91.5% accurate to 72.6% for FindAll. See [Exa Websets compared with FindAll](/articles/exa-vs-parallel-findall).
* **Does Parallel have an equivalent to Exa Agent?**  
Yes, the Task API. It runs multi-step research to your schema at a fixed price, from $5 per 1,000 runs on Lite to $2,400 on Ultra8x, with citations and confidence on every field. In Parallel’s August 2026 run on 100 BrowseComp questions, Task Core scored 91% and Exa Agent Max 78%.
* **Is Parallel a good Exa alternative?**  
Yes, if you mainly use Exa’s Search, Contents, Agent, or Monitors, which all have a Parallel counterpart. Search starts at $1 per 1,000 requests. Stay with Exa if you depend on subpage crawling, inline summaries, or Websets for multi-filter lists. Our [Exa alternatives guide](/articles/exa-alternatives) covers other providers.
* **Who are Exa’s competitors?**  
Parallel, [Tavily](/compare/tavily-vs-parallel), [Brave Search API](/compare/brave-vs-parallel), [Perplexity](/compare/perplexity-vs-parallel), and [Firecrawl](/compare/firecrawl-vs-parallel) all sell web search to AI developers. [SerpApi](/compare/serpapi-vs-parallel) returns parsed search engine results pages instead of page content.
* **Who owns Exa?**  
Exa is a private company in San Francisco. Will Bryk, its CEO, and Jeff Wang founded it in 2021 as Metaphor and renamed it Exa in 2024\. Its investors include Menlo Ventures, Andreessen Horowitz, Benchmark, Lightspeed, and Y Combinator.
* **Is Parallel free?**  
You can start free. New accounts receive up to $80 in credits at signup plus $5 every month, which covers 5,000 Turbo or Fast searches a month. The hosted Parallel MCP server is also free to use without an API key. After that, search costs from $1 per 1,000 requests.
* **What does Exa Search do?**  
Exa finds web pages for AI apps from its own index and returns page text and highlights for a model to read. Lite suits high-volume calls, Auto is the default, and Deep runs multi-step search with structured output. See [Exa alternatives](/articles/exa-alternatives) or [Parallel MCP vs. Exa MCP](/articles/parallel-search-mcp-vs-exa-mcp).
* **Is Exa Search free?**  
Up to a monthly credit limit. Every Exa account includes $10 in credits each month plus a one-time $10 onboarding bonus with no card required, covering about 2,500 Lite or 1,400 Auto searches a month at 10 requests per second. Exa also runs startup and education grants.
* **How much does Exa Search cost?**  
Lite costs $4 per 1,000 requests and Auto $7, each with up to 10 results plus text and highlights. Deep costs $12, and extra results above 10 or AI page summaries add $1 per 1,000\. Legacy instant and fast types still bill at $4 and $7\. Parallel Search costs $1 on Turbo or Fast and $5 on Basic or Advanced.
* **Can I migrate from Exa to Parallel?**  
Yes. Search maps to Search, Contents to Extract, Agent to Task, and Monitors to Monitor, with Python and TypeScript SDKs on both sides. Answer and Websets map approximately to Responses and FindAll. The [Exa to Parallel migration guide](/articles/exa-to-parallel-search-api) walks through each endpoint.
* **Does Parallel have citations that Exa lacks?**  
On agentic runs, yes. Task, FindAll, and Monitor attach a Research Basis to every output field with source URLs, excerpts, reasoning, and calibrated confidence. Search and Extract return source URLs without Basis. Exa Agent emits grounding when a run produces it, covering answers rather than guaranteeing provenance per field.
* **Where does Exa still win?**  
Exa Monitors cost $2 per 1,000 requests against Parallel’s $3 to $25\. Exa also adds inline AI summaries, subpage crawling inside Contents, and 25+ prebuilt framework integrations. On Openbenchmarks’ December 2026 company search the two tied on F1, and Exa Lite cost less per task, $0.33 to $0.40.
* **Do Exa and Parallel offer point-in-time search?**  
Yes. Exa Snapshot sets snapshotAsOf on Search and Contents at standard prices, covering the last 8 months on paid plans and all stored history on Enterprise. Parallel Lookback sets as\_of on Search and Extract, reaches back about three years, and costs $1 per 1,000 requests through sales. Both return only copies stored before the cutoff and rank with current signals. See [point-in-time search APIs compared](/articles/point-in-time-search-apis).
* **Does Exa offer EU data residency?**  
Yes, since November 13, 2026: Search (auto and lite) and Contents in AWS Stockholm on a sales-provisioned EU team, excluding Agent, Websets, and Monitors. Parallel offers all customers EU Search (turbo, fast, basic) and Extract (fast). Search uses the index. Only Extract fetches live. Extract sends URLs outside the EU, while content-free billing, metrics, and edge logs go to the US.

> “We evaluated multiple providers on questions our agents actually get asked. Parallel came back cheaper and was right more often on the stuff that changes. Our customers noticed before we told them anything had changed.”

Nooks, Cut web search spend 70.5% after switching to Parallel[Read the Nooks case study →](/ai/blog/case-study-nooks)

## Other Exa alternatives to compare

[View all comparisons →](/ai/compare)

* [Parallel vs. Brave](https://parallel.ai/compare/brave-vs-parallel)
* [Parallel vs. Perplexity](https://parallel.ai/compare/perplexity-vs-parallel)
* [Parallel vs. Tavily](https://parallel.ai/compare/tavily-vs-parallel)
* [Parallel vs. Firecrawl](https://parallel.ai/compare/firecrawl-vs-parallel)
* [Parallel vs. SerpApi](https://parallel.ai/compare/serpapi-vs-parallel)

For more options, read [the best Exa alternatives](/ai/articles/exa-alternatives).
