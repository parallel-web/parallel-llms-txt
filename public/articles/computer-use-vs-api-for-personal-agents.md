# Computer use vs. structured APIs: when should a personal agent open a browser?

Computer use agents can do almost anything a person can do in a browser, but every click costs a model turn, so builders of personal agents have to decide which jobs deserve one. This guide covers the token math behind a browser session, why long action chains fail, where cloud browsers belong, and a hybrid pattern with a decision table.

A personal agent should open a browser when it has to act: check out a cart, sign in with credentials the user delegated, fill a form, or use a site that has no API. For research steps like finding flights, comparing hotel rates, pricing a product across stores, or picking a restaurant nearby, a structured API call is cheaper, faster, and more predictable, because it returns typed fields with a link in one round trip instead of dozens of model turns over screenshots.

Most production personal agents end up using both. The agent researches through APIs, shows the user a short list, and only opens a [cloud browser](https://parallel.ai/learn/headless-browser-api) once there's a specific URL and a specific action to take on it.

## How a computer use agent spends a step

A [computer use agent](https://parallel.ai/learn/browser-agent) runs a loop. The model looks at the screen, picks one action (click at a coordinate, type text, scroll, press a key), your executor performs it, and a fresh screenshot goes back to the model. Anthropic's [computer use tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) describe this exchange, and OpenAI's [computer use guide](https://developers.openai.com/api/docs/guides/tools-computer-use) describes the same three steps: send a task, execute the returned actions, return a screenshot.

Each pass through that loop is a full model request. Three things make the requests add up:

- **Fixed overhead per request.** Declaring Anthropic's current computer use toolset adds about 4,500 input tokens to every request (about 4,520 on most supported models), covering the tool definitions and the tool use system prompt.
- **Screenshots are image input.** Anthropic's docs put each screenshot at roughly 1,000 to 1,800 input tokens. OpenAI's guide also bills screenshots as image input.
- **History grows.** Every request resends the conversation so far, screenshots included. On Claude Opus 5.5, Sonnet 5.5, and Haiku 5.5, Anthropic advises against pruning earlier screenshots from the history, because removing one invalidates the thinking blocks that follow it.

Then there's the web itself. A flight search on a travel site means a page load, a cookie banner, an origin field with autocomplete, a date picker that takes several clicks to reach the right month, a results page that loads in stages, filters, and sometimes a bot check. A person does that in a minute or two without thinking about it. An agent does it one screenshot at a time, and every step is a chance to misread a price or click the wrong date.

## Errors compound across steps

Long action chains are fragile in a way single calls aren't. If each step in a 25-step session goes right 98% of the time, and a mistake anywhere spoils the result, the whole session comes out right about 60% of the time (0.98 to the 25th power). At 99% per step it's about 78%. Those figures are plain arithmetic for illustration. Good agents do notice and recover from many mistakes. Recovery costs more steps, more screenshots, and more time.

A structured call has one place to fail. The agent sends parameters, and either the response comes back with results or it returns an error the code can handle. The agent never has to decide whether the number it just read was the fare for one traveler or two, because the response says so in a field.

## An illustrative token estimate

This is a worked estimate from published prices, and nobody measured it. It counts model tokens only, for one 25-step browser research session such as finding a hotel on a travel site.

Assumptions, with sources:

- 25 steps, one model request per step (assumption).
- About 4,520 tokens of toolset overhead per request ([Anthropic computer use docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool), read December 10, 2026).
- 500 tokens for the user's task and system instructions (assumption).
- 1,400 tokens per screenshot, the middle of Anthropic's 1,000 to 1,800 range, with every screenshot kept in history as Anthropic advises for the 5.5 models.
- 200 output tokens per step for the action and a short note, with extended thinking off (assumption; thinking adds output tokens).
- Claude prices per million tokens as of December 2026, from [Anthropic's pricing page](https://platform.claude.com/docs/en/about-claude/pricing): Opus 5.5 at $4 input and $20 output, Sonnet 5.5 at $2 and $10, Haiku 5.5 at $0.10 and $0.50 for prompts up to 100,000 tokens. Cached reads cost $0.20, $0.10, and $0.01, and five-minute cache writes cost $5, $2.50, and $0.125.

Under those assumptions the session sends about 640,500 input tokens in total (the last request alone is about 44,800) and produces 5,000 output tokens.

| Model | Without prompt caching | With prompt caching |
| --- | --- | --- |
| Claude Opus 5.5 | about $2.66 | about $0.44 |
| Claude Sonnet 5.5 | about $1.33 | about $0.22 |
| Claude Haiku 5.5 | about $0.07 | about $0.01 |
| One Parallel Hotels call | $0.005 per request | $0.005 per request |

The Parallel path still needs the model to read the results. In our single run on December 10, 2026, five hotel results came back as about 5,400 characters of JSON, roughly 1,400 tokens by the usual four-characters-per-token rule, or about one screenshot's worth. Add a turn to make the call and a turn to read the answer, and the whole research step on Sonnet 5.5 lands around a cent.

Two things are worth saying plainly about this table. Prompt caching matters a lot, so a well-built browser agent costs far less than the uncached column. And on a small model like Haiku 5.5, the token bill for a browser session is a few cents, close to the cost of the API route. The case for the API then rests on time and reliability: 25 model requests plus 25 rounds of page loads take minutes, and every one of them is a step that can go wrong. Browser runtime is billed separately too; Browserbase, for example, [lists](https://www.browserbase.com/pricing) $0.10 to $0.12 per browser hour after plan allowances as of December 2026.

## What the measured comparisons say

Parallel ran side-by-side tests before launching its travel, shopping, and local endpoints. In Parallel's launch tests, on the same research tasks, Parallel was 14x faster and 4x cheaper per correct answer compared to computer use, with accuracy that matched or exceeded it ([Parallel for Personal Agents announcement](https://parallel.ai/blog/personal-agents)). The methodology hasn't been published, so treat it as Parallel's own result.

The other figure comes from a team that made the switch. Manus says local research for Cue, its personal agent, now returns structured results from Parallel's Places API in about two seconds, where browser research used to take 8 to 14 minutes. Tao Zhang, Manus's co-founder and CPO, described the old path as "minutes of map browsing and page-by-page research done by an agent using a browser."

## Where computer use and cloud browsers fit

Browser agents earn their cost at the last mile. Some steps have no API, need the user's identity, or change something in the world:

- **Checkout.** Paying for a cart on a merchant's site, with the user's saved payment method and their approval.
- **Signing in with delegated credentials.** Reading loyalty points, an order status, or a reservation that only exists inside the user's account.
- **Forms.** Booking a table through a widget, requesting a callback, or filling a government appointment form.
- **Sites with no API.** A small hotel's own booking engine, a local business's ordering page, or an internal tool.

Cloud browser platforms such as [Browserbase](https://www.browserbase.com/) handle the infrastructure for this: isolated browser sessions, proxies, and captcha handling on paid plans, so the agent's actions run somewhere other than the user's laptop. Browserbase is also a Parallel partner, and [web search for Browserbase is powered by Parallel](https://parallel.ai/blog/browserbase-search-powered-by-parallel).

Parallel doesn't book flights or check out carts. Its Flights, Hotels, Shopping, and Places endpoints return options with links to where the user books or buys, which is what a browser session needs as its starting point.

## The hybrid pattern: research by API, act in a browser

**Two paths for a personal agent task**

```text
  User: "Find a hotel near Union Square, Mar 11-13"
                         │
                         ▼
             ┌───────────────────────┐
             │     Personal agent    │
             └───────────┬───────────┘
          research       │        act
      ┌──────────────────┴──────────────────┐
      ▼                                     ▼
┌──────────────────────┐        ┌──────────────────────┐
│ Parallel Hotels API  │        │ Cloud browser or user│
│ 1 call, typed fields │──url──▶│ opens the chosen url │
│ price, rating, url   │        │ signs in, books, pays│
└──────────────────────┘        └──────────────────────┘
```

The research step is one call. This sample uses the Python SDK (`pip install parallel-web`) to find four- and five-star-class hotels with free cancellation under $350 a night, and returns a URL for each result that a browser step can open later.

### Research with Parallel, then hand the URL to a browser step

```python
import time
from parallel import Parallel

client = Parallel()  # reads PARALLEL_API_KEY

t = time.time()
hotels = client.hotels.search(
    location="Union Square, San Francisco",
    check_in_date="2027-03-11",
    check_out_date="2027-03-13",
    adults=2,
    max_price=350,  # per night, before taxes and fees
    hotel_classes=[4, 5],
    free_cancellation=True,
    sort="price",
    advanced_settings={"max_results": 5},
)
print(f"{len(hotels.results)} results in {time.time() - t:.1f}s")

for h in hotels.results:
    print(f"{h.name}: ${h.price_per_night}/night, {h.rating}, {h.url_kind}")
    print(f"   {h.url}")

pick = hotels.results[0]
# Research ends here. Booking is the last mile: hand pick.url to a
# cloud browser session (or to the user) only once they approve.
```

In a single run on December 10, 2026, this returned five hotels in 3.9 seconds. Each had a nightly price, a total, a rating tier, and a `url_kind` field. Some links pointed at the hotel's own website (`property_website`) and others at a dated booking page on an online travel agency (`booking_page`), so the browser step starts on a page that already has the dates and guest count filled in.

The same shape works across the other endpoints. A [flight search API](https://parallel.ai/articles/flight-search-api) call returns itineraries with a link to the airline's site, a [hotel search API](https://parallel.ai/articles/hotel-search-api) call returns properties and sellers, Shopping returns store product pages, and Places returns each business's own site and phone number. The browser opens only the one link the user picked.

## Replace heartbeat browser loops with Monitor

Personal agents often need to follow up: tell me when this fare drops, when this jacket is back in stock, when a table opens up. A common first build is a heartbeat: wake the agent on a schedule and have it open a browser and check the page again. Each check is a full browser session with all the costs above, and most checks find nothing new.

A [proactive agent](https://parallel.ai/learn/proactive-agent) can hand that watching to Parallel's [Monitor API](https://parallel.ai/products/monitor) instead. You describe what to watch in natural language, pick a frequency from hourly to monthly, and Monitor sends a webhook only when it detects something new. A daily lite monitor runs about 30 checks a month, roughly nine cents at $3 per 1,000 checks. The browser comes back into the loop only when the alert means it's time to act.

## How to choose

| Task | Research API | Browser | Both |
| --- | --- | --- | --- |
| Find flights for given dates, budget, and stops | Yes |  |  |
| Compare hotel rates near a location | Yes |  |  |
| Compare a product's price across stores | Yes |  |  |
| Find open restaurants or shops nearby | Yes |  |  |
| Book a flight or hotel the user picked |  | Yes |  |
| Check out a cart with the user's payment method |  | Yes |  |
| Read loyalty points or an order behind a login |  | Yes |  |
| Fill a form on a site with no API |  | Yes |  |
| Find the best deal, then buy it |  |  | Yes |
| Watch for a price drop, then act on it | Monitor |  | Yes |

A simple rule covers most of the table. If the task ends in a decision, use structured calls. If it ends in a change to the user's account, a payment, or a submitted form, use a browser, and make sure the user approves first. When it's both, do the research by API and pass a single URL to the browser.

For a broader view of how these parts fit into one product, see [what a personal AI agent is](https://parallel.ai/learn/personal-ai-agent) and the [launch post](https://parallel.ai/blog/personal-agents).

## FAQ

**What is a computer use agent?**

A computer use agent is an AI model that operates a computer or browser the way a person does, by reading screenshots and sending mouse and keyboard actions. Anthropic, OpenAI, and others offer computer use tools through their APIs. Each action is a separate model request, which makes computer use flexible but slower and more token-hungry than a direct API call.

**Is a cloud browser the same as computer use?**

No. A cloud browser is the infrastructure: a remote browser session the agent can control, with isolation and proxies. Computer use is one way to drive it, by having a model read screenshots. Agents can also drive a cloud browser with scripted code or tools that read the page's DOM instead of screenshots.

**How much does a computer use session cost?**

It depends on the model, the number of steps, screenshot size, and caching. Using Anthropic's published prices as of December 2026, our illustrative 25-step estimate ranges from about $0.01 on Haiku 5.5 with caching to about $2.66 on Opus 5.5 without it, before browser runtime. Those numbers come from arithmetic on published prices.

**Can Parallel book a flight or check out a cart?**

No. Parallel is the research layer. Its Flights, Hotels, Shopping, and Places APIs return options with links to the airline, hotel, store, or business, and the user or a browser agent completes the booking or purchase from that link.

**When should an agentic browser be the first tool an agent reaches for?**

When there's no structured source for the data, or the data only exists inside the user's account. Examples are an order history behind a login, a booking widget on a small business's site, or an internal tool. For public research questions about flights, hotels, products, and places, start with a structured call.

Build the research layer for your agent with [Parallel for Personal Agents](https://parallel.ai/solutions/personal-agents), or go straight to the [docs](https://docs.parallel.ai/home).

Related reading: [Personal AI agent](https://parallel.ai/learn/personal-ai-agent) / [Proactive agent](https://parallel.ai/learn/proactive-agent) / [Flight search API](https://parallel.ai/articles/flight-search-api) / [Hotel search API](https://parallel.ai/articles/hotel-search-api) / [Browser agent](https://parallel.ai/learn/browser-agent)
