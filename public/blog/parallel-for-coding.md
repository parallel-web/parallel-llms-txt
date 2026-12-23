# Parallel for Coding: Pareto-frontier search for coding agents

Links: [Docs](https://docs.parallel.ai/getting-started/overview), [Contact us](https://contact.parallel.ai/)

Today we’re launching **Parallel for Coding**, an upgrade to our search index and ranking built for coding agents. Search is one of the tools coding agents use most. When a library ships a new release, an agent may need to check which arguments a function now takes or what the maintainers recommend in place of a deprecated method. Parallel finds those details in current documentation, release notes and source code and returns the most relevant excerpts from the live web first. Coding agents now get the real-time information they need without loading entire pages into their context windows. Parallel for Coding is available across all Parallel APIs, with no new plan or subscription required.

**Key takeaways:**

- **PWS-Code: Parallel holds the Pareto frontier.** PWS-Code is our new benchmark of 812 queries adapted from real search patterns we see from coding agents. Parallel Advanced had the highest accuracy of any engine we tested. Parallel Fast matched Exa Auto’s quality at 1/7 the price.
- **Parallel Advanced outperforms Exa Auto on all three tasks in Exa’s WebCode benchmark.** We used Exa’s public harness and grader without changes.
- **Multi-step tasks: Parallel Fast scored higher at one-sixth the search cost.** Across 14 multi-step coding tasks, Claude Code got 95.8% of the required facts right with Parallel Fast versus 93.7% with Exa Auto.
- **Coding agents are searching beyond code.** Monthly searches from coding agents on Parallel Search grew 11× in the last 6 months, and 75% of those queries are now about something other than code.
- Leading coding agents and builders from Replit and [others](https://parallel.ai/blog?tag=customers) already use Parallel in production.

## Defining the cost-accuracy frontier for coding

We tested five benchmarks with the same agent, questions and grader, changing only the search provider. For the WebCode benchmarks, we used Exa’s own public harness and grader with no modifications, to make more accurate comparisons. For multi-step tasks, the agent is Claude Code (Opus 5.5) with one search tool, 10 results per call and no other web access. You can find more details on the methodology below each chart.

### PWS-Code (Parallel for Coding, Dec 2026)

PWS-Code

**Dataset**

PWS-Code is Parallel's coding search benchmark: 812 single-hop queries adapted from real searches coding agents send to a search API, such as API signatures, version requirements, deprecations and fixes for known issues.



**Evaluation methodology**

Every engine runs one search per query with the same request. An LLM judge (gpt-6-luna) reads each engine's results and rates from 0 to 3 whether they answer the query, using reference sources a research agent found for each query. Accuracy is the share of queries rated 3 (fully answerable). Compared on the same queries, Exa Auto and Exa Lite tie Parallel Fast within ±2 standard errors; Parallel Advanced leads Fast by 3.4 ± 2.4 points. OpenAI web search (Responses API, capped at one search) scored 34.8% at a measured ~$12 per 1,000 searches.

Cost is the search API's list price per 1,000 requests. It does not include answer-model tokens.



**Testing dates**

Evals were run in December 2026.

```
[
  {"label": "Parallel Fast", "x": 1, "y": 63.8},
  {"label": "Parallel Advanced", "x": 5, "y": 67.2}
]
```

```
[
  {"label": "Exa Auto", "x": 7, "y": 64.1},
  {"label": "Exa Lite", "x": 4, "y": 62.1},
  {"label": "Perplexity", "x": 5, "y": 56.5},
  {"label": "OpenAI", "x": 12, "y": 34.8}
]
```

### Multi-step agent tasks (Parallel for Coding, Dec 2026)

Multi-step agent tasks

**Dataset**

14 coding tasks, each needing several facts published after the agent model's training cutoff, such as new library releases and API changes. 338 runs in total.



**Evaluation methodology**

The agent is Claude Code (Opus 5.5) with one search tool, 10 results per call and no other web access; only the search provider changes. Hidden tests grade each required fact. Parallel and Exa are within each other's 95% confidence intervals.

Cost is search fees per task at list price, shown per 1,000 tasks. It does not include answer-model tokens.



**Testing dates**

Evals were run in December 2026.

```
[
  {"label": "Parallel Fast", "x": 5, "y": 95.8},
  {"label": "Parallel Advanced", "x": 29, "y": 94.0}
]
```

```
[
  {"label": "Exa Auto", "x": 33, "y": 93.7},
  {"label": "Exa Lite", "x": 18, "y": 91.7},
  {"label": "Google SERP", "x": 60, "y": 66.5}
]
```

### WebCode RAG (Parallel for Coding, Dec 2026)

WebCode RAG

**Dataset**

WebCode is Exa's public coding-search benchmark. The RAG task has 307 questions: each engine's results go to the same model, which must answer from those results alone.



**Evaluation methodology**

We ran Exa's harness and grader from its public repo without changes (gpt-6-luna judge), changing only the search provider. Exa Auto runs with highlights; Exa WebCode is Exa's own setup for the benchmark.



**Testing dates**

Evals were run in November 2026.

```
[
  {"label": "Parallel Advanced", "y": 87.9},
  {"label": "Parallel Fast", "y": 87.0}
]
```

```
[
  {"label": "Exa Auto", "y": 79.2},
  {"label": "Exa WebCode", "y": 76.9}
]
```

### WebCode grounding (Parallel for Coding, Dec 2026)

WebCode grounding

**Dataset**

WebCode is Exa's public coding-search benchmark. The grounding task has 307 questions and checks whether the expected answer appears in the excerpts each engine returns.



**Evaluation methodology**

We ran Exa's harness and grader from its public repo without changes, changing only the search provider. Exa Auto runs with highlights; Exa WebCode is Exa's own setup for the benchmark.



**Testing dates**

Evals were run in November 2026.

```
[
  {"label": "Parallel Advanced", "y": 96.7},
  {"label": "Parallel Fast", "y": 94.1}
]
```

```
[
  {"label": "Exa Auto", "y": 89.6},
  {"label": "Exa WebCode", "y": 88.9}
]
```

### WebCode retrieval (Parallel for Coding, Dec 2026)

WebCode retrieval

**Dataset**

WebCode is Exa's public coding-search benchmark. The retrieval task has 557 questions, each labeled by Exa with the source URL that holds the answer.



**Evaluation methodology**

We ran Exa's harness from its public repo without changes, changing only the search provider. Recall@10 counts an exact match between a top-10 result URL and Exa's labeled source, with no LLM judge.



**Testing dates**

Evals were run in November 2026.

```
[
  {"label": "Parallel Advanced", "y": 56.7},
  {"label": "Parallel Fast", "y": 49.0}
]
```

```
[
  {"label": "Exa Auto", "y": 32.3},
  {"label": "Exa Lite", "y": 25.5}
]
```

### PWS-Code: Parallel holds the Pareto frontier on the freshest eval

Coding agents search in the middle of their work, often several times in one task. They check the latest version of a library, find what replaced a function that was removed, or read an API reference that changed after the model was trained. Developers choosing a search engine for these agents need to know whether it can find the right page in current docs, release notes and code, and do it cheaply enough to run inside an agent loop. To help developers measure this, we built PWS-Code, a benchmark of 812 queries adapted from real searches coding agents sent to Parallel. For each query, an LLM judge compares two engines’ results side by side against reference sources found by a research agent. Parallel Fast matched Exa Auto’s quality at 1/7 the price, and Parallel Advanced scored highest of the engines tested.

### Multi-step tasks: Same accuracy at a sixth of the search cost

Coding agents run tens of thousands of searches a day with many multi-step tasks, so price per query decides whether search can be on by default. In our benchmarks, Parallel Fast performed on par with Exa Auto on accuracy at a sixth of the search cost. Parallel’s dense excerpts also mean fewer tokens enter the agent’s context on every call, which compounds over a long agent loop.

### WebCode: Parallel is more accurate on Exa’s own benchmark

WebCode is Exa’s public coding-search benchmark. We ran it with Exa’s own harness and grader, changing nothing but the search provider. Across all three categories, WebCode RAG, WebCode grounding and WebCode retrieval, Parallel had higher accuracy across the board.

## How we built the PWS-Code benchmark

Benchmarks built by vendors tend to favor the vendor. To avoid that, we based the question mix on what coding agents and developers look up. Every answer comes from primary sources such as official documentation, changelogs, release notes and security advisories. For the benchmarking, we ran every provider through the same harness, so the search provider is the only thing that changes. The benchmark was built on the following pillars:

- **Grounded in coding workflows.** We collected 812 questions from common coding agent patterns that come up mid-task, like checking an API signature, confirming a version requirement, tracking a deprecation or finding a fix for a known issue. We used them to approximate the workflows we’ve prioritized for coding agents and developer tools in production.
- **Recent releases to test data freshness.** We added multiple questions based on patterns from releases, deprecations and security advisories published in recent months. These check that the benchmark reflects the current state of fast-moving libraries, not what the web said a year ago.
- **Research difficulty and language.** We chose a hard question set to get a clearer view of each search provider’s capabilities. Many of the questions depend on a specific version or release date, require reading tables, changelogs or compatibility matrices, or involve conflicting sources, such as an outdated Stack Overflow answer or blog post that contradicts the current docs. We also added questions that draw on documentation written in languages other than English.
- **Answer verification.** We checked each answer against the project’s own docs, source or release notes. We dropped any question that every search provider, Parallel included, answered correctly, so the benchmark doesn’t become saturated.

Here are four sample questions from the set. On each one, Parallel Advanced’s results fully answered the question, while Exa Auto’s and Exa Lite’s results did not.

| Type | Question | Answer |
| --- | --- | --- |
| CI/CD | Does a GitHub Actions run step stop on the first failing command (set -e) by default? | Yes. With no shell set, Linux and macOS steps run as bash -e {0}. Pipelines only fail fast (-o pipefail) when shell: bash is set explicitly. |
| CI/CD | Which actions/checkout release does commit 93cb6ef belong to? | v5.0.1. |
| AI APIs | With OpenAI’s Responses API, do tools carry over to a chained call that sets previous_response_id? | No. Tools must be passed on every request; previous_response_id carries the conversation, not the tool list. |
| AI APIs | What does Cloudflare Workers AI error code 3030 mean? | The request was flagged by content moderation as NSFW (“your output has been flagged”). It often appears as a false positive on Flux image models. |

## How teams deploy Parallel for Coding in production

Coding agents and app builders use Parallel to look up live docs, ground code review in current APIs, and add research to the apps they generate.

### Parallel powers web search in Replit 

Replit builds and ships full apps from a single prompt, and it searches the web while it works to find current documentation and APIs. When Replit launched its free tier, the team had to keep the cost of serving each user as low as possible. After Replit moved to a more efficient model, web search became a much larger share of that cost. Replit switched its web search to Parallel’s Fast mode, which returns results in under a second at a fraction of the cost, with the same or better quality. Parallel now powers web search across multiple Replit products.

> “When we launched Replit’s free tier, we had to make every cent per user count. Our agents run tens of thousands of web searches a day, so the cost of search decides which features we can afford to offer. Parallel’s Fast mode gave us the same or better quality at a fraction of the cost, with sub-second latency. That’s why Parallel now powers web search across multiple Replit products.”
>
> — Amadeo Pellicce, Head of Product Foundry at Replit, Replit

## Coding agents depend on fresh and focused sources

General web search assumes a person will click through and skim the results. A coding agent searches in the middle of a task, often for something as specific as the signature of a method that changed last week.

- **Fresh docs:** Libraries ship weekly. The answer is often in a release note or changelog published after the model’s training cutoff.
- **Focused excerpts:** Parallel returns the relevant passage directly in the search results. The agent spends fewer tokens reading documentation and keeps more of its context window available for code.
- **Speed in the loop:** Every search an agent waits on adds to its response time. Parallel Search lets teams balance accuracy, latency and cost. Turbo handles quick lookups in about 200 ms, Fast delivers sub-second results for everyday coding tasks, and Advanced gives agents more depth for complex questions.
- **Cost at scale:** Coding agents can run tens of thousands of searches a day, often several per task. At that volume, the price per query determines whether teams can afford to keep search on by default.

The shape of coding agent queries is changing. Over the last six months, we’ve seen a shift in how coding agents use the web. From June to November 2026, monthly searches from coding agents on Parallel Search grew 11×, and most of that growth came from searches that weren’t about code. Developers now ask their coding agents to research, compare and analyze as well as write code. A coding agent’s search layer has to now cover the whole web, return fresh results and keep context small, or extra searches for the additional context will drive up search costs. 

![Coding Agent Search # of Queries ](https://cdn.sanity.io/images/5hzduz3y/production/3d4c2bd9c611a9d6bff5d492a86376a10d69f415-2000x988.png)

## Get started

Start building for free on the [Parallel platform](https://platform.parallel.ai), or read the [docs](https://docs.parallel.ai/getting-started/overview). Add Parallel to your coding agent in one line with the Parallel MCP.

For enterprise needs, including SOC 2 Type II, zero data retention, SSO and custom indexes, [contact us](https://contact.parallel.ai/).
