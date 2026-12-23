# Places APIs for AI agents: Google Places, Foursquare, Yelp, and Parallel compared

Choosing a places API for an AI agent comes down to which fields you need, how each request is billed, and what the provider's terms ask of your interface. This comparison covers Google Places API (New) pricing and display terms, Foursquare's paid API and open dataset, Yelp's plans, OpenStreetMap, and Parallel's Places API, with a runnable example.

For a personal agent, the best places API depends on what the agent does with the answer. If your product renders results on a map and needs the deepest field coverage, Google Maps Platform's Places API (New) is the reference choice. If you need review content, Yelp's API is built for it, and if you want a licensable POI base layer, Foursquare's open dataset is free to download. If the agent needs a short list of open, nearby places with hours, phone, distance, and a link in one call at a flat per-request price, Parallel's Places API is built for that job.

Take a typical request: "find me a quiet Italian place open now near Union and Fillmore." To answer it well, an agent needs names, an open-now check in the place's own time zone, weekly hours, a phone number, distance from the user, some quality signal, and a link the user can tap.

## The options at a glance

|  | Google Places API (New) | Foursquare Places API | Yelp Places API | OpenStreetMap (Overpass) | Parallel Places API |
| --- | --- | --- | --- | --- | --- |
| Pricing model | Per request by SKU (Essentials, Pro, Enterprise), set by the fields in your field mask | Per call, Pro or Premium by fields requested, volume tiers | Monthly plan plus per-call overage | Free public instances; run your own | Per request: $1 per 1,000 (`fast`), $5 per 1,000 (`advanced`) |
| Free usage | Monthly free cap per SKU (1,000 to 10,000 requests, or unlimited for ID-only SKUs) | First 500 Pro calls at $0 in the pricing table; up to 10,000 Pro test calls per the product page | 30-day trial with 5,000 calls | Free, within each instance's usage policy | Up to $80 in free credits plus $5 a month with a card on file |
| Hours / open now | Yes (Enterprise fields) | Yes (Premium fields) | Yes, on all plans | `opening_hours` tag where mappers added it | Yes, `opening_hours` and `open_now` on every result where known |
| Rating | Numeric rating and count (Enterprise) | 0 to 10 rating (Premium) | Star rating and review count | None | Tier word, such as "excellent" |
| Reviews | Yes (Enterprise + Atmosphere) | Tips (Premium) | Review excerpts (Enhanced, Premium) | None | No |
| Link returned | Google Maps URI, plus website (Enterprise) | Website (Pro) | Yelp business page | Whatever is tagged | The place's own website |
| Display and storage terms | Display and attribution requirements; place IDs storable indefinitely, coordinates cacheable for 30 days | Not covered here; check Foursquare's API terms | Yelp logo and link back required wherever Yelp content appears | ODbL share-alike; per-instance usage limits | Parallel Customer Terms |
| Best fit | Map-based products that need Google's coverage and field depth | POI enrichment, open POI base data | Products built around reviews and ratings | Open data, self-hosted, non-commercial-scale lookups | Agents that need a compact, structured answer in one call |

Prices are list prices from each provider's pages as of December 10, 2026. Volume discounts and enterprise contracts change them.

## Google Places API (New)

Google's Places API is known for its global coverage and data quality, and it has the richest field set of the APIs here. Text Search (New) and Nearby Search (New) return business status, hours, phone numbers, ratings and rating counts, price levels, websites, accessibility options, and, at the top tier, attributes like `outdoorSeating`, `reservable`, `servesVegetarianFood`, reviews, and AI-generated review summaries.

### How Google Places API pricing works

Google bills each request against a SKU, and the SKU is set by the fields you ask for. You list fields in the `FieldMask` header, and Google's [usage and billing page](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing) states that requests are "billed at the highest SKU applicable to your request," so a mask that mixes Essentials and Pro fields is billed as Pro. Field masks are the main cost control: request only what the UI needs.

