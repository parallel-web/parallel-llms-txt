# What does Parallel do? Its web search and research APIs explained

Parallel, also known as Parallel AI, makes web APIs for AI agents. This page covers its products, prices, and customers, and how to make a first request.

## What does Parallel do?

Parallel gives AI agents access to the web. It is a set of APIs that search the web, read pages, run research, build lists, and watch for changes, and return the results in a form a model or a program can use.

A search engine for people returns links to click. Parallel returns the relevant text from each page, trimmed to what the agent is trying to find out. Its research APIs return structured data with a source for each field.

The company's full name is Parallel Web Systems. People also call it Parallel AI or parallel.ai, after its website.

## What are Parallel's products?

The APIs fall into two groups. Web tools answer in seconds and suit an agent working through a task. Web agents plan and run longer jobs in the background.

| Product | What it does | Speed |
| --- | --- | --- |
| [Search](/products/search) | Finds pages and returns excerpts that match your objective | 200 milliseconds to 3 seconds |
| [Extract](/products/extract) | Turns a URL into markdown, including PDFs and pages that need JavaScript | From 1 second |
| Entity Search | Returns companies or people that match a description | 1 to 3 seconds |
| [Decisions](/products/decisions) | Answers yes or no, choice, and score questions from web evidence | 200 milliseconds to 1 second |
| Images, Places, Shopping, Flights, Hotels | Returns structured results for one kind of search | 1 to 20 seconds |
| [Responses](/products/responses) | Writes a cited answer through an OpenAI-compatible route | 5 to 60 seconds |
| [Task](/products/task) | Runs research or enrichment and returns JSON to your schema | 10 seconds to 2 hours |
| [FindAll](/products/findall) | Builds a verified list from a plain-language description | 10 seconds to 2 hours |
| [Monitor](/products/monitor) | Watches the web on a schedule and sends new events to a webhook | Ongoing |

### How is Parallel different from a chatbot with web search?

Parallel is not a chat app. You call it from your own product, agent, or workflow, and you choose the model that reads the search results. Task, FindAll, and Monitor also return a Research Basis for each field: the source URLs, the excerpts used, the reasoning, and a confidence level. That lets a person or a program check one value without rereading a whole report.

## Who uses Parallel?

Developers building AI agents, and teams that need web data in volume. Three examples from published case studies:

- [**Nooks**](/blog/case-study-nooks) makes software for sales teams. It cut its web search spend by 70.5% after switching to Parallel.
- [**Harvey**](/blog/case-study-harvey) makes AI for lawyers. It works with Parallel to reach court rulings, regulations, and legislation published across dozens of countries.
- [**Kepler**](/blog/case-study-kepler) builds AI for finance professionals that has to be audit-ready. It uses Parallel to find sources.

Common jobs include giving a coding agent current documentation, enriching a customer list, checking vendors, researching companies, and tracking news on a topic.

## How much does Parallel cost?

You pay per request, with no monthly plan required. New accounts receive up to $80 in credits at signup plus $5 every month. These list prices come from the [Parallel pricing docs](https://docs.parallel.ai/getting-started/pricing), checked December 23, 2026.

| Product | List price |
| --- | --- |
| Search, Turbo or Fast | $1 per 1,000 requests |
| Search, Basic or Advanced | $5 per 1,000 requests |
| Extract | $1 (fast) or $5 (advanced) per 1,000 URLs |
| Entity Search | $5 per 1,000 requests, up to 100 results each |
| Decisions | $1 per 1,000 requests |
| Responses | $10 to $250 per 1,000 requests |
| Task | $5 to $2,400 per 1,000 runs, by processor |
| FindAll | From $0.25 per run plus $0.03 per match |
| Monitor | $3 to $25 per 1,000 checks, by processor |

Search includes 10 results. More results cost $1 per 1,000. The [pricing page](/pricing) has every tier.

## How does Parallel compare with other search APIs?

Each of these pages compares prices and features, and says when the other product is the better choice:

- [Parallel vs. Exa](/compare/exa-vs-parallel)
- [Parallel vs. Tavily](/compare/tavily-vs-parallel)
- [Parallel vs. Brave Search API](/compare/brave-vs-parallel)
- [Parallel vs. Perplexity](/compare/perplexity-vs-parallel)
- [Parallel vs. SerpApi](/compare/serpapi-vs-parallel)
- [Parallel vs. Firecrawl](/compare/firecrawl-vs-parallel)

Parallel is not the right tool for every job. It does not crawl whole sites, report search engine rankings, or offer embeddings. Its [benchmarks page](/benchmarks) shows how its APIs score on public tests.

## How do you get started with the Parallel Search API?

The quickest way to try it is the hosted MCP server, which works with Claude, ChatGPT, and other MCP clients. It is free and needs no API key. Our [MCP setup guide](https://docs.parallel.ai/integrations/mcp/search-mcp) has the steps.

To call the API from code, create a key, install the SDK with `pip install parallel-web`, and run a search:

### Python

```python
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

search = client.search(
    objective="Find the current rate limits for the GitHub REST API",
    search_queries=["GitHub REST API rate limits"],
    mode="fast",
)

for result in search.results:
    print(result.title, result.url)
```

The objective tells Parallel what you want to learn, and the search queries are short keyword searches. Send both, because the excerpts are chosen to match the objective.

## Frequently asked questions

**What is Parallel AI?**

Parallel AI is the common name for Parallel Web Systems, a company that makes web search and research APIs for AI agents. Its website is parallel.ai.

**Is Parallel free?**

You can start free. New accounts receive up to $80 in credits at signup plus $5 every month, which covers 5,000 Turbo or Fast searches. The hosted MCP server is free without an API key.

**Who founded Parallel?**

Parag Agrawal, the former CEO of Twitter, founded Parallel and runs the company.

**Is Parallel a search engine?**

It runs its own web index and has a search API, but it is made for software. There is no public search page for people to browse.

**Which AI models does Parallel work with?**

Any of them. The Search API returns text, so you can pass it to whichever model your agent uses.

**Is Parallel secure enough for enterprise use?**

Parallel holds SOC 2 Type II and offers HIPAA compliance. Zero data retention is available on Enterprise. Details are in the [trust center](https://trust.parallel.ai).
