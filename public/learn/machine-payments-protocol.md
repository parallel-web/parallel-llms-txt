# What is the Machine Payments Protocol (MPP)? How agents pay over HTTP 402

The Machine Payments Protocol lets software pay for an API call inside the HTTP request, with no account or API key. This page explains the 402 exchange, the charge and session intents, how MPP compares with x402, ACP, and AP2, and how to try it.

## The short answer

The Machine Payments Protocol (MPP) is an open protocol, co-authored by Tempo and Stripe and launched on March 18, 2026, that lets an agent, app, or person pay for a resource in the same HTTP request. The server answers an unpaid request with `402 Payment Required` and a `WWW-Authenticate: Payment` challenge. The client pays, retries with an `Authorization: Payment` credential, and gets the resource back with a `Payment-Receipt`. Payments can settle in stablecoins, cards, or other methods.

## What is the Machine Payments Protocol?

The Machine Payments Protocol is a payment layer for HTTP that gives the long-unused 402 status code a standard challenge and response. [Stripe](https://stripe.com/blog/machine-payments-protocol) and [Tempo](https://tempo.xyz/blog/mainnet) announced it on March 18, 2026 as an open standard for agentic payments, where software pays without a person filling in a checkout form.

MPP has two parts, according to the [mpp.dev governance page](https://mpp.dev/governance):

- **The core specification**, published as the IETF Internet-Draft [The "Payment" HTTP Authentication Scheme](https://datatracker.ietf.org/doc/draft-httpauth-payment/). It defines the challenge, credential, and receipt and says nothing about any particular payment rail.
- **Payment methods**, each specified and maintained by the rail behind it, such as Tempo, Stripe, Visa, Lightning, or Solana. Anyone can add a method without approval.

The buyer can be an [AI agent](https://parallel.ai/learn/ai-agent), a script, or a person. The seller can be an API, a website, or an MCP server, through MPP's binding for the [Model Context Protocol](https://parallel.ai/learn/model-context-protocol).

## How MPP works: the HTTP 402 exchange

MPP works in four steps: request, challenge, paid retry, receipt.

1. The client requests a resource, for example `POST /api/search`.
2. The server replies `402 Payment Required` with a `WWW-Authenticate: Payment` header. The header names a `method` (such as `tempo`), an `intent` (such as `charge`), and a base64url `request` with the amount, currency, and recipient.
3. The client pays through that method and retries with `Authorization: Payment <credential>`, which carries the proof of payment.
4. The server verifies the proof and returns `200 OK` with a `Payment-Receipt` header.

A failed or expired credential gets a fresh 402 challenge, and a server can bind a challenge to the exact request body with a `digest` parameter.

### Charge vs session

MPP calls the type of payment an intent. The main two are charge and session.

- **Charge** is one request, one payment, one receipt. The server settles before it responds. It fits fixed-price API calls, pay-per-article content, and MCP tool calls ([mpp.dev charge](https://mpp.dev/intents/charge)).
- **Session** opens reusable payment state. On Tempo, the buyer deposits stablecoins into a payment channel once, signs off-chain vouchers as it uses the service, and the server settles on-chain in batches ([mpp.dev Tempo sessions](https://mpp.dev/payment-methods/tempo/session)). Sessions suit per-token billing and sub-cent prices. The [MPP FAQ](https://mpp.dev/faq) says sessions handle payments as small as 0.0001 USD (checked December 18, 2026).

A third intent, subscription, covers recurring fixed payments.

## Key characteristics

- **Rail-neutral core:** The [payment methods table](https://mpp.dev/payment-methods) listed 11 named methods on December 18, 2026. Tempo, Stripe, Visa's card method, and Lightning were marked production.
- **No account needed:** A buyer with a funded wallet or a delegated card token can pay a service it has never used before.
- **Official SDKs:** `mppx` (TypeScript, the reference implementation), `pympp` (Python), `mpp-rs` (Rust), and `mpp-go` (Go).
- **Discovery:** The [MPP services directory](https://mpp.dev/services) offers a JSON catalog and a read-only MCP server for agents. It listed 143 services on December 18, 2026.

## Stripe and Tempo support for MPP

Stripe accepts MPP payments through its PaymentIntents API and settles them to the seller's Stripe balance. These are the limits in [Stripe's machine payments docs](https://docs.stripe.com/payments/machine), checked December 18, 2026:

| Item | Stripe detail |
| --- | --- |
| Card payments | Shared Payment Tokens (SPTs), minimum 0.50 USD |
| Stablecoin payments | Minimum 0.01 USDC |
| MPP stablecoin networks | Tempo (USDC.e), Solana (USDC) |
| x402 stablecoin network | Base (USDC) |
| MPP sessions | Sub-cent increments, minimum settlement 0.01 USDC |

Tempo is the payments blockchain whose mainnet launched alongside MPP. Tempo Labs authors the core draft with Stripe, maintains the `tempo` payment method, and runs the services directory.

## Example

Parallel's gateway at `parallelmpp.dev` shows what a real MPP challenge looks like. Disclosure: Parallel is a launch partner of MPP, and [Stripe's launch post](https://stripe.com/blog/machine-payments-protocol) quotes founder Parag Agrawal: "We integrated machine payments with Stripe in just a few lines of code, and now agents can autonomously pay per API call for web access." Parallel's Search, Extract, and Task APIs are [in the services directory](https://parallel.ai/blog/tempo-stripe-mpp).

An unpaid request is free and returns the challenge (run December 18, 2026, values trimmed):

### cURL

```bash
curl -si -X POST https://parallelmpp.dev/api/search \
  -H 'content-type: application/json' \
  -d '{"objective":"test"}'

# HTTP/2 402
# www-authenticate: Payment id="QsqASegb...", realm="parallelmpp.dev",
#   method="tempo", intent="charge", request="eyJhbW91bnQiOiIxMDAwMCIs...",
#   expires="2026-12-18T23:33:31.844Z", opaque="eyJfbXBweF9zY29wZSI6..."
# payment-required: eyJ4NDAyVmVyc2lvbiI6Miwi...
```

Decoding the `request` value gives the price in base units of USDC.e, the bridged USDC on Tempo mainnet (chain ID 4217, token address per the [Tempo token list](https://tokenlist.tempo.xyz/list/4217)). USDC.e has six decimals, so `10000` is $0.01:

### JSON

```json
{
  "amount": "10000",
  "currency": "0x20c000000000000000000000b9537d11c60e8b50",
  "methodDetails": { "chainId": 4217 },
  "recipient": "0x90861eab9f31bd9d69221808674a3dc5dac3c713"
}
```

The same response carries an x402 `payment-required` header for USDC on Base, so one endpoint serves both protocols. The `mppx` CLI (version 0.23.5, checked December 18, 2026) can read an offer without paying. `npx mppx inspect https://parallelmpp.dev/api/search --body '{"query":"test"}'` reports the price as 0.01 USDC.e and `payment: not attempted`. To pay, create a local account, fund its Tempo address with USDC.e, and send the request. The second command spends real funds:

### Shell

```bash
npx mppx account create
npx mppx https://parallelmpp.dev/api/search \
  -J '{"query":"AI payments 2026","mode":"fast"}'
```

The free discovery document at [parallelmpp.dev/api](https://parallelmpp.dev/api) listed these prices on December 18, 2026: Search $0.01 per request, Extract $0.01 per URL, Task $0.10 (pro) or $0.30 (ultra), and Responses $0.01 to $0.25 depending on effort. [How we built parallelmpp.dev](https://parallel.ai/blog/parallel-mpp-dev) explains the stateless HMAC challenges.

## MPP vs x402 vs ACP vs AP2

The four protocols cover two layers, and teams often combine them. MPP and x402 move money inside an HTTP request. ACP and AP2 handle the commerce and authorization around a purchase. Stripe supports both MPP and x402, and AP2 publishes an x402 sample.

|  | MPP | x402 | ACP | AP2 |
| --- | --- | --- | --- | --- |
| Layer | Payment over HTTP 402 | Payment over HTTP 402 | Checkout between agent and merchant | Proof that a user authorized an agent's payment |
| Stewards | Tempo and Stripe, core draft submitted to the IETF | x402 Foundation at the Linux Foundation, contributed by Coinbase | Stripe, OpenAI, and Meta | FIDO Alliance, donated by Google |
| Wire format | `WWW-Authenticate: Payment`, `Authorization: Payment`, `Payment-Receipt` | `PAYMENT-REQUIRED`, `PAYMENT-SIGNATURE`, `PAYMENT-RESPONSE` | Checkout sessions and delegated payment tokens | Signed checkout and payment mandates |
| Payment methods | Stablecoins, cards via SPTs, Lightning, custom | On-chain schemes, mostly USDC | Any compatible PSP, Stripe SPTs first | Cards and other pull methods, stablecoins via x402 |
| Best fit | Pay-per-call APIs that want several rails or sessions | Pay-per-call APIs whose buyers hold x402 wallets | Buying goods from a merchant inside an agent | Purchases that need verifiable user intent and an audit trail |

Sources, checked December 18, 2026: [mpp.dev MPP vs x402](https://mpp.dev/mpp-vs-x402), [x402 v1 to v2 migration guide](https://docs.x402.org/guides/migration-v1-to-v2), [Linux Foundation x402 announcement](https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications), [Stripe ACP docs](https://docs.stripe.com/agentic-commerce/acp), [AP2 docs](https://ap2-protocol.org/), and [Google's AP2 post](https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/).

x402 is the better fit when buyers already hold x402 wallets or a service wants the Coinbase facilitator, which [Coinbase says](https://docs.cdp.coinbase.com/x402/welcome) has processed more than 100 million x402 payments. MPP's `charge` intent maps onto x402's `exact` scheme, so `mppx` can serve both from one route. AP2 is designed to give merchants and payment providers cryptographic proof of what a user approved, and its April 2026 v0.2 release added human-not-present payments. For the shopping side, see [agentic commerce](https://parallel.ai/learn/agentic-commerce).

## Limitations and open questions

- **Not yet a ratified standard:** The core spec is an individual Internet-Draft at revision -01 (September 9, 2026) with no working group, and it expires March 13, 2027 unless revised ([IETF Datatracker](https://datatracker.ietf.org/doc/draft-httpauth-payment/), checked December 18, 2026).
- **Card minimums:** Stripe's 0.50 USD SPT minimum ([Stripe docs](https://docs.stripe.com/payments/machine), checked December 2026) puts sub-cent pricing in stablecoin or session territory.
- **Spend controls sit with the client and wallet:** The draft requires clients to check the amount, recipient, currency, and expiry before paying. MPP itself sets no budget. Limits come from the client SDK and the wallet, such as Tempo's [access-key spending limits](https://tempo.com/developers/docs/accounts/access-keys/spending-limits) (checked December 18, 2026).
- **Uneven method maturity:** Several methods are marked "Available" rather than production on mpp.dev.
- **Final payments:** Some sellers, including Parallel's gateway, state that on-chain payments are not refundable.

## Related terms

- [Agentic commerce](https://parallel.ai/learn/agentic-commerce): agents shopping for people, where ACP and AP2 operate.
- [Model Context Protocol (MCP)](https://parallel.ai/learn/model-context-protocol): the tool protocol MPP binds to.
- [Tool calling](https://parallel.ai/learn/tool-calling): how an agent invokes a paid API.
- [Autonomous agent](https://parallel.ai/learn/autonomous-agent): an agent that acts without step-by-step approval.
- [AI agent](https://parallel.ai/learn/ai-agent): the most common MPP buyer.

## Frequently asked questions

**Is the Machine Payments Protocol an official internet standard?**

No. The core specification is an individual IETF Internet-Draft, draft-httpauth-payment-01, last updated September 9, 2026. It lists Standards Track as its intended status, but no IETF working group has adopted it and it is not an RFC. The draft expires on March 13, 2027 unless a new revision is posted. Payment methods and intents are specified separately at paymentauth.org.

**What is the difference between MPP and x402?**

MPP and x402 both use HTTP 402 to charge for a request. MPP puts the challenge in a `WWW-Authenticate: Payment` header and supports any payment method, including cards and Lightning, plus session payments. x402 uses `PAYMENT-REQUIRED` and `PAYMENT-SIGNATURE` headers for on-chain schemes, mostly USDC, and is stewarded by the x402 Foundation. Stripe accepts both, and one endpoint can serve both.

**Does Stripe support MPP?**

Yes. Stripe co-authored MPP and accepts MPP payments through the PaymentIntents API. As of December 2026, [Stripe's docs](https://docs.stripe.com/payments/machine) list a 0.50 USD minimum for cards through Shared Payment Tokens and a 0.01 USDC minimum for stablecoins on Tempo or Solana. Funds settle to the seller's Stripe balance in its default currency. Stripe also accepts x402 payments in USDC on Base.

**What does Tempo do in MPP?**

Tempo is a payments blockchain whose mainnet launched on March 18, 2026, the same day as MPP. Tempo Labs co-authors the core IETF draft with Stripe, maintains the `tempo` payment method for stablecoin charges, sessions, and subscriptions, and maintains the `mppx` SDK with Wevm. Tempo also runs the MPP services directory where agents find paid APIs.

**How do I stop an agent from overspending with MPP?**

Set limits in the client and the wallet. In `mppx`, `maxAmount` caps each charge and `maxDeposit` caps each session channel ([mpp.dev spend guide](https://mpp.dev/guides/managing-agent-spend)). On Tempo, give the agent an access key with a per-token spending limit, an expiry, and scopes, which Tempo enforces on every transaction and the owner can revoke in Tempo Wallet ([Tempo docs](https://tempo.com/developers/docs/accounts/access-keys/spending-limits), checked December 2026).

To let an agent call Parallel Search, Extract, and Task with no API key, follow the [agentic payments guide](https://docs.parallel.ai/integrations/agentic-payments) or point the agent at [parallelmpp.dev](https://parallelmpp.dev).

**Related reading:** [Parallel is live on Tempo with MPP](https://parallel.ai/blog/tempo-stripe-mpp) / [How we built parallelmpp.dev](https://parallel.ai/blog/parallel-mpp-dev) / [Agentic commerce](https://parallel.ai/learn/agentic-commerce) / [The essential APIs every AI agent needs in 2026](https://parallel.ai/articles/the-essential-apis-every-ai-agent-needs-in-2026)
