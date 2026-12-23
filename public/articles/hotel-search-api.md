# Hotel search APIs for AI agents: live rates and availability in 2026

Choosing a hotel API for an AI agent comes down to whether your product books the room itself or researches options across sellers and hands the user a link. This guide covers partner booking APIs from Expedia Group, Booking.com, Hotelbeds, Nuitée, Duffel, and Amadeus, Google's hotel partner APIs, and the Parallel Hotels API, with access rules, pricing, and a live code sample.

A hotel search API for an AI agent has to return live nightly and total prices for specific dates and party sizes, cancellation terms, and somewhere to book. Two kinds of API do that today. Booking APIs from bed banks and online travel agencies (Expedia Group Rapid, the Booking.com Demand API, Hotelbeds APItude, Nuitée Connect, Duffel Stays) sell rooms and let you take the reservation, but most need a partner agreement first. A search API such as Parallel Hotels is self-serve and returns prices across sellers with links, but it doesn't book.

For a personal agent, the split usually maps to one question: does your product take the guest's payment and own the reservation, or does it research the options and send the user to book? The rest of this page covers what each option needs to get access, how it charges, and what comes back.

## What a personal agent needs from a hotel API

A user asks their agent for "a quiet 4-star near Union Square, January 14 to 16, under $300 a night, free cancellation." To answer well, the agent needs:

- **Live price for the exact stay.** Nightly and total, for those dates, two adults, one room. Static "from $189" prices don't hold up once the user clicks through.
- **Availability.** Sold-out properties should drop out of the results, not show up as stale prices.
- **Cancellation terms.** Free cancellation is often the deciding filter for travel booked weeks ahead.
- **Comparable sellers.** The same room can cost different amounts on the hotel's site, an OTA, and a rental platform.
- **A place to act.** Either a booking endpoint your product calls, or a link the user follows.
- **Structured output.** Fields the model can filter and rank, not a page of HTML to parse.

## Hotel APIs compared

| Option | Access | Pricing model | Books rooms? | Output | Best fit |
| --- | --- | --- | --- | --- | --- |
| Expedia Group Rapid API | Apply to become an Expedia partner; site review before production | Partner earns commission or margin on bookings; no per-call price published | Yes | Shopping, price check, booking, and content endpoints | Travel businesses selling Expedia Group lodging under their own brand |
| Booking.com Demand API | Managed Affiliate Partner contract with an account manager | Affiliate commission on completed stays | Yes, in the "search, look and book" flow where available; or redirect to Booking.com | Search, availability, details, reviews, orders | Established partners with Booking.com supply |
| Hotelbeds APItude (HBX Group) | Free evaluation key; certification and commercial agreement for production | Set in the commercial agreement; no per-call price published | Yes | Booking, Content, and Cache APIs | B2B travel sellers and tour operators |
| Nuitée Connect (formerly LiteAPI) | Self-serve sign-up; sandbox key, then card and funded wallet for production | Core rates, prebook, and book endpoints free within a look-to-book ratio; you set a `margin` | Yes | Rates, prebook, book, booking management, static content | Startups that want to sell rooms without supplier contracts |
| Duffel Stays | Duffel account plus a request for Stays access | Profit share on completed stays | Yes | Search, rates, quote, booking | Teams already on Duffel for flights |
| Amadeus hotel APIs | Enterprise access only since July 17, 2026 | Custom | Yes, under an enterprise contract | Enterprise APIs | Existing Amadeus enterprise customers |
| Parallel Hotels API | Self-serve API key | $5 per 1,000 requests | No; links to the property site and seller offers | Structured properties with prices, offers, and booking links | Agents that research across sellers and hand off a link |

Access and pricing are from each provider's documentation, read on December 10, 2026.

## Booking APIs: bed banks and OTA partner programs

These are the APIs that actually create a reservation. They return rates you can sell, take guest and payment details, and give you a booking ID and cancellation flow. The trade-off is onboarding: most require a commercial relationship before production keys.

### Expedia Group Rapid API

