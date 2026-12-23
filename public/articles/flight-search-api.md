# Flight search APIs for AI agents: the options in 2026

Choosing a flight search API for an AI agent starts with whether your product sells tickets or finds flights and links travelers to book. This guide compares booking APIs like Duffel and Amadeus, metasearch partners like Skyscanner and Kiwi.com, Google's flight developer programs, and Parallel's Flights API on access, December 2026 pricing, and output, with a runnable example.

A flight search API takes an origin, a destination, and dates, and returns itineraries with fares. For an AI agent, the useful choice comes down to one question: does your product sell the ticket, or does it find the right flight and send the traveler to book it? If you sell tickets, you need a booking API such as Duffel, Amadeus Enterprise, Sabre, or Travelport, plus the commercial onboarding that comes with them. If your agent researches trips and links out, you need structured fares and a booking link in one call, which is what metasearch APIs and Parallel's Flights API provide.

The options also shifted in 2026. Amadeus decommissioned its self-service developer portal on July 17, 2026, and Kiwi.com has taken new Tequila partners by invitation only since May 2024, so many tutorials written before this year point at doors that are now shut to new sign-ups. We checked every vendor below against its own pages on December 10, 2026.

## Three kinds of flight API

1. **Booking and distribution APIs** (Duffel, Amadeus Enterprise, Sabre, Travelport). You search offers, then create an order and issue a ticket.
2. **Metasearch and affiliate APIs** (Skyscanner Travel API, Kiwi.com Tequila). You show prices from many airlines and agencies and earn commission when a traveler clicks through and books. Access is by partnership.
3. **Agent-oriented structured search** (Parallel Flights API). One request returns complete itineraries, fares, and a link to the airline's own booking page, priced per request.

## Booking and distribution APIs

These are the APIs you need when your company takes payment and issues tickets.

### Duffel

