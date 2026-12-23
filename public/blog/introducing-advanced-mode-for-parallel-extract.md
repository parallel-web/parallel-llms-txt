# Introducing Advanced mode for Parallel Extract

We're introducing Advanced mode for [**Parallel Extract**](https://parallel.ai/products/extract) to make retrieving context from pages that require interaction or navigation more seamless for agents.

Extract's default mode, now called "Fast", is designed to quickly return critical context from web pages, including PDFs and JavaScript-heavy pages. Sometimes, however, websites bury critical information behind interactive elements designed for human visitors. Advanced exists to bypass those while respecting logged-in pages, paywalls, CAPTCHAs, and other bot deterrents.

Advanced mode for Extract is available today at $5 per 1,000 requests.

Customers like Eudia, who have been critical partners in the design of Advanced mode for Extract, are already using it in production agents:

> “Court and government sites are some of the hardest pages on the web to read, because their tables only appear after the page runs JavaScript. When we flagged this to Parallel, their team tested our exact pages that day, and advanced mode was live for us the next. Now we send the same URLs we already track and get back clean, labeled tables with every PDF link. That’s what we want from a partner: they treat our problems as their roadmap.”
>
> — Vareesh Bainwala, Eudia, AI Engineer, Eudia

## How Advanced mode works

Parallel Extract now supports two modes on POST /v1/extract: fast (the default) and advanced.

When you pass mode: "advanced" along with an objective, Advanced Mode uses a headless browser that clicks tabs, opens modals, browses pages, and fills out text (search bars) until it reaches the content in your objective.

[Extract Advanced mode: an agent asks for a URL and an objective, and Advanced follows links to the answer](https://cdn.sanity.io/files/5hzduz3y/production/212b7da2bc46a34eebcf5ad8d305557df2ccb421.mp4)

## What's new in the API

Alongside mode: "advanced", a few additions help you handle interactive pages cleanly in production:

- **final_url**: When a form submission or redirect moves the browser off the original URL, the response includes final_url so you know exactly where the extracted content came from.
- **Content-not-found warnings:** If Extract successfully reads the page but cannot find what your objective asked for, the response includes a warning.

## Fast vs. Advanced in practice

### POST /v1/extract

```json
{
  "urls": ["https://example.com/pricing"],
  "objective": "Find the annual price of the Pro plan, behind the Monthly/Annual toggle",
  "mode": "advanced",
  "advanced_settings": {
    "fetch_policy": {
      "timeout_seconds": 120
    }
  }
}
```

Extract fetches the page, sees that only monthly prices are visible, clicks the Annual toggle, and returns the annual Pro plan pricing in the standard Extract response format.

## Scope and limitations

Extract Advanced mode is built for **reading pages that require interaction**, not for bypassing access controls or taking actions on a user's behalf:

- **No logins, paywalls, or captchas:** Advanced mode does not log in, create accounts, pay, or solve captchas. URLs behind access controls return a per-URL error.
- **Read-only:** Extract returns data; it does not transact.
- **Region availability:** Extract Advanced mode is not yet available on the EU endpoint

## Getting started

You can try Extract Advanced mode today on any POST /v1/extract request:

- **Set mode: "advanced"** in your request body (the legacy "default" value continues to map to "fast"). 
- **Write a specific objective.** Tell the browser what to find, for example: "the annual price of the Pro plan
- **Adjust your timeouts.** Because interactive pages can take up to 2 minutes, set your client timeout to at least 5 minutes, or cap live fetching with advanced_settings.fetch_policy.timeout_seconds.

Advanced mode is available today for the [Extract API](https://docs.parallel.ai/extract/extract-quickstart). Try it in the [Parallel Playground](https://platform.parallel.ai/home) or [Parallel MCP](https://parallel.ai/mcp).

[Read the docs](https://docs.parallel.ai/extract/modes) / [Get an API key](https://platform.parallel.ai/home) / [Parallel for ChatGPT](https://openai.com/business/plugins/parallel-search/) / [Parallel for Claude](https://claude.com/marketplace/plugins/parallel-search)
