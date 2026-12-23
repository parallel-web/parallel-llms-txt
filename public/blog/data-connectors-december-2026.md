# Bring your own AlphaCreek, CEOInterviews.ai, Coresignal, Hirebase, and Upspring license to Parallel research tasks

Links: [Browse Data Connectors](https://parallel.ai/data-connectors)

## Summary

Existing users of AlphaCreek, CEOInterviews.ai, Coresignal, Hirebase, and Upspring can now bring data from those platforms into Parallel through Parallel Data Connectors.

In September we launched [Data Connectors](https://parallel.ai/blog/data-connectors), which bring specialized data from third-party providers into Parallel’s Task and Responses APIs. Today we’re adding five new providers under the Bring Your Own License (BYOL) model. Each provider requires an existing account for connection with Parallel.

## Five new specialized data connectors

- **AlphaCreek** returns [SEC and UK FCA filings with a citation link for each passage](https://www.alphacreek.ai/docs).
- [**CEOInterviews.ai**](https://www.ceointerviews.ai/) compiles 300K+ podcasts, TV interviews, and conference talks, speaker-attributed and dated, for executives across the S&P 500 and more.
- **Coresignal** provides [company, employee, and job posting data](https://coresignal.com/mcp-server/).
- **Hirebase** offers [job data from the career pages](https://www.hirebase.org/) of more than 1.2M companies.
- **Upspring** tracks [advertisers and their ads across Meta, TikTok, YouTube, Google, LinkedIn, Reddit, and AppLovin](https://www.upspring.ai/mcp), with spend and traffic shown as [tiers from D to A+](https://www.upspring.ai/mcp).

**Example:** Give Parallel a list of target accounts and ask which ones are hiring for data roles and changing their ad activity. Parallel pulls open roles through Coresignal and current ads and spend tiers through Upspring. It fills in the rest from the web.

## How it works

BYOL connects a provider you already license to a Task or Responses API request. You add the provider’s remote MCP server and your credentials to the request. Parallel lists the server’s tools and calls them when they help the task, alongside its default web research ([docs](https://docs.parallel.ai/resources/data-connectors)).

On the Task API, pass the server in `mcp_servers`:

### Task API

```json
{
  "input": "Summarize what changed in the risk factors of Ford's latest 10-K.",
  "processor": "pro",
  "mcp_servers": [
    {
      "type": "url",
      "name": "alphacreek",
      "url": "https://mcp.alphacreek.ai/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_ALPHACREEK_API_KEY"
      }
    }
  ]
}
```

On the Responses API, pass the same server as an OpenAI `mcp` tool ([docs](https://docs.parallel.ai/responses-api/features/mcp-tools)). For servers that use OAuth, you generate the token separately and send it as a bearer header ([MCP Tool Calling](https://docs.parallel.ai/task-api/mcp-tool-call)).

## Get started with BYOL Data Connectors

Browse the [Data Connectors directory](https://parallel.ai/data-connectors) to see each provider and how to access it. Connect a provider in Settings → Connectors, or pass its MCP server directly in a request. For setup details, read the [Data Connectors docs](https://docs.parallel.ai/resources/data-connectors) and [MCP Tool Calling](https://docs.parallel.ai/task-api/mcp-tool-call).

If you provide data and want your source listed, request it from the [directory](https://parallel.ai/data-connectors).
