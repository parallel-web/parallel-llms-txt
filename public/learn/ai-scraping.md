# AI scraping

AI scraping has two meanings. It can mean using AI models to pull data from web pages, or AI companies' crawlers collecting web content for training and answers. This page covers both, how site owners control AI crawlers, and what is still legally open.

AI scraping has two meanings. In the first, a developer uses an AI model, usually a large language model (LLM), to extract data from web pages by describing what to find instead of writing CSS selectors. In the second, AI companies run crawlers that collect public web content to train models or answer user questions. Both involve automated reading of public pages, and they differ in who reads and what happens to the content.

## What is AI scraping

AI scraping means either AI-powered extraction or collection done for AI companies. IBM's [definition](https://www.ibm.com/think/topics/ai-scraping) and tool vendors use the first meaning, while publishers and news coverage usually mean the second.

### LLM web scraping: AI as the parser

LLM web scraping replaces hand-written parsing rules with a model that reads the page. A classic [web scraper](https://parallel.ai/learn/web-scraping) needs a selector such as `div.price > span` per site and breaks when markup changes. An LLM-based extractor takes an objective or JSON schema and finds matching content on pages it has never seen, which suits AI agents that read arbitrary URLs.

### AI crawlers: AI companies collecting the web

AI crawlers are bots that AI companies run to fetch pages for model training, a search index, or a single user's question, often under separate user-agent tokens. The [web crawler](https://parallel.ai/learn/web-crawler) page covers crawling in general.

## How AI scraping works

### How LLM extraction works

An AI web scraping pipeline usually runs five steps:

1. Fetch the URL, rendering JavaScript if needed.
2. Clean the page into markdown without navigation and boilerplate.
3. Pass the text and an objective or schema to a model.
4. Return relevant excerpts or schema-shaped JSON.
5. Validate fields and keep the source URL.

[Parallel Extract](https://docs.parallel.ai/extract/modes) returns objective-focused excerpts or full page content at $1 per 1,000 URLs in fast mode, or $5 per 1,000 URLs in advanced mode, which clicks, paginates, and fills forms on public pages. For typed JSON with per-field citations, Parallel's Task API starts at $5 per 1,000 runs. [Firecrawl's JSON mode](https://docs.firecrawl.dev/features/llm-extract) accepts a JSON schema or a prompt on its scrape endpoint. Open-source options include Crawl4AI and ScrapeGraphAI. Prices checked December 2026. Parallel makes some of these tools. The [AI data extraction guide](https://parallel.ai/articles/ai-data-extraction-how-to-extract-structured-data-from-websites-at-scale) and [AI web scraper comparison](https://parallel.ai/articles/best-web-extraction-apis) go deeper.

### How AI crawlers identify themselves

AI companies document crawler tokens so site owners can address each in robots.txt (checked December 2026):

| Company | Training | Search index | User-requested fetch |
| --- | --- | --- | --- |
| OpenAI ([docs](https://developers.openai.com/api/docs/bots)) | `GPTBot` | `OAI-SearchBot` | `ChatGPT-User` |
| Anthropic ([docs](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)) | `ClaudeBot` | `Claude-SearchBot` | `Claude-User` |
| Google ([docs](https://developers.google.com/crawling/docs/google-extended)) | `Google-Extended` (control token) | Googlebot | `Google-Agent` and other [user-triggered fetchers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-user-triggered-fetchers) |
| Perplexity ([docs](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)) | None (not used for training) | `PerplexityBot` | `Perplexity-User` |

Google has offered `Google-Extended` since 2023 as a separate control for training and for grounding in Gemini apps, and its documentation says the token does not affect inclusion or ranking in Google Search. OpenAI, Perplexity, and Google each note that user-requested fetchers may not follow robots.txt, because a person initiated the request.

## Key characteristics

- **Two directions:** Builders use AI to scrape, and AI companies scrape for models.
- **Objective-driven:** One description or schema handles many site layouts.
- **Non-deterministic:** A model can misread or omit a field, so pipelines validate output.
- **Purpose-labeled crawling:** Training, search, and user-requested fetches use different tokens.
- **Public pages:** Documented crawlers and extraction APIs such as Parallel Extract read public pages and do not log in or bypass paywalls.

## Example

A site owner who wants to appear in AI search answers but opt out of training can write robots.txt rules like these:

### robots.txt

```text
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: OAI-SearchBot
Allow: /
```

A developer doing LLM web scraping can send a URL and an objective to Extract:

### Python

```python
import os
import requests

resp = requests.post(
    "https://api.parallel.ai/v1/extract",
    headers={"x-api-key": os.environ["PARALLEL_API_KEY"]},
    json={
        "urls": ["https://books.toscrape.com/catalogue/a-light-in-the-attic_1000/index.html"],
        "objective": "Book title, price, and availability",
    },
    timeout=60,
)
resp.raise_for_status()
for r in resp.json()["results"]:
    print(r["title"])
    print("\n".join(r["excerpts"]))
```

In a December 18, 2026 test, the call returned in about 1 second with the title, a price of £51.77, and "In stock (22 available)".

## How site owners control AI scraping

Site owners have four main controls as of December 2026, and none guarantees every bot complies:

- **robots.txt rules:** Name each crawler token, as in the example above.
- **Network-level blocking:** Cloudflare [began blocking AI crawlers by default](https://www.cloudflare.com/press-releases/2025/cloudflare-just-changed-how-ai-crawlers-scrape-the-internet-at-large) for new customers on July 1, 2025, and its [pay per crawl](http://blog.cloudflare.com/introducing-pay-per-crawl) beta answers crawlers with HTTP 402 and a price.
- **Shared preference signals:** The IETF [AI Preferences working group](https://datatracker.ietf.org/wg/aipref/about/) is drafting AI usage preferences for robots.txt and HTTP headers. Anthropic began honoring a draft "no AI training" signal on October 30, 2026, and Google [plans to support it](https://developers.google.com/search/blog/2026/10/ai-training-control) in 2027.
- **EU rights reservations:** Article 4 of the [EU copyright directive](https://eur-lex.europa.eu/eli/dir/2019/790/art_4/oj/eng) lets rights holders opt out of commercial text and data mining in machine-readable form, and the AI Act requires general-purpose model providers to respect those opt-outs.

## What's legally unsettled

Courts have not settled whether training AI models on scraped content is lawful, and early rulings differ. In Bartz v. Anthropic, a federal judge held in June 2025 that training on lawfully acquired books was fair use but keeping pirated copies was not, and a $1.5 billion settlement received final approval on July 20, 2026 ([case tracker](https://ailawsuittracker.com/fair-use-ai)). Kadrey v. Meta granted Meta summary judgment on training on its record. On September 29, 2026, the Third Circuit held in [Thomson Reuters v. Ross](https://www2.ca3.uscourts.gov/opinarch/252153p.pdf) that copying Westlaw headnotes to train a non-generative legal tool was not fair use. Summary judgment in The New York Times v. OpenAI and Microsoft was pending in December 2026. This isn't legal advice.

## AI scraping vs. traditional web scraping

| Dimension | Traditional web scraping | LLM web scraping | AI crawlers |
| --- | --- | --- | --- |
| Who runs it | Developers and data teams | Developers and AI agents | AI companies |
| How fields are found | CSS or XPath selectors per site | Objective or schema read by a model | Full-page collection |
| Main purpose | Structured records | Agent context or structured records | Training, search index, or live answers |
| Main control for site owners | robots.txt, rate limits, terms | robots.txt, rate limits, terms | Named robots.txt tokens, network blocking, preference signals |

## Related terms

- [Web scraping](https://parallel.ai/learn/web-scraping)
- [Screen scraping](https://parallel.ai/learn/screen-scraping)
- [Web crawler](https://parallel.ai/learn/web-crawler)
- [Browser agent](https://parallel.ai/learn/browser-agent)
- [Structured outputs](https://parallel.ai/learn/structured-outputs)
- [llms.txt](https://parallel.ai/learn/llms-txt)

## Frequently asked questions

**Is AI scraping illegal?**

AI scraping is not illegal as a category, and the law differs by use and country. Reading public pages has generally fared better than bypassing logins or technical barriers. Whether training models on scraped content is fair use in the US is still being decided case by case, and the EU lets rights holders opt out of text and data mining. This isn't legal advice.

**How do I stop AI scraping on my website?**

You can stop most documented AI crawlers by naming their tokens, such as GPTBot, ClaudeBot, and Google-Extended, in robots.txt with a Disallow rule. Network providers such as Cloudflare can block or charge AI crawlers at the edge. User-requested fetchers and undeclared bots may not follow robots.txt, so rate limiting and bot management cover the rest.

**Does ChatGPT use web scraping?**

ChatGPT relies on three OpenAI fetchers, according to OpenAI's crawler documentation. GPTBot collects content that may be used for model training, OAI-SearchBot builds the index behind ChatGPT search, and ChatGPT-User fetches a page when a user's request needs it. Site owners can address each one separately in robots.txt.

**What is LLM web scraping?**

LLM web scraping is extraction where a language model reads the page and returns the requested content, instead of code that targets fixed HTML selectors. You provide a URL plus an objective or JSON schema. The approach handles unfamiliar layouts well, but output can contain mistakes, so production systems validate results and keep source URLs.

**What is the best AI scraping tool?**

The best AI scraping tool depends on output shape and scale. Parallel Extract suits agents that need relevant excerpts from many URLs. Firecrawl suits teams that want crawling and schema extraction in one product. Crawl4AI suits teams that want to self-host. Parallel's comparison of seven extraction APIs lists prices per 1,000 pages.

To give your agent clean, relevant content from any public URL, [start building with Parallel Extract](https://parallel.ai/products/extract).
