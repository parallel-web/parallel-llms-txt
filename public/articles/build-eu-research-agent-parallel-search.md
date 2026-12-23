# Build an EU research agent with the Parallel Search API

To build a research agent for European users, point Parallel's Python SDK at the EU endpoint and search with the Search API in fast mode. This tutorial strips obvious personal data from queries and returns numbered sources your model can cite. You can also use Extract in fast mode through the same EU client.

EU data residency at Parallel covers Search in turbo, fast, and basic modes, and Extract in fast mode. Send requests to `https://eu.parallel.ai`. Results and pricing match the default endpoint. Set Search mode to turbo, fast, or basic. The default, advanced, is unavailable and returns a 422 error. Extract uses fast mode by default; advanced is unavailable there.

## What you need

- An existing Parallel API key. EU access is available to all customers; no enterprise agreement is required.
- Python 3.9 or later and the Parallel SDK.

### Install

```bash
pip install parallel-web
export PARALLEL_API_KEY="your-api-key"
```

## Connect to the EU endpoint

Pass the EU host as `base_url` when you create the client.

### Python

```python
import os
from parallel import Parallel

client = Parallel(
    api_key=os.environ["PARALLEL_API_KEY"],
    base_url="https://eu.parallel.ai",
)
```

## Step 1: Keep personal data out of queries

Agents write search queries from user tasks, so personal details can end up in tool calls. A small redaction step strips the obvious ones before a query leaves your system.

### Python

```python
import re

EMAIL = re.compile(r"[\w.+-]+@[\w-]+\.[\w.-]+")
PHONE = re.compile(r"\+?\d[\d\s().-]{7,}\d")


def minimise(text):
    return PHONE.sub("[phone]", EMAIL.sub("[email]", text))
```

This is a starting point, not a full personal data filter. Decide with your privacy team what your use case needs.

## Step 2: Search in fast mode

The agent sends the question to [Search](https://docs.parallel.ai/search/search-quickstart) with `mode="fast"`. The EU endpoint also supports turbo and basic. Each result includes excerpts focused on the objective, so a separate Extract call is optional.

### Python

```python
def research(question, queries, top=5):
    found = client.search(
        objective=minimise(question),
        search_queries=[minimise(q) for q in queries],
        mode="fast",
    )
    return [
        {"url": r.url, "title": r.title, "excerpts": r.excerpts}
        for r in found.results[:top]
    ]
```

To read more content from a result, call Extract through the same EU client. Fast mode is the default. Advanced Extract is unavailable there.

### Python

```python
extracted = client.extract(
    urls=["https://en.wikipedia.org/wiki/Berlin"],
    objective="Berlin population and boroughs",
)
```

## Step 3: Build a prompt with numbered sources

The agent hands the sources to a model with instructions to cite them. Use a model hosted where your residency requirement says it should be.

### Python

```python
def build_prompt(question, sources):
    blocks = [
        f"[{i}] {s['title']}\n{s['url']}\n" + "\n".join(s["excerpts"])
        for i, s in enumerate(sources, start=1)
    ]
    return (
        "Answer using only the sources below and cite them by number.\n\n"
        f"Question: {question}\n\n" + "\n\n".join(blocks)
    )
```

## Step 4: Run it

### Python

```python
if __name__ == "__main__":
    question = "What does the EDPB say counts as an international data transfer under the GDPR?"
    sources = research(
        question,
        queries=["EDPB guidelines international transfer", "GDPR Chapter V transfer definition"],
    )
    for s in sources:
        print("-", s["title"], "|", s["url"])
    print("prompt characters:", len(build_prompt(question, sources)))
```

The agent prints the European Data Protection Board pages it found, then the size of the prompt it built for the model.

## What stays in the EU

EU data residency covers Search API requests in turbo, fast, and basic modes, and Extract API requests in fast mode, sent to the EU endpoint. Queries, objectives, results, excerpts, and inference stay in the EU, with zero data retention. Content-free billing, metrics, and edge logs go to the US. Extract sends URLs to the public page cache outside the EU and can fetch uncached pages live. EU Search serves results from the index and makes no live fetches. Only Extract fetches pages live. Your model call runs wherever your model provider hosts it. See the [EU data residency docs](https://docs.parallel.ai/resources/eu-data-residency).

## What to add before production

- A data processing agreement with each provider.
- Decide whether Extract may fetch pages live. Set `advanced_settings.fetch_policy.timeout_seconds` to 0 for cache-only extraction; uncached URLs then return an error.
- Retention rules for anything the agent stores.
- Tests with your own queries in your users' languages.

For more on the API, see the [Search](https://parallel.ai/products/search) product page.

## FAQ

### How do I use Parallel's EU endpoint?

All customers can use the EU endpoint with their existing API key. No enterprise agreement is required. Set the Python client's `base_url` to `https://eu.parallel.ai`. Set Search mode to turbo, fast, or basic. The default, advanced, is unavailable and returns a 422 error. Extract uses fast mode by default; advanced is unavailable there.

### Does the EU endpoint keep all data in the EU?

No. Queries, objectives, results, excerpts, and inference stay in the EU, with zero data retention. Content-free billing, metrics, and edge logs go to the US. Extract sends URLs to the public page cache outside the EU and can fetch uncached pages live. EU Search serves results from the index and makes no live fetches. Only Extract fetches pages live.

### Can I use the Extract API on the EU endpoint?

Yes, in fast mode. Advanced Extract is unavailable on the EU endpoint.

### Can I use any LLM with this agent?

Yes. The agent produces a prompt with numbered sources, so any model works. Pick one whose hosting matches your residency requirement.

## Sources

All accessed October 14, 2026.

- [Parallel: Search API Quickstart](https://docs.parallel.ai/search/search-quickstart)
- [parallel-web Python SDK on PyPI](https://pypi.org/project/parallel-web/)
