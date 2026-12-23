# What is Exa Search? The API, products, and pricing explained (2026)

Exa sells a web search API that developers plug into AI agents. This guide explains how it works, what each product does, and what a month of searches costs.

## What is Exa Search?

Exa Search is a web search API for AI applications. You send a question or a description in plain language, and it returns a ranked list of pages with their text, so a model can read the results without a separate fetch step. Exa runs its own crawler and index instead of reselling results from another search engine.

The company behind it, Exa Labs, was founded in San Francisco in 2021 by Will Bryk and Jeff Wang. It was called Metaphor until January 2024. In December 2026 it [raised $500 million at a $7 billion valuation](https://exa.ai/blog/announcing-series-d), led by Menlo Ventures.

Parallel, which publishes this guide, also sells a search API. The comparison is kept to one section near the end.

## How does Exa Search work?

A standard search engine matches keywords. Exa was built around matching meaning, so a query like "startups working on battery recycling" can find a company page that never uses those words. You can also pass filters for domains, dates, countries, and categories such as companies, people, news, and research papers.

Each result can include three kinds of content:

- **Text:** the page content as clean text.
- **Highlights:** the passages that best match the query, which use fewer tokens.
- **Summary:** a short AI-written summary, billed separately.

The search type sets how much work Exa does. Exa now recommends three:

| Type | Typical speed | Best for |
| --- | --- | --- |
| Lite | About 200 milliseconds | Fast agent loops that can use stored page content |
| Auto (the default) | About 1 second | General search |
| Deep | 4 to 15 seconds | Questions that need several searches and a structured answer |

## What products does Exa offer?

Search is one of several endpoints that share an API key.

| Product | What it does |
| --- | --- |
| Search | Finds pages and returns their content |
| Contents | Returns text, highlights, or a summary for URLs you already have |
| Answer | Writes an answer to a question, with citations |
| Agent | Runs research, list building, and enrichment in the background |
| Monitors | Repeats a search or watches a page on a schedule and sends results to a webhook |
| Websets | Builds a checked list of companies, people, or other entities |
| Snapshot | Searches the web as it was on a past date |

Snapshot became generally available on December 22, 2026. Paid plans can go back eight months, and Enterprise customers can use the full history. It suits backtesting, where a model should not see anything published after a given day. Our explainer on [point-in-time search](/learn/point-in-time-search) covers the idea in more detail.

Exa also has a hosted MCP server, Python and JavaScript SDKs, and an OpenAI-compatible route.

## How much does Exa cost?

Exa charges per request from a prepaid balance, with no subscription or minimum on its Developer plan. These are the list prices from [Exa's pricing docs](https://exa.ai/docs/admin/pricing), checked December 23, 2026.

| Product | List price | Notes |
| --- | --- | --- |
| Search, Lite | $4 per 1,000 requests | Up to 10 results with text and highlights |
| Search, Auto | $7 per 1,000 requests | Up to 10 results with text and highlights |
| Search, Deep | $12 per 1,000 requests | Several searches with structured output |
| Extra results | $1 per 1,000 results | Above the first 10 |
| Contents | $1 per 1,000 pages | Charged for each content type you request |
| Answer | $5 per 1,000 requests | Includes the written answer |
| Monitors | $2 per 1,000 requests | Scheduled searches |
| Agent | $0.012 to $1.00 per run | At a fixed effort level |

New accounts get $10 in credits at signup, and the free balance resets to $10 on the first of each month. Finishing onboarding earns your first team a one-time $10 bonus. At Lite prices, $10 covers 2,500 searches.

### What a month of Exa searches costs

Here is what 100,000 searches a month come to at list prices, with 10 results each:

- **Lite:** $400
- **Auto:** $700
- **Auto with an AI summary of every result:** $1,700, because 1 million summaries add $1,000

Summaries cost more than the searches themselves in that last case. Highlights are included in the search price, so try them first.

## What is Exa good at?

- **Finding things by description.** Exa has dedicated coverage of companies, people, code, and financial data, so it is a common choice for recruiting and market mapping.
- **Academic search.** It has a research paper category over an index it describes as hundreds of millions of works.
- **Long result lists.** A single search can return up to 100 results.
- **Simple recurring searches.** Monitors cost $2 per 1,000 requests.

## When should you look at other options?

Price is the usual reason. An agent can turn one user question into dozens of searches, and $4 to $7 per 1,000 adds up at that volume. Teams also shop around when they need research with a source attached to every field. Our guide to [Exa alternatives](/articles/exa-alternatives) compares 11 search APIs.

Parallel is one of them. Its search costs $1 per 1,000 requests on the Turbo and Fast modes. On Artificial Analysis, Parallel Advanced scored 83 and Exa Auto 82 in December 2026, so the two are close on accuracy. Exa returns more results per search and did better on people searches with several conditions. The full comparison, with prices and test results, is at [Parallel vs. Exa](/compare/exa-vs-parallel).

## How do you start using the Exa API?

Create a key in the Exa dashboard, install the SDK with `pip install exa-py`, and run a search:

### Python

```python
import os
from exa_py import Exa

exa = Exa(api_key=os.environ["EXA_API_KEY"])

results = exa.search(
    "startups working on battery recycling",
    type="auto",
    num_results=10,
    contents={"highlights": True},
)

for result in results.results:
    print(result.title, result.url)
```

Ask for highlights before full text. They keep prompts short, and you can fetch a whole page later with Contents.

## Frequently asked questions

**Is Exa free?**

Exa has a free plan with $10 in credits each month. That covers 2,500 Lite searches or about 1,400 Auto searches. No payment is required, although Exa may ask for a card to verify the account.

**How much does the Exa API cost?**

Search costs $4 per 1,000 requests on Lite, $7 on Auto, and $12 on Deep. Contents costs $1 per 1,000 pages for each content type.

**Is Exa a search engine or an API?**

Mostly an API. Developers call it from their own apps and agents. Exa also has Websets, a product for building lists.

**Does Exa have its own index?**

Yes. Exa crawls the web and runs its own index.

**Who owns Exa?**

Exa is a private company. Its investors include Menlo Ventures, Andreessen Horowitz, Benchmark, Lightspeed, and Y Combinator.

**What is Exa used for?**

Developers use it to give AI agents web access, to find companies and people, to search research papers, and to build datasets.