On March 1, 2025, Google [replaced the $200 monthly credit](https://developers.google.com/maps/billing-and-pricing/march-2025) with a free monthly usage cap for each core SKU and introduced the Essentials, Pro, and Enterprise categories. From Google's [pricing list](https://developers.google.com/maps/billing-and-pricing/pricing), for the first volume tier:

| SKU | Category | Free monthly cap | Price per 1,000 (cap to 100,000) | Price per 1,000 above 5 million |
| --- | --- | --- | --- | --- |
| Text Search Pro | Pro | 5,000 | $32.00 | $2.40 |
| Text Search Enterprise | Enterprise | 1,000 | $35.00 | $2.63 |
| Text Search Enterprise + Atmosphere | Enterprise | 1,000 | $40.00 | $3.40 |
| Nearby Search Enterprise | Enterprise | 1,000 | $35.00 | $2.63 |
| Place Details Essentials | Essentials | 10,000 | $5.00 | $0.38 |
| Place Details Enterprise | Enterprise | 1,000 | $20.00 | $1.51 |

For the restaurant request above, the fields that matter (`currentOpeningHours`, `regularOpeningHours`, `nationalPhoneNumber`, `rating`, `userRatingCount`, `priceLevel`, `websiteUri`) are listed by Google as [Enterprise trigger fields](https://developers.google.com/maps/billing-and-pricing/sku-details/places), so a Text Search that includes them is billed at the Text Search Enterprise rate. Adding `reviews` or `outdoorSeating` moves the request to Enterprise + Atmosphere.

### Display and caching terms

Google's [Places API policies](https://developers.google.com/maps/documentation/places/web-service/policies) set out how results are shown and stored. Two points matter most for agent builders:

- **Display.** "Places API results displayed on a map must be shown on a Google Map." Without a map, you show Google Maps attribution (the logo, or the text "Google Maps" where space is tight). Photos and reviews carry author attribution and a link to the source on Google Maps.
- **Storage.** Content is cached or stored only as the Service Specific Terms allow. The place ID is exempt and can be stored indefinitely, and latitude and longitude can be cached for up to 30 consecutive days. Google's own advice is to store place IDs and fetch fresh details when a user interacts with a place.

### Google's agent-facing option

Google also ships [Maps Experience agent tools](https://developers.google.com/maps/ai/maps-experience-agent-tools) (formerly Maps Grounding Lite), an MCP server at `mapstools.googleapis.com/mcp` with `search_places`, `compute_routes`, `lookup_weather`, and name-resolution tools that work with any model or agent framework. The Essentials SKU returns up to 5 places per search at $7.00 per 1,000 requests after 10,000 free each month. The Pro SKU returns up to 10 places with extended details, such as insights from reviews, at $14.00 per 1,000 after 5,000 free. Essentials already covers factual questions like opening hours and addresses, and results can be shown with Places UI Kit at no additional cost using Google's agentic data visualization token (in Preview). If you build on Gemini, Grounding with Google Maps is built into the model and returns grounded answers with citations. Both suit teams that want Google's place data with less integration work.

## Foursquare Places API and FSQ OS Places

Foursquare splits its offer in two: a paid API and a free dataset.

The [Places API](https://foursquare.com/products/places-api/) sits on a database Foursquare describes as 100M+ POIs across 200+ countries. Its [response fields](https://docs.foursquare.com/fsq-developers-places/reference/response-fields) come in two groups. **Pro** fields include name, categories, address, coordinates, distance, `tel`, `email`, `website`, social handles, and chain membership, and they're returned by default. **Premium** fields include `hours` (with `open_now`), `rating` on a 0 to 10 scale, `price`, `photos`, `tips`, `popularity`, `menu`, and `place_actions` such as reservation links. Requesting any Premium field bills the call as Premium.

[Pricing](https://foursquare.com/pricing/) as listed:

- **Pro:** $0 for the first 500 calls, then $15.00 per 1,000 up to 100,000, $12.00 to 500,000, and $9.00 above that. The Places API page separately says you can test select Pro endpoints at no charge for up to 10,000 calls.
- **Premium:** $18.75 per 1,000 up to 100,000, $15.00 to 500,000, and $11.25 above.
- **Ask API** endpoints: $30.00 (Pro) or $36.00 (Premium) per 1,000. Since hours are Premium, the Italian-restaurant request is a Premium call.

The other half is [FSQ OS Places](https://opensource.foursquare.com/os-places/), which Foursquare [released on November 19, 2024](https://foursquare.com/resources/blog/products/foursquare-open-source-places-a-new-foundational-dataset-for-the-geospatial-community/): more than 100 million POIs with 22 core attributes, updated monthly, under the Apache 2.0 license, including commercial use. It doesn't include the Premium fields like hours or ratings, but it's a strong base layer if you want to host your own POI index and match against it.

## Yelp Places API

Yelp's API (developers still search for it as Yelp Fusion, and some of Yelp's doc URLs keep that name) is the one to pick when reviews and ratings are the product. Business Search filters by keyword, category, location, and price; Business Details returns hours with `is_open_now`, photos, rating, and review count; separate endpoints return review excerpts and review highlights.

It's priced as a monthly plan plus per-call overage, per Yelp's [Places API page](https://business.yelp.com/data/products/places-api/):

| Plan | Monthly price | Additional calls | Reviews and photos |
| --- | --- | --- | --- |
| Base | $229 | $5.91 per 1,000 | No review excerpts, no photos |
| Enhanced | $299 | $6.57 per 1,000 | Up to 3 review excerpts and 3 photos |
| Premium | $643 | $14.13 per 1,000 | Up to 7 review excerpts, 12 photos, Review Highlights |

Every plan starts with a 30-day trial that includes 5,000 free calls, and signing up requires a business email. Above 150,000 calls a month, Yelp asks you to contact sales. Hours of operation are included on all three plans.

Yelp's [display requirements](https://www.yelp.com/developers/display_requirements) are specific: show the Yelp logo on content that came from Yelp, link ratings and review excerpts directly back to the Yelp page, show star ratings next to their review counts, and don't blend Yelp ratings with ratings from other sources. For voice products, Yelp asks you to attribute content to Yelp audibly.

## OpenStreetMap and Overpass

OpenStreetMap is free, community-maintained, and licensed under the ODbL, which requires share-alike for derived databases. The [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) queries it directly: the main public instance says you're safe below 10,000 queries and 1 GB of downloads a day, and you can host your own. Hours come from the `opening_hours` tag where local mappers have added it, so coverage varies by city and there's no freshness guarantee or rating signal. The [Nominatim usage policy](https://operations.osmfoundation.org/policies/nominatim/) caps the public geocoder at 1 request per second and says the public API must not be built into no-code, low-code, or vibe-coding platforms as a generic place search, so plan to self-host if an agent product will call it.

## Parallel Places API

Parallel's [Places API](https://docs.parallel.ai/place-search/place-search-quickstart) takes a `query` and a `location` (a city, neighborhood, address, or postal code) or a latitude and longitude, and returns up to 20 places. Each result carries the place's own website as `url`, plus name, address, phone, coordinates, `distance_km`, a `rating` tier word, `price_level`, weekly `opening_hours`, `timezone`, `open_now`, and a short description. Fields that aren't known are left out rather than guessed. Set `open_now` and places with unknown hours are dropped; set `max_distance_km` to cap the radius (the default fits the location, up to 25 km).

There's one price per request, whatever fields come back: $1 per 1,000 in `fast` mode (typically under 1 second) and $5 per 1,000 in `advanced` mode (typically 3 to 5 seconds, more complete results). The default rate limit is 300 requests per minute.

Here's the restaurant request with the Python SDK (`pip install parallel-web`):

### Find open Italian restaurants near a street corner

```python
from parallel import Parallel

client = Parallel()  # reads PARALLEL_API_KEY

response = client.places.search(
    query="quiet Italian restaurant",
    location="Union St and Fillmore St, San Francisco",
    max_distance_km=1.5,
    open_now=True,
    mode="fast",
    advanced_settings={"max_results": 5},
)

for place in response.results:
    print(place.name, "/", place.distance_km, "km /", place.rating)
    print("  ", place.address, "/", place.phone)
    print("  ", place.url)
```

Trimmed output from a single run on December 10, 2026 (about 1.9 seconds wall-clock from a laptop in California, including Python startup):

### Output

```bash
Roma Antica / 0.56 km / excellent
   3242 Scott St, San Francisco, CA 94123, United States / +1 415-896-4281
   https://www.romasf.com/marina-location
The Italian Homemade Company (Marina) / 0.39 km / excellent
   1919 Union St, San Francisco, CA 94123, United States / +1 415-655-9325
   http://www.italianhomemadecompany.com/
Casaro Osteria / 0.09 km / great
   2136 Union St, San Francisco, CA 94123, United States / +1 415-374-7788
   https://www.casaroosteria.com/
```

"Quiet" isn't a structured filter. The word shapes the query, and the agent can check each result's `description` before recommending. An `advanced` run of a similar request earlier the same day took 4.1 seconds and returned five places with phone, distance, rating tier, and open-now status. These are single runs, not benchmarks.

The production story comes from Manus. Its personal agent, Cue, uses the Places API to pull structured local options into its Trip Planner in about 2 seconds, where browser-based research used to take 8 to 14 minutes. Tao Zhang, Co-Founder and Chief Product Officer of Manus, put it this way in Parallel's [launch post](https://parallel.ai/blog/personal-agents): "Finding local information is one of the most common things our users ask Cue, our personal agent to do, and it used to mean minutes of map browsing and page-by-page research done by an agent using a browser."

A few things make Parallel easy to drop into an agent:

- **One call, agent-ready output.** A single request returns hours, phone, distance, and a link for every place, at one price whatever fields come back, and the JSON is compact enough to hand straight to the model as a [tool result](https://parallel.ai/learn/tool-calling).
- **Links to the place itself.** `url` points at the restaurant's own site, where menus and reservation links live.
- **MCP without a key.** Places is available through the [Parallel MCP server](https://parallel.ai/mcp) without signing in, via the `find_verticals` and `search_vertical` tools, so you can try it from Claude or ChatGPT before writing code.
- **Follow-up with Monitor.** For "tell me when that new place opens," pair Places with the [Monitor API](https://parallel.ai/products/monitor).

What it doesn't do: there are no review texts, photos aren't a guaranteed field, the rating is a tier word rather than a star average with a count, and there's no map tile or routing product. If your UI needs those, use one of the providers above for that part.

## How to choose

- **You render results on a map and want the deepest field set.** Use Google's Places API (New), and use field masks to keep requests on the lowest SKU that covers your UI. If you'd rather give a model Google's place data over MCP, look at Maps Experience agent tools.
- **Reviews and star ratings are the product.** Use Yelp, budget for a monthly plan, and design responses around its attribution rules.
- **You want your own POI index.** Start with FSQ OS Places (Apache 2.0) or OpenStreetMap, and add the Foursquare Places API's Premium fields where you need hours and ratings.
- **A personal agent needs a compact, structured answer in one call.** Use Parallel's Places API. You get hours, open-now, phone, distance, and a link to the place in one response, at $1 or $5 per 1,000 requests regardless of fields. The same key and pricing model cover Parallel's [flight](https://parallel.ai/articles/flight-search-api), [hotel](https://parallel.ai/articles/hotel-search-api), and [product](https://parallel.ai/articles/product-search-api) endpoints.

## FAQ

**How much does the Google Places API cost?**

Google bills Places API (New) per request by SKU, and the SKU depends on the fields in your field mask. As of December 2026, Google's pricing list shows Text Search Pro at $32.00 per 1,000 requests after 5,000 free each month, and Text Search Enterprise (which covers hours, phone, rating, and website) at $35.00 per 1,000 after 1,000 free, with volume discounts down to $2.63 per 1,000 above 5 million requests. Place Details Essentials is $5.00 per 1,000 after 10,000 free.

**Is the Yelp API free?**

Not after the trial. Yelp offers a 30-day trial with 5,000 free API calls, then paid plans: Base at $229 a month, Enhanced at $299, and Premium at $643, each with a per-1,000 rate for additional calls. A business email is required to sign up.

**Which places APIs work well for AI agents?**

It depends on what the agent needs. Google's Places API has the deepest field set, and Maps Experience agent tools give a model Google's place data over MCP. Foursquare is a full POI API with an open dataset alongside it, Yelp is strongest on reviews, and OpenStreetMap is free open data. For an agent that needs a ranked list of open, nearby places with hours, phone, and a link in one call, Parallel's Places API returns that at $1 or $5 per 1,000 requests.

**Is there a free places API?**

OpenStreetMap data is free under the ODbL, and FSQ OS Places is free under Apache 2.0, though both are datasets you query or host rather than managed search APIs with hours and ratings. Google, Foursquare, and Parallel all include some free monthly usage or credits, and Yelp includes a 30-day trial.

**Can a places API tell me if a restaurant is open now?**

Yes. Google returns current and regular opening hours as Enterprise fields, Foursquare returns `open_now` inside its Premium `hours` field, Yelp returns `is_open_now` in Business Details, and Parallel accepts `open_now: true` as a filter and returns `open_now` on each result, computed in the place's own time zone.

**Can my agent store places results?**

Check each provider's terms. Google allows storing place IDs indefinitely and caching coordinates for up to 30 days, and recommends storing place IDs so you can fetch fresh details when a user interacts with a place. Yelp's terms center on attribution and linking back, and its docs suggest caching Yelp data for up to 24 hours during development. OpenStreetMap allows reuse under ODbL share-alike.

To start building, see [Parallel for Personal Agents](https://parallel.ai/solutions/personal-agents) or the [Places API docs](https://docs.parallel.ai/place-search/place-search-quickstart).

Related reading: [How to build a personal AI agent](https://parallel.ai/articles/how-to-build-a-personal-ai-agent) / [Personal AI agent](https://parallel.ai/learn/personal-ai-agent) / [Computer use vs. APIs for personal agents](https://parallel.ai/articles/computer-use-vs-api-for-personal-agents) / [Hotel search APIs](https://parallel.ai/articles/hotel-search-api) / [Flight search APIs](https://parallel.ai/articles/flight-search-api)
