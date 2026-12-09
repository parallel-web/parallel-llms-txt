# Overview of Parallel Web Systems’ Bots

Parallel uses robots and user agents to gather public web content for its products and to retrieve web content at users' direction. Parallel publishes named user agents so webmasters and content owners can manage and identify how their content is accessed. Below is information on how Parallel accesses web content:

## **ShapBot**

ShapBot collects publicly available web content to build and maintain Parallel's search index, maximizing site visibility in search results. Restricting ShapBot prevents our system from indexing your content, which may reduce your site's visibility and discoverability through Parallel's web APIs and search features.

ShapBot follows the rules in the `User-agent: ShapBot` group, or the `*` group if no ShapBot group exists. Changes to robots.txt take effect within about a day.

To slow ShapBot down without blocking it, set `Crawl-delay` in the ShapBot group. ShapBot also pauses when a 429 or 503 response includes a `Retry-After` header. It slows down on its own when your site is rate-limiting it, overloaded, or not responding.

```
User-agent: ShapBot
Crawl-delay: 5
```

ShapBot signs its requests with Web Bot Auth (HTTP Message Signatures, RFC 9421). Public keys are published at [shapbot.parallel.ai/.well-known/http-message-signatures-directory](https://shapbot.parallel.ai/.well-known/http-message-signatures-directory).

Full user-agent string: `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; ShapBot/0.1.0`

For the complete list of ShapBot IPs, see [shapbot.json](https://docs.parallel.ai/resources/shapbot.json).

## **Keep a page out of Parallel’s search index**

Add a noindex rule to the page:

- In the page’s `<head>`: `<meta name="robots" content="noindex">`, or `<meta name="shapbot" content="noindex">` for ShapBot only.
- In the HTTP response: `X-Robots-Tag: noindex`, or `X-Robots-Tag: shapbot: noindex` for ShapBot only.

The rule takes effect after ShapBot crawls the page again and our index refreshes. This can take days. ShapBot must be able to fetch the page to read the rule, so do not block the page in robots.txt.

## **Shap-User**

Shap-User identifies itself when accessing content on behalf of users, giving content owners visibility into user-initiated requests. Shap-User is not used for crawling the web in an automatic fashion. Shap-User is intended to provide visibility rather than to be managed through automated controls. To manage automated crawling, see ShapBot above.

Shap-User signs its requests with Web Bot Auth (HTTP Message Signatures, RFC 9421). Public keys are published at [shap-user.parallel.ai/.well-known/http-message-signatures-directory](https://shap-user.parallel.ai/.well-known/http-message-signatures-directory).

Full user-agent string: `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko); compatible; Shap-User/0.1.0`

## **Contact & Support**

If you believe that ShapBot may be malfunctioning, or need assistance, please contact us at [support@parallel.ai](mailto:support@parallel.ai). Please reach out from an email that includes the domain you are contacting us about, as it is otherwise difficult to verify reports.

## **Content Inquiries & Partnerships**

Content owners with questions about our search index, or who would like to explore joining Index by Parallel, can reach us at [index@parallel.ai](mailto:index@parallel.ai).
