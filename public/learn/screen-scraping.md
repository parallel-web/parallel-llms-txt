# Screen scraping

Screen scraping is the automated reading of data from a program's visual output, the text or pixels a person would see, rather than from a data feed or API. The term started with mainframe terminals and now covers bank data aggregation, RPA bots, and AI agents that read rendered web pages.

Screen scraping is the automated collection of data from what another program displays, the characters or pixels a person would read on a terminal, desktop app, or web page, instead of from a documented API. It began with programs that emulated IBM 3270-style mainframe terminals. Today it also covers bank aggregators that log in with a customer's password, robotic process automation (RPA) bots, and AI agents that read rendered pages.

## What is screen scraping

Screen scraping is data extraction from output designed for people, not programs. Wikipedia's [data scraping entry](https://en.wikipedia.org/wiki/Data_scraping) calls it a last resort for systems with no compatible interface. The term has four common uses:

- **Legacy and terminal scraping:** A program connects to a mainframe through a terminal emulator, types what a clerk would type, and reads fields from the 24-by-80 character screen.
- **Financial data aggregation:** An aggregator stores a customer's online banking password, logs in as the customer, and reads balances and transactions, as the [Bank Policy Institute](https://bpi.com/screen-scraping-what-is-it-and-how-does-it-work/) describes.
- **RPA and desktop UI scraping:** Tools such as [UiPath](https://www.uipath.com/automation/screen-scraping-tool) read application windows through UI selectors, with OCR as a fallback.
- **Rendered web pages:** Scripts and AI agents read what a browser shows after JavaScript runs, overlapping with [web scraping](https://parallel.ai/learn/web-scraping).

### Screen scraping in banking and open banking

Regulators in the UK, EU, and US have pushed account data access from credential-based screen scraping toward bank APIs. The UK's Competition and Markets Authority ordered the nine largest banks to build open APIs in its [Retail Banking Market Investigation Order 2017](https://www.gov.uk/government/publications/retail-banking-market-investigation-order-2017/the-retail-banking-market-investigation-order-2017), and UK Open Banking [began rolling out on January 13, 2018](https://www.openbanking.org.uk/news/open-banking-begins-managed-roll/). From September 14, 2019, EU PSD2 standards required banks to give third parties an access interface that identifies them, which [Bird & Bird summarized](https://www.twobirds.com/en/insights/2019/uk/extra-time-awarded-by-fca-for-strong-customer-authentication) as the end of anonymous screen scraping. The European Parliament [approved the PSD3 and Payment Services Regulation package](https://www.europarl.europa.eu/news/en/press-room/20261210IPR49330/new-eu-payment-rules-for-better-protection-against-fraud-and-hidden-fees) in December 2026.

In the US, the CFPB's [Personal Financial Data Rights rule](https://www.govinfo.gov/content/pkg/FR-2024-11-18/html/2024-25079.htm) under Section 1033 (final October 2024) requires a developer interface and says providers cannot meet that duty through screen scraping, without banning it outright. On October 29, 2025, a federal court in Forcht Bank v. CFPB enjoined the CFPB from enforcing the rule until it finishes reconsidering it. A proposed revision has been under White House review since August 4, 2026 ([reginfo.gov](https://www.reginfo.gov/public/do/eoReviewSearch?agencyCode=3170), checked December 2026), so the original compliance dates of April 2026 to April 2030 are not in force. This isn't legal advice.

## How screen scraping works

A screen scraper imitates a user, then reads what comes back. Most implementations follow the same loop:

1. Open a session: a terminal emulator, a desktop application, or a browser, sometimes with stored credentials.
2. Navigate: send keystrokes, clicks, or form input to reach the screen that holds the data.
3. Capture: read the screen buffer at known row and column positions, query UI elements or the DOM, or run OCR on a screenshot.
4. Parse: turn labels and positions into fields, such as an account balance with two decimals.
5. Repeat: refresh on a schedule or on demand, which is why scrapers break when the screen layout changes.

## Key characteristics

- **Reads presentation, not data:** A redesign can break the scraper overnight.
- **Interactive:** It often needs keystrokes, clicks, or form input to reach the right screen.
- **Often logged in:** Terminal and banking scrapers usually hold credentials, which raises security questions.
- **No contract with the source:** There is no versioning, rate guidance, or error format.
- **A fallback:** Teams choose it when no API exists.

## Screen scraping and AI agents

AI agents have revived screen scraping, with a model deciding what to click. Computer-use agents read screenshots and predict mouse and keyboard actions, and [browser agents](https://parallel.ai/learn/browser-agent) drive a browser through the DOM. Both handle sites with no API but cost more and run slower than an API call, as the [computer use vs. API comparison](https://parallel.ai/articles/computer-use-vs-api-for-personal-agents) covers.

Read-only extraction APIs cover public pages where content appears only after interaction. Parallel Extract's advanced mode, [launched in December 2026](https://parallel.ai/blog/introducing-advanced-mode-for-parallel-extract), clicks tabs, paginates, and fills search forms in a headless browser until it reaches the content an objective describes. It does not log in, pay, solve CAPTCHAs, or bypass paywalls. Parallel makes Extract, one of the tools mentioned on this page.

## Example

This request asks advanced mode to search a public practice table on scrapethissite.com. `final_url` shows where the form submission landed.

### Python

```python
import os
import requests

resp = requests.post(
    "https://api.parallel.ai/v1/extract",
    headers={"x-api-key": os.environ["PARALLEL_API_KEY"]},
    json={
        "urls": ["https://www.scrapethissite.com/pages/forms/"],
        "objective": "Search the team table for 'Bruins' and return each season's wins and losses",
        "mode": "advanced",
    },
    timeout=300,
)
resp.raise_for_status()
for r in resp.json()["results"]:
    print(r.get("final_url") or r["url"])
    print(r["excerpts"][0][:400])
```

In a December 18, 2026 test, the call returned in about 12 seconds with `final_url` set to `https://www.scrapethissite.com/pages/forms/?q=Bruins` and a table of 21 Boston Bruins seasons. Advanced mode costs $5 per 1,000 URLs and fast mode costs $1 per 1,000 URLs ([Extract modes docs](https://docs.parallel.ai/extract/modes), checked December 2026).

## Screen scraping vs. web scraping vs. API access

| Approach | What it reads | Needs a login? | Breaks when | Best fit |
| --- | --- | --- | --- | --- |
| Screen scraping | Displayed text or pixels on a terminal, app, or rendered page | Often | The screen layout or labels change | Legacy systems and apps with no API |
| Web scraping | HTML, embedded JSON, or the rendered DOM of public pages | Usually not | Markup or anti-bot rules change | Public pages at known URLs |
| API access | Structured data from a documented endpoint | API key or OAuth token | The provider versions or retires the API | Any source that offers an API |

See also [web scraper vs. web extraction](https://parallel.ai/articles/web-scraper-vs-web-extraction).

## Related terms

- [Web scraping](https://parallel.ai/learn/web-scraping)
- [AI scraping](https://parallel.ai/learn/ai-scraping)
- [Browser agent](https://parallel.ai/learn/browser-agent)
- [Headless browser API](https://parallel.ai/learn/headless-browser-api)
- [Web unlocker](https://parallel.ai/learn/web-unlocker)
- [Web crawler](https://parallel.ai/learn/web-crawler)

## Frequently asked questions

**Is screen scraping illegal?**

Screen scraping is not illegal in itself, but legality depends on the data, the method, and the jurisdiction. Reading public pages has generally fared better in US courts than accessing accounts or bypassing technical barriers. In banking, sharing passwords with third parties can conflict with account terms and with rules such as PSD2. This isn't legal advice.

**What is the difference between screen scraping and web scraping?**

Screen scraping reads what a program displays, such as terminal text, app windows, or a rendered page, often by imitating a user. Web scraping parses the HTML or JSON a website sends to a browser. Web scraping is usually one request per page, while screen scraping often involves navigation, clicks, and a logged-in session.

**Is screen scraping still used in banking?**

Screen scraping is still used in US banking, though APIs carry a growing share of traffic. The UK and EU moved most account access to bank APIs in 2018 and 2019. The CFPB's 2024 Section 1033 rule aimed to move the US market away from credential-based scraping, but a court has barred enforcement since October 29, 2025.

**Is RPA the same as screen scraping?**

RPA is broader than screen scraping, but most RPA platforms include screen scraping as one capability. An RPA bot reads values from application screens and also types, clicks, and moves data between systems. Platforms such as UiPath read through UI automation selectors first and fall back to OCR when an application exposes no readable elements.

**Do AI agents use screen scraping?**

Computer-use and browser agents use a form of screen scraping, because they read screenshots or the page structure and decide what to click next. Read-only extraction APIs handle a narrower case. Parallel Extract's advanced mode clicks and fills forms on public pages to reach content, then returns it as text, without logging in or transacting.

To read rendered public pages from your own agent, [start building with Parallel Extract](https://parallel.ai/products/extract).