[Duffel](https://duffel.com/docs/guides/getting-started-with-flights) is the most approachable booking API for a startup. You can sign up and create a test access token from the dashboard in minutes. A search is an "offer request" with slices (origin, destination, date) and passengers; the response is a list of offers, each with slices, segments, airline, flight number, included baggage, and a `total_amount`. You then retrieve the chosen offer for its current price and create an order with passenger details and payment. The order comes back with the airline's booking reference.

Duffel's [pricing](https://duffel.com/pricing) as of December 2026: $3.00 per confirmed order, plus 1% of order value if you use Duffel's Managed Content (its IATA accreditation, so you don't need your own), and $2.00 per paid ancillary. Searches are free up to a 1,500:1 search-to-book ratio; beyond that, each excess search costs $0.005. That ratio matters for agents. An agent that runs many exploratory searches per booking, or searches for users who never book, can exceed it, and Duffel's own example puts 25,000 searches against 10 orders at $50 in excess fees.

### Amadeus

Amadeus for Developers used to be the default free flight API for side projects. That changed this year. The first-party page at developers.amadeus.com now reads: "Amadeus for Developers self-service portal has been decommissioned on July 17th, this website is for Amadeus Enterprise API Portal only." Before the shutdown, the same banner gave the year: "will be decommissioned on July 17th, 2026. Enterprise APIs remain available via the Enterprise portal."

What remains is the [Amadeus Enterprise API Portal](https://developers.amadeus.com/): access on request to more than 100 Enterprise APIs, a sandbox for approved customers, customized pricing, and a consultant who helps you choose an offer. Enterprise is a sound route for an established travel business with volume to justify a contract. It's no longer a weekend sign-up.

### Sabre and Travelport

Both are global distribution systems with large developer catalogs. [Sabre's Developer Hub](https://developer.sabre.com/guide/get-token/get-token.html) gives anyone a free account with test credentials for a subset of REST APIs, and its catalog includes multi-source shopping APIs such as Flight Shop Lite. Production requires agreeing commercial terms with a Sabre account team and receiving a PCC (pseudo city code), the workspace where reservations live.

[Travelport](https://developer.travelport.com/access-travelport-api) publishes a list price for developer access: USD $5,000 a year, with standard support and certification of your first product included; GDS services can add monthly fees. Its JSON API covers NDC, air, hotel, and payments, and trial credentials are available for its TripServices APIs.

## Metasearch and affiliate APIs

Skyscanner and Kiwi.com built large flight search products, and both have tightened who can use their data programmatically.

**Skyscanner.** The [Travel API](https://partners.skyscanner.net/contact/travel-api) is "available for commercial use only," with partners selected case by case. Skyscanner says it can't give access to students and non-commercial individuals, start-ups without a solid business plan and a built product, web development agencies, or businesses with fewer than 100,000 monthly active users. Successful applicants get an account manager and earn commission on referred bookings. The Flights Live Prices API returns real-time prices across Skyscanner's supply partners, with deeplinks to the airline or agency. If you're a smaller publisher, the [affiliate programme](https://www.partners.skyscanner.net/product/affiliates) (widgets and links) asks for 5,000 monthly unique visitors and excludes sites that book tickets for their customers.

**Kiwi.com Tequila.** On May 30, 2024, Kiwi.com [announced](https://media.kiwi.com/articles-and-interviews/better-for-business-kiwi-com-takes-a-new-approach-to-partnerships) that Tequila would focus on selected partners and that "any new partnerships on the Tequila platform will be on an invitation only basis." As of December 10, 2026, the [Tequila login page](https://tequila.kiwi.com/) offers a magic link for existing users and points prospective affiliates to affiliates@kiwi.com.

## Does Google Flights have an API?

Google Flights is a consumer metasearch product that searches more than 200 airlines and online travel agencies across 80 countries and over 72 languages, according to Google's partner documentation. Google doesn't currently offer a public API for querying its fares. Its earlier developer pricing API, QPX Express, ended on April 10, 2018.

Today, [Google Flights Search](https://developers.google.com/travel/flights) documentation on developers.google.com is partner documentation for airlines and online travel agencies that send fares and booking links to Google Flights. Google describes it as "a free and organic metasearch engine" with free deep links to partners, and Google onboards those airline and travel partners directly. Google's public flight-related API is the [Travel Impact Model API](https://developers.google.com/travel/impact-model), which is free and returns per-passenger emissions estimates for commercial flights departing in the next 11 months, the same estimates shown on Google Flights. It also supports MCP.

The two serve different users. Google Flights is built for travelers comparing fares on Google, and its developer programs are for airlines and agencies supplying those fares. Parallel's Flights API is built for developers whose agents need itineraries, fares, and booking links as structured data in their own product.

## Flight status APIs answer a different question

[FlightAware AeroAPI](https://www.flightaware.com/commercial/aeroapi/), [Aviationstack](https://aviationstack.com/pricing), and the [OpenSky Network API](https://opensky-network.org/data/api) tell you where a plane is: status, ETAs, positions, tracks, delays, and (for AeroAPI) history back to 2011. They don't tell you what a seat costs or where to buy it. A travel agent often wants both: a fare search before the trip, and a status call on the day to warn the traveler about a delay. AeroAPI bills per query, with up to $5 a month free on its Personal tier and a $100 monthly minimum on Standard. Aviationstack has a free plan of 100 requests for non-commercial use and paid plans from $49.99 a month for 10,000 requests.

## Flight search APIs compared

| API | Access | Pricing model (December 2026) | Books tickets | What a result contains | Best fit |
| --- | --- | --- | --- | --- | --- |
| Duffel | Self-serve sign-up, test token | $3 per order + 1% with Managed Content; $0.005 per search beyond 1,500:1 | Yes | Offers with slices, segments, baggage, total amount; orders with booking reference | Startups that sell tickets |
| Amadeus Enterprise | On request; self-service portal decommissioned July 17, 2026 | Customized | Yes | Air, booking, and hotel offers (100+ Enterprise APIs) | Established travel businesses |
| Sabre | Free test account; production by contract and PCC | Commercial terms | Yes | Multi-source flight offers | Agencies and travel platforms |
| Travelport | Application and contract | $5,000 a year developer access, plus product fees | Yes | Air, NDC, hotel offers | Agencies and OTAs |
| Skyscanner Travel API | Commercial partners only, selected case by case | Commission on referrals | No (deeplinks) | Live prices across supply partners | Large publishers (100K+ MAU) |
| Kiwi.com Tequila | Invitation only since May 2024 | Not published | Per partner terms | Documented to partners only | Existing partners |
| Parallel Flights API | Self-serve API key | $5 per 1,000 requests | No (links to airline sites) | Full itineraries, fare, booking URL | Agents that research and link out |

## Parallel Flights API

The [Parallel Flights API](https://docs.parallel.ai/flight-search/flight-search-quickstart) is built for an agent that has to turn "two of us, SFO to New York, mid-February, morning departures, under $1,500" into a short list of real itineraries. One request takes up to seven origin and seven destination airports (or metro codes), dates, travelers, cabin, stops, a total price cap, airline filters, and departure and arrival hour windows. It returns up to 20 itineraries, each with every segment, local times, aircraft, legroom, layovers, the fare when it's known, and a `url` that usually opens the airline's own booking page with the search filled in.

Here is a round trip with filters, using the Python SDK (`pip install parallel-web`):

### Round-trip flight search with Parallel's Python SDK

```python
from parallel import Parallel

client = Parallel()  # reads PARALLEL_API_KEY

trip = client.flights.search(
    origins=["SFO", "OAK"],
    destinations=["JFK", "EWR"],
    departure_date="2027-02-12",
    return_date="2027-02-16",
    adults=2,
    max_stops=1,
    max_price=1500,  # total for both travelers
    departure_hours={"earliest": 6, "latest": 14},
    sort="price",
    advanced_settings={"max_results": 5},
)

for r in trip.results:
    out, back = r.outbound, r.inbound
    flights = " + ".join(s.flight_number for s in out.segments)
    price = f"${r.price:,.0f}" if r.price is not None else "price unknown"
    print(f"{price}  {flights}  {out.departure_time} -> {out.arrival_time}")
    print(f"   return {back.departure_time}, {back.stops} stop(s)  {r.url[:40]}")
```

We ran it on December 10, 2026. The cheapest result, trimmed:

### First result (trimmed), single run on December 10, 2026

```json
{
  "price": 593.0,
  "url": "https://www.aa.com/booking/search?locale=en_US&pax=2&adult=2&type=RoundTrip&...",
  "outbound": {
    "departure_airport": "SFO", "departure_time": "2027-02-12 06:08",
    "arrival_airport": "EWR", "arrival_time": "2027-02-12 16:38",
    "duration_minutes": 450, "stops": 1,
    "segments": [
      {"airline": "American", "flight_number": "AA 2614", "aircraft": "Boeing 737",
       "cabin": "Economy", "legroom": "30 in", "departure_airport": "SFO", "arrival_airport": "ORD"},
      {"airline": "American", "flight_number": "AA 1936", "aircraft": "Airbus A319",
       "cabin": "Economy", "legroom": "30 in", "departure_airport": "ORD", "arrival_airport": "EWR"}
    ],
    "layovers": [{"airport": "ORD", "duration_minutes": 47, "overnight": false}]
  },
  "inbound": {
    "departure_airport": "EWR", "departure_time": "2027-02-16 09:30",
    "arrival_airport": "SFO", "arrival_time": "2027-02-16 14:57",
    "duration_minutes": 507, "stops": 1
  }
}
```

That single call took 16.1 seconds and returned five American Airlines itineraries from $593 to $698 for both travelers. In two earlier single runs the same day, a one-way nonstop search from SFO to Chicago O'Hare took 3.3 seconds, and a round trip from SFO or OAK to JFK or EWR for January returned American, United, Alaska, and JetBlue options from $593 to $854 in 11.7 seconds. Parallel's docs give 1 to 20 seconds as the typical range. These are spot checks from one machine, not a benchmark.

A few behaviors to design around:

- **Round trips stay on one airline.** With `return_date`, each result has an `inbound` leg on the same airline as the outbound, and `price` is the round-trip total. For the cheapest trip across mixed airlines, search each direction one way and present them as separate tickets.
- **Price is left out when unknown.** Check for it before you rank or quote, as the sample does.
- **Links go to the airline.** Parallel doesn't book, hold seats, or take payment. Your agent hands the `url` to the traveler, or passes the itinerary to a booking API or a cloud browser when it's time to act.
- **Pricing and limits.** $5 per 1,000 requests, whether a request returns 1 result or 20, with a default limit of 120 requests per minute ([pricing](https://docs.parallel.ai/getting-started/pricing), [rate limits](https://docs.parallel.ai/getting-started/rate-limits)).
- **MCP.** Agents signed in to the [Parallel MCP server](https://parallel.ai/mcp) can call the same search through the `find_verticals` and `search_vertical` tools (vertical `flights.search`). It isn't available on the keyless tier.

Raymond Chen, Co-Founder and CTO of Tomo, a personal agent that lives in users' text messages and uses the Flights API: "For Tomo to feel like magic, it has to get the flight right the first time. Parallel gives Tomo complete trips at the right fare in a single request, with flat pricing we can forecast as we scale to millions of users."

Flat per-request pricing also changes the math on exploration. An agent that tries five date combinations before the user picks one pays for five requests, with no booking ratio to watch. To tell a traveler when a fare drops, pair the search with [Parallel Monitor](https://parallel.ai/products/monitor), which checks on a schedule and sends a webhook only when something changes; [proactive agents](https://parallel.ai/learn/proactive-agent) covers the pattern.

## How to choose

- **You sell tickets.** Use a booking API. Duffel is the fastest start; Amadeus Enterprise, Sabre, and Travelport suit established agencies with volume and accreditation.
- **Your agent researches and links out.** Use Parallel's Flights API. It returns complete, filterable itineraries in one request with a booking link to the airline, priced per request, and it sits next to Parallel's [hotel](https://parallel.ai/articles/hotel-search-api), [shopping](https://parallel.ai/articles/product-search-api), and [places](https://parallel.ai/articles/places-api-for-ai-agents) endpoints under one key.
- **You're a large publisher monetizing travel traffic.** Apply for Skyscanner's Travel API or affiliate programme.
- **Combine them.** A common pattern for a [personal AI agent](https://parallel.ai/learn/personal-ai-agent) is Parallel for the research step and a booking API or [browser agent](https://parallel.ai/learn/browser-agent) for checkout, so the expensive, stateful step only runs once the traveler has picked a flight.

## FAQ

**What is the best flight search API for an AI agent?**

It depends on whether the agent books. For research and recommendations with links to book, Parallel's Flights API returns complete itineraries, fares, and an airline booking link in one call at $5 per 1,000 requests. For selling tickets, Duffel is the easiest booking API to start with.

**Does Google Flights have an API?**

Google Flights is a consumer product, and Google doesn't currently offer a public API for querying its fares. The Google Flights Search documentation is for airlines and online travel agencies that supply fares to Google Flights, and the public Travel Impact Model API returns flight emissions estimates.

**Is there a free flight API?**

Several have free options, as of December 2026: Duffel lets you build in test mode for free, Sabre gives free test credentials, and Parallel offers up to $80 in free credits plus $5 a month with a card on file. The Amadeus self-service free tier ended when the portal was decommissioned on July 17, 2026.

**Is the Amadeus Self-Service API still available?**

No. Amadeus decommissioned the self-service portal on July 17, 2026, and developers.amadeus.com now serves the Amadeus Enterprise API Portal only. Enterprise access is by request, with customized pricing.

**Can I still get a Kiwi.com Tequila API key?**

Only by invitation. Kiwi.com said on May 30, 2024 that new Tequila partnerships would be invitation only, and the Tequila site directs prospective affiliates to affiliates@kiwi.com.

**Can Parallel book the flight?**

No. Parallel finds and ranks options and returns a link to book, usually on the airline's own site. Your agent sends that link to the traveler, or hands the chosen itinerary to a booking API or a cloud browser to complete the purchase.

To try it, open the Flights tab in the [Parallel playground](https://platform.parallel.ai/play/search?tab=flights) or read the [Flights API quickstart](https://docs.parallel.ai/flight-search/flight-search-quickstart). See [Parallel for Personal Agents](https://parallel.ai/solutions/personal-agents) for the full set of endpoints.

Related reading: [Hotel search APIs for AI agents](https://parallel.ai/articles/hotel-search-api) / [Places APIs for AI agents](https://parallel.ai/articles/places-api-for-ai-agents) / [Computer use vs. APIs for personal agents](https://parallel.ai/articles/computer-use-vs-api-for-personal-agents) / [How to build a personal AI agent](https://parallel.ai/articles/how-to-build-a-personal-ai-agent) / [Announcing Parallel for Personal Agents](https://parallel.ai/blog/personal-agents)
