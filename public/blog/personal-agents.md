# Announcing Parallel for Personal Agents

## TL;DR

Personal agents now do the tasks people care about most: shop, plan travel, and find local places. We evolved the **Parallel Search** index and API to do these tasks faster, with fresher data, and with fewer tokens.

- **Parallel Search** now returns live, structured results for the tasks personal agents get most: shopping, flights, hotels, and places.
- **14x faster and 4x** lower cost per correct answer than using a browser.
- The same data powers alerts in the [**Monitor API**](https://docs.parallel.ai/monitor-api/monitor-quickstart) when things change
- Four new endpoints (Shopping, Flights, Places, Hotels) in the [API](https://docs.parallel.ai/getting-started/overview), [CLI](https://docs.parallel.ai/integrations/cli), and [MCP](https://parallel.ai/mcp).

[Parallel for Personal Agents](https://cdn.sanity.io/files/5hzduz3y/production/b62ef019479f4051aade6fbb8a3ee8bb09162284.mp4)

Adoption of personal agents is growing fast. People ask them to plan trips, compare products, find a place to eat, and watch for the right moment to buy. These tasks need information that is current to the minute: live fares, product stock, opening hours.

General web search doesn't carry that data reliably. So agents today spin up browsers in the cloud and go to the source: the booking portal, the store page, the map listing. It's functional, but it's slow. Consumers, and thereby their agents, expect rapid and reliable responses. Moreover, once these applications grow to a meaningful customer base, the cost for each click, scroll, and page render in tokens becomes unreasonable. Agents need specialized tools that supply both the freshness and reliability consumers demand, and help personal agent providers maximize their token-efficiency.

Today we're releasing the next evolution of **Parallel Search**, built for these tasks. Our web index now covers products, flights, hotels, and places with live, structured data. An agent gets the answer in one call. No rendering, no clicking, no parsing.

“For Tomo to feel like magic, it has to get the flight right the first time. Parallel gives Tomo complete trips at the right fare in a single request, with flat pricing we can forecast as we scale to millions of users.”

Raymond Chen, Co-Founder and CTO, Tomo

Tomo finding nonstop SFO to ORD flights and a direct booking link with Parallel Flights.

Video: Tomo finding nonstop SFO to ORD flights and a direct booking link in iMessage with Parallel Flights: https://parallel.ai/blog/personal-agents/tomo-flights.mp4

## 14x faster and 4x cheaper than browsing

To answer a question like "find me a direct flight to LA on Friday under $200," most agents today will launch a cloud browser for the agent to steer like a human. Each action, from clicks to scrolling, uses tokens.

Interactive demo: the same request sent to a personal agent that uses a browser and to one that uses Parallel, for Shopping, Flights, Places, and Hotels.

Shopping: A new Nintendo Switch 2 for under $500 from a store that has it in stock to ship now. Browser: 244 seconds. Parallel: 31 seconds.

Flights: Round trip from SFO or Oakland to JFK or Newark for 2 adults and my 7-year-old, leaving January 15, 2027 and coming back January 19. Nonstop only, leaving after 8am both ways, under $1,500 total, and no Spirit or Frontier. Browser: 227 seconds. Parallel: 15 seconds.

Places: Italian restaurant within 1 km of Union St and Fillmore St in San Francisco that's open right now and rated 4.5 or higher. Browser: 101 seconds. Parallel: 17 seconds.

Hotels: Hotel near Union Square in San Francisco for January 14 to 16, 2027, for 2 adults and 2 kids (ages 6 and 9). 4 stars or better, guests rate it 4.5 or higher, free cancellation, and under $350 a night before taxes. Browser: 77 seconds. Parallel: 18 seconds.

Figure 1: Recorded runs of the same request, played back at the selected speed. Pick a category to compare.

**Parallel** gives agents the answer directly. In side-by-side tests on the same research tasks, **Parallel** was **14x faster and 4x cheaper** per correct answer compared to computer use, with accuracy that matched or exceeded it.

### Manus researches locations 300x faster with Parallel

“Finding local information is one of the most common things our users ask Cue, our personal agent to do, and it used to mean minutes of map browsing and page-by-page research done by an agent using a browser. With Parallel’s Places API, Cue cuts through that process to quickly surface useful local options, with structured results it can use right away, making it easier for users to find the right places.”

Tao Zhang, Co-Founder and Chief Product Officer, Manus

Cue by Manus uses Parallel’s Places API to pull structured local options into its Trip Planner in about 2 seconds.

Cue by Manus Trip Planner on mobile showing Itinerary Assistant, Packing Assistant, and Booking Assistant collaborating on a 3-day Kyoto trip with temples, shopping, and local food. https://parallel.ai/blog/personal-agents/manus-cue-trip-planner-mobile.webp

## Fresh answers agents can act on

Truly personal agents go beyond a question-and-answer chat. They help people get things done: booking the flight, ordering the gift, picking the restaurant. These tasks run on information that's current to the minute, like live fares, stock availability, and opening hours. When agents have the right information, they get the task right the first time, and that's what keeps people coming back.

**Parallel for Personal Agents** returns structured, live results across the categories people ask about most:

- **Shopping:** product listings with prices, availability, and images, with links to the store's product page
- **Places:** restaurants and businesses with opening hours, contact details, and locations
- **Flights:** live fares and schedules, with links straight to where you can book
- **Hotels:** availability, nightly and total prices, and photos, with direct booking links

Every result is built for machines. Agents get clean, structured data in a single call, with no page rendering, clicking, or parsing.

Diagram comparing a cloud browser agent with Parallel for the request “Find me a 4-star hotel in SF this weekend under $250/night”:

Cloud browser agent (many round trips): launches a cloud browser, then loops between browser actions and model turns (Open site, Type city, Pick dates, Set guests, Search, Wait, Filter 4+ stars, Scroll, Compare rates) before parsing rendered HTML to reply. Every step spends tokens and time.

Agent + Parallel (1 call): sends one structured query (San Francisco, Fri to Sun, 4+ stars, Under $250/night) to the Parallel Search index and receives structured hotel results with live availability, nightly rates, and direct booking links. No rendering, no clicking, no parsing.

Figure 2: Illustrative hotel search workflow. Browser runs vary by site. In side-by-side tests on the same tasks, Parallel was 14× faster and 4× cheaper per correct answer.

## Agents that follow up

An agent that only searches when asked is a conversational search engine. A personal assistant works proactively on your behalf. It tells you the fare dropped, the jacket is back in stock, or your favorite restaurant changed its holiday hours, before you think to ask.

Today, most agents do this with heartbeats: waking up on a schedule, opening a browser, and checking the web themselves. Every check costs a full browser session, even when nothing has changed.

[**Parallel Monitor**](/products/monitor) takes that work off the agent. Monitors check the web on the schedule you set and fire a webhook only when something material changes, such as:

- Flight fares reaching the right time to buy
- Hotel rooms opening up on sold-out dates
- Product restocks and price drops
- Local businesses changing their hours

Illustration: a Parallel Monitor tracking Kotn Women's Merino Crewneck at kotn.com across Monday ($128), Tuesday ($128), Wednesday ($118), Thursday ($118), and Friday ($88). When the price drops below the $95 target on Friday, the monitor fires a Webhook / MCP event and sends an agent notification: “Kotn sweater dropped to $88. In stock in size S, below $95 target” with a Buy now link.

Figure 3: Illustrative price monitor tracking a Kotn Merino Crewneck across five daily checks and firing an alert when Friday’s price drops below the $95 target.

Your agent sleeps until there's something worth acting on. For that to work, monitoring must be exceptionally reliable, ensuring users receive high-confidence alerts ("price dropped!") when meaningful changes occur. It also has to be cheap enough to check often, so users catch the price they want before it's gone. **Parallel Monitor** is built for both.

## Get started

**Shopping**

```python
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

response = client.shopping.search(
    search_queries=["Nintendo Switch 2"],
    objective="A new Nintendo Switch 2 under $500 from a store that has it in stock to ship now",
    condition="new",
    max_price=500,
)

for product in response.results:
    print(product.title, product.price, product.availability, product.url)

```

**Flights**

```python
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

response = client.flights.search(
    origins=["SFO", "OAK"],
    destinations=["JFK", "EWR"],
    departure_date="2027-01-15",
    return_date="2027-01-19",
    adults=2,
    children=1,
    max_stops=0,
    departure_hours={"earliest": 8, "latest": 23},
    return_hours={"earliest": 8, "latest": 23},
    max_price=1500,
    exclude_airlines=["NK", "F9"],
)

for flight in response.results:
    print(flight.outbound.segments[0].airline, flight.price, flight.url)

```

**Places**

```python
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

response = client.places.search(
    query="Italian restaurant",
    location="Union St and Fillmore St, San Francisco",
    max_distance_km=1,
    open_now=True,
)

for place in response.results:
    print(place.name, place.address, place.phone, place.url)

```

**Hotels**

```python
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

response = client.hotels.search(
    location="Union Square, San Francisco",
    check_in_date="2027-01-14",
    check_out_date="2027-01-16",
    adults=2,
    children_ages=[6, 9],
    hotel_classes=[4, 5],
    min_rating=4.5,
    free_cancellation=True,
    max_price=350,
)

for hotel in response.results:
    print(hotel.name, hotel.price_per_night, hotel.total_price, hotel.url)

```

**Monitor**

```python
import os
from parallel import Parallel

client = Parallel(api_key=os.environ["PARALLEL_API_KEY"])

monitor = client.monitor.create(
    type="event_stream",
    frequency="1d",
    settings={"query": "Nintendo Switch 2 restocks and price drops"},
    webhook={
        "url": "https://example.com/webhook",
        "event_types": ["monitor.event.detected"],
    },
)

print(monitor.monitor_id)

```

Python SDK: Install with pip install parallel-web and set PARALLEL_API_KEY.

[**Parallel for Personal Agents**](/solutions/personal-agents/) is available today. Try the APIs in the [**Parallel Playground**](https://platform.parallel.ai/play/search) or get started with [**Parallel MCP**](/mcp).

[Read the docs](https://docs.parallel.ai/getting-started/overview) / [Get an API key](https://platform.parallel.ai/) / [Parallel for ChatGPT](https://openai.com/business/plugins/parallel-search/) / [Parallel for Claude](https://claude.com/marketplace/connectors/parallel-search)
