# Agentic commerce

Agentic commerce is the shift from people clicking through stores to agents that find, compare, and buy for them, and it now has its own protocols, card-network programs, and checkout flows. This entry covers the four layers of the stack, what ACP, AP2, UCP, Visa, and Mastercard each handle, where research fits, and a shopping agent example.

Agentic commerce is shopping and booking done by AI agents on a person's behalf: the agent discovers options, compares them against what the person wants, gets approval, and completes the purchase through a merchant's checkout and a payment credential the person has delegated.

**The agentic commerce stack**

```text
 ┌──────────────────────────────────────────────────────────┐
 │ 4  PAYMENTS + CREDENTIALS                                │
 │    agent tokens, spend limits, mandates                  │
 │    AP2, Visa Intelligent Commerce, Mastercard Agent Pay  │
 ├──────────────────────────────────────────────────────────┤
 │ 3  CHECKOUT                                              │
 │    ACP, UCP, merchant APIs, or a browser agent           │
 ├──────────────────────────────────────────────────────────┤
 │ 2  DECISION                                              │
 │    preferences, budget, user approval                    │
 ├──────────────────────────────────────────────────────────┤
 │ 1  DISCOVERY + RESEARCH                                  │
 │    web search, product, flight, hotel, place data        │
 │    (Parallel works here)                                 │
 └──────────────────────────────────────────────────────────┘
      request flows up ▲            receipts flow down ▼
```

## What is agentic commerce?

