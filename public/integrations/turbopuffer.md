[Integrations](https://parallel.ai/integrations)

# Use Parallel with turbopuffer

Build a search harness on your private documents and the live web, without building retrieval and research in-house.

[View turbopuffer setup](https://docs.parallel.ai/data-integrations/turbopuffer)[Get an API key](https://turbopuffer.com/dashboard)

## What you can do

* Healthcare: compare your trial data with competitors’ latest results and FDA approvals.
* Finance: check past memos against new earnings reports and market news.
* Legal: check case files against recent rulings and regulatory changes.

## How it works

Parallel connects to your turbopuffer [namespace](https://turbopuffer.com/docs/concepts#namespace) through a read-only MCP server.

In a single Task API or Responses API request, you can ask Parallel to search your private data, research the public web, and combine findings from both sources into one answer with citations.

Once your admin saves the turbopuffer key, anyone who can use the Task API or Responses API in your Parallel organization can search the namespace. Text from your documents can appear in web search queries.

## Set up in three steps

1. Enable [full-text search](https://turbopuffer.com/docs/fts) on your document text, then create a key with Read permission in the [turbopuffer dashboard](https://turbopuffer.com/dashboard). Anyone with this key can read every namespace in that turbopuffer organization.
2. Ask your Parallel admin to enable turbopuffer in [Settings → Connectors](https://platform.parallel.ai/settings?tab=data-connections) and save the key, namespace ID, and region.
3. Include the connector’s MCP URL in `mcp_servers` for the [Task API](https://docs.parallel.ai/task-api/mcp-tool-call) or an `mcp` tool for the [Responses API](https://docs.parallel.ai/responses-api/features/mcp-tools), then run a sample query.

[View turbopuffer setup](https://docs.parallel.ai/data-integrations/turbopuffer)

Category

[Data Platforms](https://parallel.ai/integrations?category=data-platforms)

Available as

API / tool calling

Product surface

Parallel Task API and Responses API with the turbopuffer MCP server

Quick links

* [Setup and documentation](https://docs.parallel.ai/data-integrations/turbopuffer)
* [Get a turbopuffer API key](https://turbopuffer.com/dashboard)

Last verified: 21 December 2026

## Related integrations

### [Snowflake](https://parallel.ai/integrations/snowflake)

Call Parallel from Snowflake SQL with a UDTF to enrich rows with current web data.

Data Platforms

### [Supabase](https://parallel.ai/integrations/supabase)

Call Parallel from a Supabase Edge Function to add live web data to server-side application workflows.

Data Platforms

### [Vercel AI SDK](https://parallel.ai/integrations/vercel-ai-sdk)

Add Parallel web search and research to AI SDK apps through the Parallel toolkit, AI Gateway, or Vercel Marketplace integration.

Agent Frameworks
