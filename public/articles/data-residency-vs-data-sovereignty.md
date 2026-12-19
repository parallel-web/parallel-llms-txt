# Data residency vs data sovereignty for AI agents

Data residency is where data is stored and processed; data sovereignty is whose laws govern that data and who can compel access to it, so an EU data center doesn't deliver sovereignty when the provider answers to another country's laws. This guide covers both terms, what the GDPR does and doesn't require, why European buyers ask about sovereignty, and how both questions apply to every tool call an AI agent makes.

This article isn't legal advice. It explains the two terms and how they apply to agents that search the web.

## What data residency is

Data residency is where data is stored and processed. A residency commitment says, for example, that requests to a service are processed in the EU. It's a property of a provider's architecture, so an engineer can check it. Our glossary has a short definition of [data residency](https://parallel.ai/learn/data-residency).

## What data sovereignty is

Data sovereignty is the principle that data is governed by the laws of a particular jurisdiction. A sovereignty requirement asks who controls the provider, which courts it answers to, and which governments can order it to hand over data. It's a legal and corporate question as much as a technical one.

## How they differ

|  | Data residency | Data sovereignty |
| --- | --- | --- |
| The question it answers | Where data is processed and stored | Whose laws govern it |
| What decides it | The provider's infrastructure | The provider's ownership and legal obligations |
| Can a US company offer it in the EU | Yes | Not on its own |

Requirements often use the words loosely. A form that asks for "sovereign" hosting may only need residency, and a form that asks for "EU hosting" may be asking about jurisdiction. Settle which one is meant before you shortlist vendors, because the two lead to different answers.

## The GDPR doesn't require data residency

The [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj) allows personal data to leave the EU under the transfer rules in Chapter V, for example with an adequacy decision or Standard Contractual Clauses. Teams choose residency anyway when a customer contract or sector rule requires it, or when keeping data in the region is simpler than documenting a transfer.

## Why European buyers ask about sovereignty

The US CLOUD Act, [18 U.S.C. § 2713](https://www.law.cornell.edu/uscode/text/18/2713), requires covered US providers to disclose data in their possession, custody, or control regardless of where it's stored. The Court of Justice also invalidated the earlier EU-US Privacy Shield in [Schrems II](https://curia.europa.eu/juris/liste.jsf?num=C-311/18) in 2020. Its replacement, the [EU-US Data Privacy Framework](https://ec.europa.eu/commission/presscorner/detail/en/ip_23_3721), was adopted in 2023 and is under legal challenge. That history is why some buyers want more than a valid transfer mechanism.

## What changes for AI agents

A database sits in one place. An agent calls many services to answer one request, including a model provider, a web search API, a page extraction API, and logging tools. You have to check residency and sovereignty for each of them.

Teams often overlook the web search call. Agents write search queries from user tasks, so a query can carry names, companies, and other details the user typed, and where those queries go matters as much as where the database sits.

## Where Parallel fits

Parallel offers EU data residency to all customers with their existing API key. It covers [Search API](https://parallel.ai/products/search) requests in turbo, fast, and basic modes, and Extract API requests in fast mode, sent to the EU endpoint. EU traffic has zero data retention by default. This is a residency offering, not a sovereignty offering.

Parallel is a US company, as its [privacy policy](https://parallel.ai/privacy-policy) states, so EU residency doesn't change its jurisdiction. Queries, objectives, results, excerpts, and inference stay in the EU, with zero data retention. Content-free billing, metrics, and edge logs go to the US. Extract sends URLs to the public page cache outside the EU and can fetch uncached pages live. EU Search serves results from the index and makes no live fetches. Only Extract fetches pages live. If your requirement is sovereignty, our [guide to EU search APIs](https://parallel.ai/articles/best-web-search-apis-eu-data-residency) covers other options. See the [EU data residency docs](https://docs.parallel.ai/resources/eu-data-residency).

## FAQ

### Is data residency the same as data sovereignty?

No. Data residency is where data is stored and processed. Data sovereignty is whose laws govern the data and who can compel access to it.

### Does the GDPR require data to stay in the EU?

No. The GDPR allows transfers outside the EU under Chapter V, for example with an adequacy decision or Standard Contractual Clauses.

### What is sovereign AI?

Sovereign AI usually means AI systems whose models, compute, data, or operators are controlled within a particular country or region. The term has no single legal definition, so ask which parts a requirement covers.

### Is Parallel's EU endpoint a sovereign deployment?

No. It covers Search API requests in turbo, fast, and basic modes, and Extract API requests in fast mode, sent to the EU endpoint. Parallel is a US company. EU Search serves results from the index and makes no live fetches. Only Extract fetches pages live. Content-free billing, metrics, and edge logs go to the US. Extract sends URLs outside the EU for cache lookups and live fetching.

## Sources

All accessed October 14, 2026.

- [Regulation (EU) 2016/679 (GDPR)](https://eur-lex.europa.eu/eli/reg/2016/679/oj), Chapter V
- [18 U.S.C. § 2713](https://www.law.cornell.edu/uscode/text/18/2713)
- [CJEU, Case C-311/18 (Schrems II)](https://curia.europa.eu/juris/liste.jsf?num=C-311/18)
- [European Commission press release IP/23/3721](https://ec.europa.eu/commission/presscorner/detail/en/ip_23_3721)
- [Parallel Privacy Policy](https://parallel.ai/privacy-policy)
