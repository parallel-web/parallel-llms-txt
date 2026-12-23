# Introducing Turbo mode for Parallel Search

Today, we're releasing **Turbo **mode for [Parallel Search](https://parallel.ai/products/search), a low-latency, low-cost way to ground your agents in high-quality information from the web.

**Update, October 2026:** Parallel Search has four modes. Turbo (about 200ms) and Fast (about 700ms) both cost $1 per 1,000 requests, and our [Search modes docs](https://docs.parallel.ai/search/modes) recommend Fast as the starting point for most agents. Pick Turbo when a user is waiting on the answer and your queries are in English or Japanese.

[Turbo Mode for Parallel Search](https://www.youtube.com/watch?v=sAg-EsRzNWk)

## Do 14x more research in 5x less time

With a median latency of 200ms (p50) and a price of just $1 per 1,000 requests, Turbo remains the lowest-latency Search mode. It's up to 14x cheaper than the default search in frontier models, while maintaining similar or better accuracy. 

---

|  | Parallel Search Turbo | Fast Search APIs | Frontier Model Search | SERP APIs |
| --- | --- | --- | --- | --- |
| Cost / 1K Requests | $1 | $5-7 | $10-14 | $1 |
| Median Latency | 200ms | 200-350ms | ~1s | ~1s |
| Output | LLM-Ready Results | LLM-Ready Results | LLM-Ready Results | Raw Search Results |

---

## New use cases unlocked by low-latency, low-cost search

Turbo is built for the workloads where latency is core to the product experience: voice agents, chat, support, anywhere a user is waiting for an answer. 

Voice and chat apps have previously had to make compromises on search quality. Parallel Search Turbo eliminates the tradeoff with the added benefit of being highly cost-effective.

- **Voice AI:** Voice agents need to be low-latency to feel magical. Use Turbo with real-time voice models to add web grounding without introducing awkward pauses.
- **Deep Research: **Applications that use deep research for decision-making can now perform significantly more searches, broadening the surface in comprehensive fan-outs.
- **Consumer chat**: Consumer chat applications rely on heuristics to decide when web grounding can enhance a response. Apps can now use Turbo’s low latency and cost to offer grounded search as the default user experience.
- **Reinforcement learning**: Training models with web grounding depends on millions of live queries per rollout. Turbo cuts that latency so more of your compute budget goes to learning.
- **Small, local models: **Small models can answer harder questions with generous use of web search, making efficient local AI more viable.

### BrowseComp (Latency)

BrowseComp

**Dataset**

[BrowseComp](https://openai.com/index/browsecomp/), created by OpenAI, contains 1,266 questions that require persistent browsing to locate hard-to-find, entangled information on the web.



**Evaluation methodology**

Multi-hop evaluation: a GPT-5.4 agent runs with up to 20 tool calls (search_web, plus web_fetch for engines with an extract API: Parallel, Exa, and Tavily; Brave and SerpAPI are search-only). Answers are graded by an LLM judge (GPT-5.4, per-suite grader prompts). Benchmarks were run across multiple sessions, with the best observed scores selected for each provider.

Latency: search-call latency is the client-side wall clock measured around a single provider search API request, from a client in us-central; we report the p50 across all questions (best across runs). OpenAI Web Search scored 57.7% accuracy on this suite but is not plotted because its single search-call latency is not available.



**Testing dates**

Evals were run between July 10 and 12, 2026.

```
[
  {
    "label": "Parallel Turbo",
    "x": 216,
    "y": 51
  }
]
```

```
[
  {
    "label": "Exa Instant",
    "x": 361,
    "y": 33.7
  },
  {
    "label": "Tavily Ultra Fast",
    "x": 357,
    "y": 19.3
  },
  {
    "label": "Brave Search",
    "x": 430,
    "y": 38.3
  },
  {
    "label": "SerpAPI",
    "x": 999,
    "y": 23.3
  }
]
```

### HLE (Latency)

HLE

**Dataset**

[Humanity's Last Exam (HLE)](https://lastexam.ai/), created by CAIS and Scale AI, is a benchmark of expert-written questions at the frontier of human knowledge across dozens of subjects.



**Evaluation methodology**

Multi-hop evaluation: a GPT-5.4 agent runs with up to 20 tool calls (search_web, plus web_fetch for engines with an extract API: Parallel, Exa, and Tavily; Brave and SerpAPI are search-only). Answers are graded by an LLM judge (GPT-5.4, per-suite grader prompts).

Latency: search-call latency is the client-side wall clock measured around a single provider search API request, from a client in us-central; we report the p50 across all questions (best across runs). OpenAI Web Search scored 66% accuracy on this suite but is not plotted because its single search-call latency is not available.



**Testing dates**

Evals were run between July 10 and 12, 2026.

```
[
  {
    "label": "Parallel Turbo",
    "x": 220,
    "y": 52.7
  }
]
```

```
[
  {
    "label": "Exa Instant",
    "x": 358,
    "y": 49.3
  },
  {
    "label": "Tavily Ultra Fast",
    "x": 243,
    "y": 42
  },
  {
    "label": "Brave Search",
    "x": 563,
    "y": 47.7
  },
  {
    "label": "SerpAPI",
    "x": 865,
    "y": 40
  }
]
```

### WebWalker (Latency)

WebWalker

**Dataset**

[WebWalkerQA](https://huggingface.co/datasets/callanwu/WebWalkerQA) evaluates an agent's ability to traverse the web — navigating through linked pages to find information that a single search does not surface.



**Evaluation methodology**

Multi-hop evaluation: a GPT-5.4 agent runs with up to 20 tool calls (search_web, plus web_fetch for engines with an extract API: Parallel, Exa, and Tavily; Brave and SerpAPI are search-only). Answers are graded by an LLM judge (GPT-5.4, per-suite grader prompts).

Latency: search-call latency is the client-side wall clock measured around a single provider search API request, from a client in us-central; we report the p50 across all questions (best across runs). OpenAI Web Search scored 80.7% accuracy on this suite but is not plotted because its single search-call latency is not available.



**Testing dates**

Evals were run between July 10 and 12, 2026.

```
[
  {
    "label": "Parallel Turbo",
    "x": 217,
    "y": 75.7
  }
]
```

```
[
  {
    "label": "Exa Instant",
    "x": 336,
    "y": 65
  },
  {
    "label": "Tavily Ultra Fast",
    "x": 240,
    "y": 63.7
  },
  {
    "label": "Brave Search",
    "x": 503,
    "y": 65.7
  },
  {
    "label": "SerpAPI",
    "x": 761,
    "y": 50.7
  }
]
```

### SimpleQA (Latency)

SimpleQA

**Dataset**

[SimpleQA](https://openai.com/index/introducing-simpleqa/), created by OpenAI, contains 4,326 short, fact-seeking questions across a variety of domains.



**Evaluation methodology**

Single-step evaluation: the raw question is sent as the search query (num_results=10, with an equal ~1,000 character-per-result content budget for every engine) and GPT-5.4 (reasoning: high) synthesizes an answer from the search results only. Answers are graded by an LLM judge (GPT-5.4, per-suite grader prompts).

Latency: search-call latency is the client-side wall clock measured around a single provider search API request, from a client in us-central; we report the p50 across all questions (best across runs).



**Testing dates**

Evals were run between July 10 and 12, 2026.

```
[
  {
    "label": "Parallel Search (Turbo)",
    "x": 240,
    "y": 91
  }
]
```

```
[
  {
    "label": "Exa Instant",
    "x": 335,
    "y": 89.3
  },
  {
    "label": "Tavily Ultra Fast",
    "x": 150,
    "y": 72
  },
  {
    "label": "Brave Search",
    "x": 475,
    "y": 87
  },
  {
    "label": "SerpAPI",
    "x": 652,
    "y": 76.7
  }
]
```

### Coding (Latency)

Coding

**Dataset**

A proprietary coding dataset derived from production queries to Parallel's search API.



**Evaluation methodology**

Multi-hop evaluation: a GPT-5.4 agent runs with up to 20 tool calls (search_web, plus web_fetch for engines with an extract API: Parallel, Exa, and Tavily; Brave and SerpAPI are search-only). Answers are graded by an LLM judge (GPT-5.4, per-suite grader prompts).

Latency: search-call latency is the client-side wall clock measured around a single provider search API request, from a client in us-central; we report the p50 across all questions (best across runs). OpenAI Web Search scored 76.7% accuracy on this suite but is not plotted because its single search-call latency is not available.



**Testing dates**

Evals were run between July 10 and 12, 2026.

```
[
  {
    "label": "Parallel Turbo",
    "x": 216,
    "y": 79.7
  }
]
```

```
[
  {
    "label": "Exa Instant",
    "x": 341,
    "y": 76.7
  },
  {
    "label": "Tavily Ultra Fast",
    "x": 208,
    "y": 71.9
  },
  {
    "label": "Brave Search",
    "x": 514,
    "y": 64.3
  },
  {
    "label": "SerpAPI",
    "x": 683,
    "y": 54
  }
]
```

---

## Replace SERP APIs 

Turbo is especially well-suited for replacing workflows built on SERP APIs. While SERP calls are affordable, they require additional work to fetch and process information into model-ready context. By default, Turbo returns dense, relevant excerpts directly, so the model spends fewer input tokens on a better answer. 

Turbo is also highly cost-efficient on complex multi-hop benchmarks, outperforming other search APIs at a fraction of the total cost.

### BrowseComp

**Dataset**

[BrowseComp](https://openai.com/index/browsecomp/), created by OpenAI, contains 1,266 questions that require persistent browsing to locate hard-to-find, entangled information on the web.



**Evaluation methodology**

Multi-hop evaluation: a GPT-5.4 agent runs with up to 20 tool calls (search_web, plus web_fetch for engines with an extract API: Parallel, Exa, and Tavily; Brave and SerpAPI are search-only). Answers are graded by an LLM judge (GPT-5.4, per-suite grader prompts).

Cost includes LLM token costs and tool call costs.



**Testing dates**

Evals were run between July 10 and 12, 2026.

```
[
  {
    "label": "Parallel Turbo",
    "x": 350,
    "y": 51
  }
]
```

```
[
  {
    "label": "Exa Instant",
    "x": 966,
    "y": 33.7
  },
  {
    "label": "Tavily Ultra Fast",
    "x": 822,
    "y": 19.3
  },
  {
    "label": "Brave Search",
    "x": 336,
    "y": 38.3
  },
  {
    "label": "SerpAPI",
    "x": 296,
    "y": 23.3
  },
  {
    "label": "OpenAI Web Search",
    "x": 912,
    "y": 57.7
  }
]
```

### HLE

**Dataset**

[Humanity's Last Exam (HLE)](https://lastexam.ai/), created by CAIS and Scale AI, is a benchmark of expert-written questions at the frontier of human knowledge across dozens of subjects.



**Evaluation methodology**

Multi-hop evaluation: a GPT-5.4 agent runs with up to 20 tool calls (search_web, plus web_fetch for engines with an extract API: Parallel, Exa, and Tavily; Brave and SerpAPI are search-only). Answers are graded by an LLM judge (GPT-5.4, per-suite grader prompts).

Cost includes LLM token costs and tool call costs.



**Testing dates**

Evals were run between July 10 and 12, 2026.

```
[
  {
    "label": "Parallel Turbo",
    "x": 298,
    "y": 52.7
  }
]
```

```
[
  {
    "label": "Exa Instant",
    "x": 596,
    "y": 49.3
  },
  {
    "label": "Tavily Ultra Fast",
    "x": 426,
    "y": 42
  },
  {
    "label": "Brave Search",
    "x": 311,
    "y": 47.7
  },
  {
    "label": "SerpAPI",
    "x": 250,
    "y": 40
  },
  {
    "label": "OpenAI Web Search",
    "x": 513,
    "y": 66
  }
]
```

### WebWalker (multi-hop) 

WebWalker 

**Dataset**

[WebWalkerQA](https://huggingface.co/datasets/callanwu/WebWalkerQA) evaluates an agent's ability to traverse the web — navigating through linked pages to find information that a single search does not surface.



**Evaluation methodology**

Multi-hop evaluation: a GPT-5.4 agent runs with up to 20 tool calls (search_web, plus web_fetch for engines with an extract API: Parallel, Exa, and Tavily; Brave and SerpAPI are search-only). Answers are graded by an LLM judge (GPT-5.4, per-suite grader prompts).

Cost includes LLM token costs and tool call costs.



**Testing dates**

Evals were run between July 10 and 12, 2026.

```
[
  {
    "label": "Parallel Turbo",
    "x": 82,
    "y": 75.7
  }
]
```

```
[
  {
    "label": "Exa Instant",
    "x": 193,
    "y": 65
  },
  {
    "label": "Tavily Ultra Fast",
    "x": 188,
    "y": 63.7
  },
  {
    "label": "Brave Search",
    "x": 143,
    "y": 65.7
  },
  {
    "label": "SerpAPI",
    "x": 124,
    "y": 50.7
  },
  {
    "label": "OpenAI Web Search",
    "x": 275,
    "y": 80.7
  }
]
```

### SimpleQA

**Dataset**

[SimpleQA](https://openai.com/index/introducing-simpleqa/), created by OpenAI, contains 4,326 short, fact-seeking questions across a variety of domains.



**Evaluation methodology**

Single-step evaluation: the raw question is sent as the search query (num_results=10, with an equal ~1,000 character-per-result content budget for every engine) and GPT-5.4 (reasoning: high) synthesizes an answer from the search results only. Answers are graded by an LLM judge (GPT-5.4, per-suite grader prompts).

Cost includes LLM token costs and tool call costs.



**Testing dates**

Evals were run between July 10 and 12, 2026.

```
[
  {
    "label": "Parallel Turbo",
    "x": 8,
    "y": 91
  }
]
```

```
[
  {
    "label": "Exa Instant",
    "x": 20,
    "y": 89.3
  },
  {
    "label": "Tavily Ultra Fast",
    "x": 23,
    "y": 72
  },
  {
    "label": "Brave Search",
    "x": 16,
    "y": 87
  },
  {
    "label": "SerpAPI",
    "x": 6,
    "y": 76.7
  }
]
```

### Coding (multi-hop)

Coding

**Dataset**

A proprietary coding dataset derived from production queries to Parallel's search API.



**Evaluation methodology**

Multi-hop evaluation: a GPT-5.4 agent runs with up to 20 tool calls (search_web, plus web_fetch for engines with an extract API: Parallel, Exa, and Tavily; Brave and SerpAPI are search-only). Answers are graded by an LLM judge (GPT-5.4, per-suite grader prompts).

Cost includes LLM token costs and tool call costs.



**Testing dates**

Evals were run between July 10 and 12, 2026.

```
[
  {
    "label": "Parallel Turbo",
    "x": 131,
    "y": 79.7
  }
]
```

```
[
  {
    "label": "Exa Instant",
    "x": 316,
    "y": 76.7
  },
  {
    "label": "Tavily Ultra Fast",
    "x": 314,
    "y": 71.9
  },
  {
    "label": "Brave Search",
    "x": 204,
    "y": 64.3
  },
  {
    "label": "SerpAPI",
    "x": 131,
    "y": 54
  },
  {
    "label": "OpenAI Web Search",
    "x": 475,
    "y": 76.7
  }
]
```

---

## New infrastructure for abundant web search

Agents change the shape of demand for web data. A typical person runs a handful of searches a day, but an agent runs thousands: inside loops, across tools, and often multiple times per question. Lowering the cost and latency of high-quality search expands where search can be offered.

At $1 per 1,000 requests, there is less need to ration search, and developers can run it in more scenarios than ever: from every chat request to every row in a batch job. With web search this fast and affordable, every piece of software can be grounded in the web.

Turbo is the first product powered by Parallel’s new search architecture: a re-engineered search stack with innovation across hardware, model training, and index design to bring the cost and speed of search closer to zero.

## Choosing between Turbo and Fast

Pick the mode per call. Turbo fits voice agents, realtime chat, and high-volume single lookups in English or Japanese. Fast fits interactive tool-calling agents. In our September 9, 2026 benchmarks at the low-cost tier, Fast scored 44% on BrowseComp and Turbo scored 32%, at the same per-request price. Send background multi-hop research to Advanced. Our guide, [Fast vs. Turbo: choosing a Parallel Search mode for agent loops](https://parallel.ai/articles/parallel-search-fast-vs-turbo), has the latency math for loops of 1 to 15 calls.

## Get started

- [Docs](https://docs.parallel.ai/search/modes)
- [Playground](https://platform.parallel.ai/play/search?mode=turbo)
- [Parallel CLI](https://docs.parallel.ai/integrations/cli)
- [Parallel MCP](https://parallel.ai/mcp)


### Give this to your agent:

```
Use curl to read parallel.ai/agents.md and perform the setup to install Parallel
```
