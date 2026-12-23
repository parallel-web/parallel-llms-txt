# How to build a personal AI agent with live flights, hotels, shopping, and places data

Building a personal AI agent that can plan a trip or run an errand comes down to choosing which tools it calls, what it remembers about the user, and when it speaks up on its own. This guide covers the architecture, Python tool schemas and a token-saving dispatcher, the Claude tool-use loop, Monitor alerts for fare drops, and production notes on latency, cost, and privacy.

To build a [personal AI agent](https://parallel.ai/learn/personal-ai-agent), give a tool-calling model a small set of tools that return live, structured data, a profile of the person it works for, and a way to come back later with news. This walkthrough builds a travel-and-errands agent in Python with Claude and Parallel's Flights, Hotels, Shopping, and Places APIs as tools, then adds a Parallel Monitor so the agent can message the user when a fare drops. Every Parallel call in it was run live on December 10, 2026.

## What the agent does

The test request is one a real user would send in a chat window:

_"Plan a weekend in Chicago, March 12 to 14. I want a nonstop flight from SFO under $250, a 4-star hotel under $300 a night with free cancellation, and somewhere for dinner near the hotel that's open Saturday."_

That takes three lookups: one per kind of data. The agent should pick the arguments for each, read the results, and reply with a short plan: a flight, a hotel, two or three dinner options, and a link for each. It shouldn't book anything. Parallel returns options with links to where the user books or buys; it doesn't hold inventory or check out carts, and the agent's job ends at a confirmed recommendation and a link.

## Architecture

Four parts, each kept as simple as the job allows.

| Part | Choice in this guide | Why |
| --- | --- | --- |
| Model | Claude Opus 5.5 (`claude-opus-5-5`) via the Anthropic Messages API | Native [tool calling](/learn/tool-calling); any Claude model with tool use runs the same loop |
| Tools | Parallel Flights, Hotels, Shopping, and Places | One request returns structured results with prices and links |
| Memory | A profile dict injected into the system prompt | Home airports, hotel class, and diet change rarely; a database row is enough |
| Channel | Any chat surface, plus a webhook for alerts | The loop takes a list of messages, so SMS, iMessage, Slack, or a web app all work |

**Request flow for the travel agent**

```text
 user ──▶ agent loop ──▶ Claude (system prompt + profile)
              ▲                 │ tool_use
              │                 ▼
              │           dispatcher ──▶ Parallel Flights / Hotels
              │                 │        Shopping / Places
              │                 ▼
              └──── tool_result (trimmed JSON)

 Parallel Monitor ──▶ your webhook ──▶ message to user
```

## Step 1: Set up the clients and the profile

Install both SDKs. The Parallel package on PyPI is `parallel-web`; this guide used version 1.8.0, and `anthropic` 2.20.0.

### Install

```bash
pip install anthropic parallel-web
```

The profile is plain data. Put only what the agent needs to plan trips into it, and inject it into the system prompt so the model applies it without being told each time.

### Clients, profile, and system prompt

```python
import json
from anthropic import Anthropic
from parallel import Parallel

claude = Anthropic()      # reads ANTHROPIC_API_KEY
parallel = Parallel()     # reads PARALLEL_API_KEY

PROFILE = {
    "name": "Sam",
    "home_airports": ["SFO", "OAK"],
    "cabin": "economy",
    "seat": "aisle",
    "hotel_min_class": 4,
    "diet": "vegetarian-friendly",
    "currency": "USD",
}

SYSTEM = f"""You are Sam's travel and errands agent.
Known preferences: {json.dumps(PROFILE)}
Use the tools for any price, schedule, or opening hours. Never guess them.
Show options with prices and links. You cannot book or buy: hand the
user the link and ask them to confirm before anything is purchased."""
```

## Step 2: Define the four tools

Each tool schema mirrors the field names of the Parallel request it maps to, so the dispatcher can pass the model's arguments straight through. Keep the schemas small: the required fields plus the filters users actually ask for. Every extra property is something the model has to read on every turn and can get wrong. The Flights API, for example, also takes cabin, airline, departure-hour, and duration filters; add them when your users ask for them.

### Flights and hotels tool schemas

```python
FLIGHTS_TOOL = {
    "name": "search_flights",
    "description": "Live flight options with prices and booking links.",
    "input_schema": {
        "type": "object",
        "properties": {
            "origins": {"type": "array", "items": {"type": "string"},
                        "description": "IATA airport or metro codes"},
            "destinations": {"type": "array", "items": {"type": "string"}},
            "departure_date": {"type": "string", "description": "YYYY-MM-DD"},
            "return_date": {"type": "string", "description": "YYYY-MM-DD"},
            "max_stops": {"type": "integer", "minimum": 0, "maximum": 2},
            "max_price": {"type": "number",
                          "description": "Total for all travelers"},
            "sort": {"type": "string", "enum": ["best", "price", "duration"]},
        },
        "required": ["origins", "destinations", "departure_date"],
    },
}
HOTELS_TOOL = {
    "name": "search_hotels",
    "description": "Live hotel and rental options with nightly prices.",
    "input_schema": {
        "type": "object",
        "properties": {
            "location": {"type": "string"},
            "check_in_date": {"type": "string"},
            "check_out_date": {"type": "string"},
            "hotel_classes": {"type": "array", "items": {"type": "integer"}},
            "max_price": {"type": "number", "description": "Per night"},
            "free_cancellation": {"type": "boolean"},
        },
        "required": ["location", "check_in_date", "check_out_date"],
    },
}
```

Two descriptions carry real meaning. Flights `max_price` is the total for all travelers, and Hotels `max_price` is per night before taxes and fees. Saying so in the schema stops the model from passing a per-person fare or a stay total.

### Shopping and places tool schemas

```python
SHOPPING_TOOL = {
    "name": "search_products",
    "description": "Products for sale across stores, with prices and links.",
    "input_schema": {
        "type": "object",
        "properties": {
            "search_queries": {"type": "array", "items": {"type": "string"}},
            "objective": {"type": "string"},
            "max_price": {"type": "number"},
            "condition": {"type": "string",
                          "enum": ["new", "used", "refurbished", "any"]},
        },
        "required": ["search_queries"],
    },
}
PLACES_TOOL = {
    "name": "search_places",
    "description": "Local businesses with address, hours, and phone.",
    "input_schema": {
        "type": "object",
        "properties": {
            "query": {"type": "string"},
            "location": {"type": "string",
                         "description": "City, neighborhood, or address"},
            "max_distance_km": {"type": "number"},
            "open_now": {"type": "boolean"},
        },
        "required": ["query", "location"],
    },
}
TOOLS = [FLIGHTS_TOOL, HOTELS_TOOL, SHOPPING_TOOL, PLACES_TOOL]
```

## Step 3: Write a dispatcher that trims results

The dispatcher maps a tool name to an SDK call and returns a string for the model. The important part is what it leaves out. A hotel result carries images, amenities, coordinates, check-in times, and a list of seller offers, and the model needs few of those to choose a hotel. Each extra field is input tokens on this turn and on every later turn of the conversation, because tool results stay in the message history.

In one hotel search for this request (five results, December 10, 2026), the full results serialized to 6,576 characters of JSON. The trimmed rows below came to 1,184. Keep the `url` on every row: it's what the user taps to book or buy.

### Helpers that flatten flight legs and opening hours

```python
def leg(l):
    if not l:
        return None
    return {"from": l.departure_airport, "to": l.arrival_airport,
            "departs": l.departure_time, "arrives": l.arrival_time,
            "stops": l.stops,
            "flights": [f"{s.airline} {s.flight_number}" for s in l.segments]}

def hours(p, day="saturday"):
    days = getattr(p.opening_hours, day, None) or []
    return [f"{h.opens}-{h.closes}" for h in days]
```

The `hours` helper is fixed to Saturday for this request. In your own agent, pass the day the user cares about, or return the whole week if the conversation is open-ended.

### Dispatcher: one SDK call per tool, compact JSON back

```python
def run_tool(name, args):
    opts = {"advanced_settings": {"max_results": 5}}
    if name == "search_flights":
        r = parallel.flights.search(**args, **opts)
        rows = [{"price": f.price, "url": f.url, "out": leg(f.outbound),
                 "back": leg(f.inbound)} for f in r.results]
    elif name == "search_hotels":
        r = parallel.hotels.search(**args, **opts)
        rows = [{"name": h.name, "class": h.hotel_class, "rating": h.rating,
                 "per_night": h.price_per_night, "total": h.total_price,
                 "free_cancel": h.free_cancellation, "url": h.url}
                for h in r.results]
    elif name == "search_products":
        r = parallel.shopping.search(**args, **opts)
        rows = [{"title": p.title, "store": p.merchant, "price": p.price,
                 "availability": p.availability, "url": p.url}
                for p in r.results]
    elif name == "search_places":
        r = parallel.places.search(**args, **opts)
        rows = [{"name": p.name, "address": p.address, "rating": p.rating,
                 "km": p.distance_km, "phone": p.phone, "url": p.url,
                 "saturday": hours(p)} for p in r.results]
    else:
        raise ValueError(f"unknown tool {name}")
    if not rows:
        return "No results. Relax one filter (price, stops, class) and retry."
    return json.dumps(rows, default=str)
```

The empty-results message matters more than it looks. Our first test asked for a round trip SFO to Chicago under $250 total, nonstop, and got zero results. A bare `[]` leaves the model to guess why; a sentence telling it to relax a filter gives it a next move. Searching each direction one way fixed it, since one-way searches can mix airlines.

## What the tools returned for the Chicago request

We fed the dispatcher the arguments a model would produce for the request above and recorded the output. These are single runs from December 10, 2026; prices move, so treat them as an illustration of the shape of the data.

**search_flights** with `origins: ["SFO"]`, `destinations: ["ORD", "MDW"]`, `departure_date: "2027-03-12"`, `max_stops: 0`, `max_price: 250`, `sort: "price"`:

| Flight | Departs | Arrives | Price | Link goes to |
| --- | --- | --- | --- | --- |
| United UA 2677 | 05:00 | 11:25 | $212 | united.com |
| American AA 1253 | 10:29 | 16:59 | $212 | aa.com |
| American AA 1670 | 12:15 | 18:54 | $212 | aa.com |
| United UA 2397 | 12:42 | 19:03 | $212 | united.com |
| American AA 2174 | 17:39 | 23:55 | $212 | aa.com |

All five were SFO to O'Hare nonstops. Times are local to each airport.

**search_hotels** with `location: "River North, Chicago"`, March 12 to 14, `hotel_classes: [4]`, `max_price: 300`, `free_cancellation: true`:

| Hotel | Per night | Total returned | Rating tier |
| --- | --- | --- | --- |
| Millennium Hotel Knickerbocker Chicago | $184.50 | $409 | excellent |
| Sports Illustrated Resorts Chicago | $203.95 | $465 | great |
| Omni Chicago Hotel | $229.88 | $527 | great |
| Kinzie Hotel | $265.00 | $529 | great |
| Chicago Marriott Downtown Magnificent Mile | $265.00 | $590 | great |

Each total is more than two nights at the nightly rate. The nightly price filter is applied before taxes and fees, so tell the model, in the system prompt, to show the user the total.

**search_places** with `query: "vegetarian-friendly dinner restaurant"`, `location: "River North, Chicago"`, `max_distance_km: 1`:

| Place | Address | Saturday hours | Distance |
| --- | --- | --- | --- |
| PLANTA Chicago | 413 N Clark St | 11:00 to 22:30 | 0.78 km |
| True Food Kitchen | 1 W Erie St | 10:00 to 22:00 | 0.64 km |
| Penelope's Vegan Taqueria | 311 W Chicago Ave | 12:00 to 21:00 | 0.07 km |
| Mercadito | 108 W Kinzie St | 10:30 to 22:30 | 0.79 km |
| Sweetgreen, River North | 623 N State St | 10:00 to 22:00 | 0.70 km |

Each row also carried a phone number and the restaurant's own site. In a live conversation the model would pass the chosen hotel's address as `location`, which narrows the radius to the right block.

The errands side works the same way. A `search_products` call for a packable rain jacket under $150 returned five listings from Lands' End, Pactimo, and Amazon, from $18.97 to $59.98. Only one of the five included `availability`, because the API leaves out fields it can't confirm. Your system prompt should tell the model that a missing field means unknown, so it doesn't promise stock it can't see.

## Step 4: Run the agent loop

The Messages API returns `stop_reason: "tool_use"` when Claude wants a tool. The loop appends the assistant's content unchanged, runs every `tool_use` block, and sends back one `tool_result` per call, matched by `tool_use_id`. When the stop reason is anything else, the model has finished and the loop returns its text.

### Agent loop with the Anthropic Messages API

```python
def ask(messages, max_steps=8):
    for _ in range(max_steps):
        resp = claude.messages.create(
            model="claude-opus-5-5", max_tokens=2048,
            system=SYSTEM, tools=TOOLS, messages=messages)
        messages.append({"role": "assistant", "content": resp.content})
        if resp.stop_reason != "tool_use":
            return "".join(b.text for b in resp.content if b.type == "text")
        results = []
        for block in resp.content:
            if block.type != "tool_use":
                continue
            try:
                out, err = run_tool(block.name, block.input), False
            except Exception as e:
                out, err = f"{type(e).__name__}: {e}", True
            results.append({"type": "tool_result", "tool_use_id": block.id,
                            "content": out, "is_error": err})
        messages.append({"role": "user", "content": results})
    return "Stopped after too many tool calls."
```

Call it with `ask([{"role": "user", "content": "Plan a weekend in Chicago..."}])` and keep the `messages` list between turns; that list is the conversation memory. A few details from Anthropic's tool-use docs are worth knowing:

- Claude can return several `tool_use` blocks in one response. The Chicago request can produce flights, hotels, and places calls in a single turn, so running them concurrently (a thread pool is enough) cuts the wait to the slowest call.
- Errors go back as a `tool_result` with `is_error: true` and a message that says what went wrong. The model can then retry with different arguments; `max_steps` caps how often.
- Forced tool choice (`tool_choice` of `any` or `tool`) returns a 400 error on Claude Opus 5.5 and Sonnet 5.5. Leave it on `auto` and steer with the system prompt.
- Tool results are content from the web, so treat them as untrusted input. Don't let a tool result trigger a purchase, a message to a third party, or any other action without the user's confirmation.

## Step 5: Follow up with a Monitor

A [proactive agent](https://parallel.ai/learn/proactive-agent) messages the user first. When Sam says "tell me if that flight gets cheaper," create a Parallel Monitor with a natural-language query, a daily frequency, and your webhook. Monitor fires only when it finds something new, and it tracks changes from creation onward.

### Create a fare watch

```python
def watch(user_id, query):
    monitor = parallel.monitor.create(
        type="event_stream",
        frequency="1d",
        processor="lite",
        settings={"query": query},
        webhook={"url": "https://agent.example.com/hooks/parallel",
                 "event_types": ["monitor.event.detected"]},
        metadata={"user_id": user_id},
    )
    return monitor.monitor_id

monitor_id = watch(
    "sam",
    "Nonstop SFO to Chicago (ORD or MDW) one-way fares on March 12, 2027 "
    "dropping below $180 in economy",
)
```

Store the monitor ID against the user, and call `parallel.monitor.cancel(monitor_id)` when the trip is booked or the date passes. The same pattern covers restocks ("the Lands' End Squall jacket back in stock in size L") and price drops on any product.

The webhook arrives with a monitor ID and an event group ID. Verify the signature with the webhook secret from your Parallel settings, drop duplicate deliveries, fetch the events, and hand the text to whatever sends messages to the user.

### Minimal webhook handler (framework-agnostic)

```python
import base64, hashlib, hmac, json, os
from parallel import Parallel

parallel = Parallel()
SECRET = os.environ["PARALLEL_WEBHOOK_SECRET"]  # Settings > Webhooks
seen = set()  # use a database in production

def verified(headers, body: bytes) -> bool:
    key = base64.b64decode(SECRET.removeprefix("whsec_"))
    signed = f"{headers['webhook-id']}.{headers['webhook-timestamp']}."
    digest = hmac.new(key, signed.encode() + body, hashlib.sha256).digest()
    expected = base64.b64encode(digest).decode()
    return any(hmac.compare_digest(part.split(",", 1)[1], expected)
               for part in headers["webhook-signature"].split())

def on_webhook(headers, body: bytes, notify) -> int:
    if not verified(headers, body):
        return 401
    if headers["webhook-id"] in seen:
        return 200  # duplicate delivery
    seen.add(headers["webhook-id"])
    payload = json.loads(body)
    if payload["type"] == "monitor.event.detected":
        data = payload["data"]
        events = parallel.monitor.events(
            data["monitor_id"], event_group_id=data["event"]["event_group_id"])
        for event in events.events:
            if event.event_type == "event_stream":
                notify(data["metadata"]["user_id"], event.output.content)
    return 200
```

Wire `on_webhook` into Flask, FastAPI, or a serverless function, and return a 2xx quickly: Parallel retries other status codes with exponential backoff for up to 48 hours. A good `notify` doesn't forward the raw event. It appends the event to the user's conversation and calls `ask` again, so the agent can re-run `search_flights`, confirm the new fare, and send one useful message with a link.

## Production notes

**Latency.** Parallel's docs list these ranges per request. The slowest call in a turn sets the wait when calls run in parallel, and model time comes on top.

| API | Docs latency | Price | Default rate limit |
| --- | --- | --- | --- |
| Flights | 1 to 20 s | $5 per 1,000 requests | 120 per minute |
| Hotels | 2 to 4 s | $5 per 1,000 requests | 120 per minute |
| Shopping | 3 to 4 s | $5 per 1,000 requests | 120 per minute |
| Places | 1 to 5 s | $1 per 1,000 (`fast`), $5 per 1,000 (`advanced`, default) | 300 per minute |
| Monitor | ongoing | $3 per 1,000 checks (`lite`), $10 per 1,000 (`base`) | 300 creates per minute |

Flights has the widest range, so send a short "checking fares" message to the user before it returns.

**Cost per turn.** Parallel prices per request, and extra results within the cap cost nothing. The Chicago request used three requests at $5 per 1,000, or $0.015 in Parallel fees; adding the return flight makes it $0.02. Switching Places to `fast` mode cuts that call to $0.001. A daily `lite` Monitor runs one check per execution, so a 30-day fare watch is about 30 checks, or $0.09. Model tokens are the other half of the bill, and trimming tool results is the main lever you control there.

**Rate limits.** The limits cover all of your agent's traffic, not each end user. At 120 requests per minute, a burst of users asking for flights at the same moment can hit the limit, so queue calls and retry on 429 with backoff. Contact Parallel support for higher limits.

**Confirm before purchase.** The agent recommends; the user decides. Show the price, the total, and the cancellation terms, then ask for an explicit yes before anything leaves the chat.

**The last mile.** Parallel returns links to the airline, hotel, store, or venue. For most products, handing the user that link is the whole flow. If your agent completes checkouts itself, hand the link to a cloud browser with the user's delegated credentials only at that step. Our comparison of [computer use and APIs for personal agents](https://parallel.ai/articles/computer-use-vs-api-for-personal-agents) covers where each fits.

**Privacy.** Store only the profile fields you use, keep payment details out of the model context entirely, and put user IDs in Monitor `metadata` rather than names or email addresses. Parallel offers zero data retention for teams that need it, along with SOC 2 Type II compliance.

## Use Parallel MCP instead of hand-written tools

If you'd rather not maintain tool schemas, connect the agent to Parallel MCP at `https://mcp.parallel.ai/mcp`. Signed in with OAuth or an API key, it exposes flights, hotels, products, and places through two generic tools, `find_verticals` and `search_vertical`, at the same per-request prices as the API. Without sign-in, Places is available but Flights, Hotels, and Shopping are not.

The Anthropic Messages API can call a remote MCP server directly through its MCP connector (the `mcp_servers` parameter, in beta), so the loop above stays nearly the same and the dispatcher goes away. The trade-off is control: you can't trim results or rename fields, and the model spends a step discovering which vertical to call. Hand-written tools suit a product with a fixed set of jobs; MCP suits prototypes and general assistants. Setup steps for each client are on the [Parallel MCP page](https://parallel.ai/mcp).

## FAQ

**What do I need to build a personal AI agent?**

A model that supports tool calling, tools that return live data the model can read, somewhere to store the user's preferences and conversation, and a channel to talk to the user. This guide uses Claude through the Anthropic Messages API, Parallel's Flights, Hotels, Shopping, and Places APIs, a Python dict for the profile, and a webhook for alerts.

**Which AI agent tools does a travel agent need?**

At minimum, flight search, hotel search, and local places search. Shopping search covers errands like gear for the trip, and a monitoring tool lets the agent follow up on fare drops or restocks. Our guide to the [flight search API](https://parallel.ai/articles/flight-search-api) compares flight data options in more detail.

**Can the agent book the flight or hotel itself?**

Not with these APIs. Parallel returns options with links to the airline, hotel, or store, and the user books there. Teams that want the agent to finish a booking pass that link to a cloud browser for the checkout step, with the user's confirmation.

**How much does each conversation turn cost?**

Parallel fees depend on how many tool calls the model makes. Flights, Hotels, and Shopping cost $5 per 1,000 requests, and Places costs $1 or $5 per 1,000 depending on mode, so a turn with three calls costs $0.015 or less as of December 2026. Model token costs are separate.

**Can I use a model other than Claude?**

Yes. The tool schemas are JSON Schema and the dispatcher is plain Python, so the same tools work with any model API that supports function calling. Only the loop's message format changes.

[Get a Parallel API key and start building](https://docs.parallel.ai/home), or read more about [Parallel for Personal Agents](https://parallel.ai/solutions/personal-agents).

Related reading: [Personal AI agent](https://parallel.ai/learn/personal-ai-agent) / [Proactive agent](https://parallel.ai/learn/proactive-agent) / [Tool calling](https://parallel.ai/learn/tool-calling) / [Computer use vs. APIs for personal agents](https://parallel.ai/articles/computer-use-vs-api-for-personal-agents) / [Flight search API](https://parallel.ai/articles/flight-search-api)