Online shopping assumed a person at a keyboard: they search, read product pages, fill a cart, and type in a card number. In agentic commerce an [AI agent](https://parallel.ai/learn/ai-agent) does most of those steps. The person states a goal ("noise-canceling headphones under $450, in stock, delivered by Friday"), and the agent researches, shortlists, asks for a yes, and buys.

That shift raises questions the old web never had to answer. How does a merchant know an agent is acting for a real customer? How does a bank know the customer approved this amount? Who is responsible if the agent buys the wrong thing? Most of the industry work since 2025 has gone into answering those questions with open protocols and card-network programs.

## The stack, layer by layer

**1. Discovery and research.** The agent needs current options with prices, availability, and a link to buy. Sources include general web search, product search across stores, flight and hotel search, and local places. This layer decides what the user sees, so its freshness and coverage carry through every later step.

**2. Decision.** The agent applies what it knows about the person (sizes, brands, budget, loyalty programs) and asks for approval. Gemini, for example, is designed to ask for confirmation before clicking "Buy" and lets people set a hard spending cap upfront.

**3. Checkout.** The agent hands the chosen item to a merchant. That can happen through a protocol the merchant supports or, for sites without one, through a [browser agent](https://parallel.ai/learn/browser-agent) that fills the merchant's own checkout page.

**4. Payments and credentials.** The agent pays with a token the person delegated, scoped to a merchant, an amount, or a time window, so the agent never handles the raw card number.

## Protocols and programs

All dates below come from each company's own pages, read on December 10, 2026.

| Name | From | Announced | What it covers |
| --- | --- | --- | --- |
| Visa Intelligent Commerce | Visa | Apr 30, 2025 | Card-network program for agent payments; adds Trusted Agent Protocol for merchants to recognize approved agents |
| Mastercard Agent Pay | Mastercard | Apr 29, 2025 | Agentic payments program built on Mastercard Agentic Tokens |
| Agent Payments Protocol (AP2) | Google, with payments partners | Sep 16, 2025 | Open protocol for authorizing agent-led payments; extension of A2A and MCP |
| Agentic Commerce Protocol (ACP) | OpenAI and Stripe | Sep 29, 2025 | Open standard for checkout between agents and merchants; launched with Instant Checkout in ChatGPT |
| Universal Commerce Protocol (UCP) | Google, with retailers | Jan 11, 2026 | Open standard for the whole journey from discovery to checkout and post-purchase |

Several of these changed during 2026. On March 24, 2026 OpenAI [extended ACP to product discovery](https://openai.com/index/powering-product-discovery-in-chatgpt/) and began letting merchants use their own checkout experiences instead of Instant Checkout. Stripe's documentation now describes ACP as created by Stripe, OpenAI, and Meta. On April 28, 2026 Google [donated AP2 to the FIDO Alliance](https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/) and released AP2 v0.2 with "Human Not Present" payments. UCP can use AP2 as its payment layer, Google's developer pages list AI Mode in Google Search and Gemini as its surfaces, and in [November 2026](https://developers.google.com/merchant/ucp/latest-updates) Google added an MCP transport in beta. On the network side, Visa launched Intelligent Commerce Connect in April 2026 and expanded its Agentic Ready program to merchants and payment providers in November, and Mastercard added trust and intelligence services to Agent Pay in September.

Consumer agents now sit on top of these rails. Google says Gemini uses AP2 for purchases with Mastercard and Visa tokens and will add UCP next.

## Where Parallel fits

Parallel is the research layer. Its Shopping, Flights, Hotels, and Places APIs return structured options with prices and links to the store, airline, or property, and Monitor watches for price drops or restocks over time. Parallel does not process checkout or payments and does not hold inventory; it returns the link where the user, a checkout protocol, or a browser agent completes the purchase.

## Example

A shopping agent gets the headphones request above. It calls Parallel Shopping with a budget cap:

### Find options under budget with Parallel Shopping

```python
from parallel import Parallel

client = Parallel()  # reads PARALLEL_API_KEY

res = client.shopping.search(
    search_queries=["Sony WH-1000XM6 headphones"],
    objective="New, in stock, from a US retailer",
    max_price=450,
    advanced_settings={"max_results": 5},
)
for p in res.results:
    print(p.merchant, p.price, p.availability, p.url)
```

In a single run on December 10, 2026 (about 4.4 seconds including startup), this returned five listings from Macy's, B&H, two Best Buy Marketplace sellers, and eBay, priced $299.99 to $378. Two were marked `in_stock`; the others left availability out, so the agent treats those as unknown rather than available. It shows the user the two confirmed in-stock options at $348, gets a yes on one, and passes that product URL to the checkout path the merchant supports, or to a browser agent with the user's delegated payment token. For more on that hand-off, see [computer use vs. API for personal agents](https://parallel.ai/articles/computer-use-vs-api-for-personal-agents) and the [product search API](https://parallel.ai/articles/product-search-api) guide.

## Related terms

- [Personal AI agent](https://parallel.ai/learn/personal-ai-agent): an agent that acts for one person across daily life.
- [Browser agent](https://parallel.ai/learn/browser-agent): an agent that operates a web browser, often used for checkout.
- [Proactive agent](https://parallel.ai/learn/proactive-agent): an agent that acts on price drops and other events.
- [Tool calling](https://parallel.ai/learn/tool-calling): how an agent invokes search and checkout tools.

## FAQ

**What is the Agent Payments Protocol?**

AP2 is an open protocol Google announced on September 16, 2025 for authorizing payments that agents start. It works as an extension of A2A and MCP and with UCP, and Google donated it to the FIDO Alliance in April 2026.

**What is the difference between ACP and UCP?**

ACP, from OpenAI and Stripe, started as a checkout protocol for ChatGPT and expanded to product discovery in 2026. UCP, from Google, covers discovery through post-purchase and is built for buying on AI Mode in Google Search and Gemini. A merchant can support both.

**Does an agent need a protocol to buy something?**

No. Where a merchant has no agent integration, a browser agent can use the regular checkout page with the person's approval. Protocols make the hand-off more reliable and give merchants and banks clearer signals about who approved what.

**Does Parallel complete purchases?**

No. Parallel finds and compares options and returns links; checkout and payment happen with the merchant, a commerce protocol, or a browser agent.

[**Start Building**](https://docs.parallel.ai/home)