[Rapid](https://developers.expediagroup.com/rapid) is Expedia Group's lodging API for partners who want to build their own booking path. The developer hub describes live rates and availability for more than 500,000 properties through its Shopping API, a Booking API that creates the reservation for the selected property, room, rate, and occupancy, and post-booking management. It's thorough: hold and resume for packages, multi-room bookings, strong customer authentication for EEA cards, and a Java SDK.

Access starts with an [application to become an Expedia partner](https://developers.expediagroup.com/rapid/setup). You build against a test endpoint, meet the launch requirements (some of which are front-end UI requirements, such as showing agent terms to downstream agents), then ask your business development manager for a site review before the key is enabled for production. Expedia doesn't publish a per-call price; its partner pages describe earning commission and margin on bookings.

### Booking.com Demand API

The [Demand API](https://developers.booking.com/demand/docs/getting-started/overview) covers accommodations, car rentals, and attractions, with transfers in beta. It supports three journeys: content only, "search, look and redirect" (the traveller books on Booking.com), and "search, look and book" (the booking completes in your application), plus order management and reporting. Version 3.3 is current; 3.1 is in maintenance mode.

The [prerequisites](https://developers.booking.com/demand/docs/getting-started/prerequisites) are a Managed Affiliate Partner registration and access to Partner Centre, which an account manager provides after the contract is signed. Booking.com's affiliate support center states that it doesn't currently offer API access to its general affiliate program. On [commission](https://affiliates.support.booking.com/kb/s/article/Commission-and-Payments), affiliates earn a share of Booking.com's revenue from each completed stay: 25% for 1 to 50 stayed reservations a month, rising to 40% above 500.

### Hotelbeds APItude

[Hotelbeds](https://developer.hotelbeds.com/documentation/hotels) is a B2B bed bank, part of HBX Group. Its Hotels API Suite has a Booking API, a Content API for static hotel data, a Cache API for prices and availability in file form, and a change-discovery service. Registration for a test key takes a few clicks, but the [evaluation environment](https://developer.hotelbeds.com/documentation/getting-started) allows 50 requests a day, and going live requires certification plus a commercial agreement. Hotelbeds doesn't publish per-call pricing; commercial terms come with the agreement.

### Nuitée Connect (formerly LiteAPI)

[Nuitée Connect](https://docs.liteapi.travel/docs/faq), which most developers still know as LiteAPI, is the most self-serve of the booking APIs. You sign up, test with a sandbox key, then add a card and fund a wallet to get a production key. The core rates, prebook, and book flow is [free to call](https://docs.liteapi.travel/reference/api-pricing-usage-costs) within the terms of service and a reasonable look-to-book ratio; price-index endpoints cost $0.05 per request and places endpoints $0.01. You earn by setting a `margin` percentage on commissionable rates, or by taking net rates and charging your own fee. It markets itself to AI agent builders directly and covers more than 3 million properties by its own count.

### Duffel Stays

[Duffel Stays](https://duffel.com/docs/guides/getting-started-with-stays) adds accommodation to Duffel's flight API: search, fetch all rates for a result, request a final quote, and create the booking. You need a Duffel account and a separate request for Stays access. Duffel's [pricing page](https://duffel.com/pricing) describes Stays as a profit share on completed stays rather than per-request fees.

### Amadeus

Amadeus [decommissioned its Self-Service developer portal on July 17, 2026](https://developers.amadeus.com/), so the free Hotel List, Hotel Search, and Hotel Booking APIs that many tutorials still reference no longer accept keys. Amadeus Enterprise APIs remain available through a sales conversation.

## Static hotel content

Descriptions, photos, amenities, and room types change slowly, so most booking integrations cache them separately from rates. Each booking API above has its own content layer: Booking.com's "content only" flow and `/accommodations/details/changes`, Hotelbeds' Content API and change-discovery service, and Nuitée Connect's static content endpoints. If your agent needs a property catalog for recall ("that hotel with the rooftop bar we liked"), store content once and query live rates only when the user is ready to choose.

## Parallel Hotels API

The [Parallel Hotels API](https://docs.parallel.ai/hotel-search/hotel-search-quickstart) returns hotels and vacation rentals for a location and date range in one call. Each result has a link to the property's own site, the nightly and total price, every offer that meets your filters (each with its seller, price, and link), star class, a rating tier, address and coordinates, photos, amenities, and check-in and check-out times. It costs $5 per 1,000 requests, returns up to 40 results per request at no extra charge, and doesn't need a partner agreement.

### Parallel Hotels API: 4-star stays with free cancellation

```python
from parallel import Parallel

client = Parallel()  # reads PARALLEL_API_KEY

stay = client.hotels.search(
    location="Union Square, San Francisco",
    check_in_date="2027-01-14",
    check_out_date="2027-01-16",
    adults=2,
    rooms=1,
    hotel_classes=[4, 5],
    max_price=350,  # nightly, before taxes and fees
    free_cancellation=True,
    advanced_settings={"max_results": 5},
)

for hotel in stay.results:
    print(hotel.name, hotel.rating, hotel.price_per_night, hotel.total_price)
    for offer in hotel.offers:
        print("  ", offer.seller, offer.price_per_night, offer.url[:60])
```

We ran this on December 10, 2026 (a single run, about 3 seconds end to end). Five 4-star hotels came back, all with free cancellation. Two of them had offers from more than one seller. Trimmed:

### Trimmed response, single run on December 10, 2026

```json
{
  "results": [
    {
      "name": "Hotel Nikko San Francisco",
      "url": "https://www.hotelnikkosf.com/",
      "url_kind": "property_website",
      "hotel_class": 4,
      "rating": "great",
      "price_per_night": 220.15,
      "total_price": 533.0,
      "currency": "USD",
      "free_cancellation": true,
      "offers": [
        {"seller": "Airbnb", "price_per_night": 220.15, "total_price": 533.0,
         "url": "https://www.airbnb.com/rooms/1110849551263993639?check_in=2027-01-14..."},
        {"seller": "Booking.com", "price_per_night": 259.0, "total_price": 596.0,
         "url": "https://www.booking.com/hotel/us/nikko-san-francisco.html?checkin=2027-01-14..."}
      ]
    }
  ],
  "usage": [{"name": "sku_search", "count": 1}]
}
```

A few details worth building around:

- **`rating` is a tier word** such as "great" or "excellent", not a numeric score. Map it to your own scale if you rank on it.
- **`max_price` and `min_price` filter on the nightly price before taxes and fees.** Show users `total_price` too. In this run Hotel Zelos was $197.10 a night on Airbnb against $201.48 on Booking.com, yet $477.00 against $472.96 in total, so the cheaper nightly rate wasn't the cheaper stay.
- **`property_types`** defaults to both hotels and vacation rentals. Pass `["hotel"]` or `["vacation_rental"]` to narrow it.
- **Fields that aren't known are left out**, such as star class for some rentals. Code for missing keys.

Parallel doesn't book rooms or take payment. The agent shows the options and sends the user to the property site or the seller's page to complete the reservation. Where the agent needs to act inside a site, such as signing in to a loyalty account, a [browser agent](https://parallel.ai/learn/browser-agent) handles that last step after Parallel has found the option.

### Prices move, so check close to the decision

Hotel rates and availability change through the day. Treat any search result as a quote for that moment: search again right before the user commits, and don't cache prices across sessions. For sold-out dates or a target price, a [proactive agent](https://parallel.ai/learn/proactive-agent) can set a [Parallel Monitor](https://docs.parallel.ai/monitor-api/monitor-quickstart) to check on a schedule (hourly to monthly) and send a webhook when a room reopens or the price drops, then run a fresh Hotels search to confirm before telling the user.

Parallel Hotels is also available to signed-in users of the [Parallel MCP server](https://parallel.ai/mcp) as the `hotels.search` vertical, alongside flights, products, and places. The keyless MCP tier doesn't include it.

## How to choose

- **Your product takes payment and owns the reservation.** Use a booking API. Nuitée Connect is the fastest to start; Expedia Group Rapid, the Booking.com Demand API, and Hotelbeds offer large supply once you have the partner agreement. You'll handle payments, cancellations, and customer service.
- **Your agent researches and links out.** Use a search API. Parallel Hotels returns structured properties with offers from several sellers and links to book, at $5 per 1,000 requests, with no partner contract.
- **Both.** This is common. An agent uses Parallel to compare across sellers and narrow the shortlist, then books through a bed bank API for the properties it can sell, and links out for the rest.
- **You're starting from an old Amadeus tutorial.** Its self-service keys stopped working on July 17, 2026; pick one of the options above instead.

For the wider picture of building a consumer agent on structured web endpoints, see [how to build a personal AI agent](https://parallel.ai/articles/how-to-build-a-personal-ai-agent).

## FAQ

**Does Booking.com have a public API?**

Not a self-serve one. The Booking.com Demand API is available to Managed Affiliate Partners, who get credentials through Partner Centre after signing a contract with an account manager. Booking.com's affiliate support center says it doesn't currently offer API access to the general affiliate program, which works through links and earns commission on completed stays.

**Is there a Google Hotels API?**

Google's hotel APIs are built for hotels and travel partners that send data to Google: the Hotel Prices API and feeds for sending room prices, Hotel Content for property data, and connectivity partners who help hotels appear in free booking links and hotel ads. Google has also opened a waitlist for Universal Commerce Protocol for Lodging, which lets hotels and partners take bookings in Google's AI surfaces. Those APIs are built for supplying data to Google rather than querying Google Hotels results from your own app. Parallel Hotels is a different kind of product: a search API that developers call to get structured properties, prices, and booking links for their own agent.

**Is there a free hotel API?**

Several have free tiers. Nuitée Connect's core search and booking endpoints are free within its terms and look-to-book ratio, and Hotelbeds gives evaluation keys with 50 requests a day. Parallel offers up to $80 in free credits plus $5 a month with a card on file, and the Hotels API costs $5 per 1,000 requests after that.

**How do I get access to the Expedia API?**

Apply to become an Expedia Group partner, build against the Rapid test endpoint, meet the launch requirements, and request a site review. Your business development manager then enables your key for production.

**What's the difference between a hotel search API and a hotel booking API?**

A booking API creates the reservation: it returns sellable rates, takes guest and payment details, and gives you a booking ID and cancellation flow, usually under a partner agreement. A search API returns current prices, availability, and links across sellers so an agent can compare and recommend, and the user books on the seller's site.

**Can Parallel book hotels?**

No. Parallel is the research layer: it returns properties, prices, and offers with links to the property site or seller, where the user completes the booking. Pair it with a booking API if your product needs to own the reservation.

Start with the [Hotels API quickstart](https://docs.parallel.ai/hotel-search/hotel-search-quickstart), or see [Parallel for Personal Agents](https://parallel.ai/solutions/personal-agents).

Related reading: [Flight search APIs](https://parallel.ai/articles/flight-search-api) / [Product search APIs](https://parallel.ai/articles/product-search-api) / [Places APIs for AI agents](https://parallel.ai/articles/places-api-for-ai-agents) / [Computer use vs. APIs for personal agents](https://parallel.ai/articles/computer-use-vs-api-for-personal-agents) / [Personal AI agent](https://parallel.ai/learn/personal-ai-agent)
