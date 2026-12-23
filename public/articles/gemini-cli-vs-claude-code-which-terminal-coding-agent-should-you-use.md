# Gemini CLI vs Claude Code: which terminal coding agent should you use?

Google now has two terminal agents: Gemini CLI for organizations and paid API keys, and Antigravity CLI for individual accounts. This guide compares both with Claude Code on access, models, context windows, pricing, permissions, and automation, then shows how to connect the same web tools to all three.

## Key takeaways

- If you use a personal Google account, the Google agent to compare with Claude Code is Antigravity CLI. Free, Google AI Pro, and Google AI Ultra access moved there from Gemini CLI on June 18, 2026.
- Gemini CLI continues for organizations with a Gemini Code Assist Standard or Enterprise license and for paid API keys. It's open source and still gets regular releases.
- Claude Code starts at $20 a month and runs Claude Opus 5.5 by default.
- Antigravity CLI starts at $0, and its paid plans include Claude Opus 5.5 and Sonnet 5.5 alongside Gemini 4 models.
- All three support the Model Context Protocol (MCP), so the same external tools work in each.

## The short answer

**Choose Antigravity CLI** if you want to start free with a Google account, or want Gemini and Claude models in one terminal agent.

**Choose Gemini CLI** if your organization has Gemini Code Assist on Google Cloud, or you want an open source agent that you can read, modify, and run on your own API key.

**Choose Claude Code** if you want Anthropic's own agent for its models, with one subscription that covers the terminal, IDE extensions, desktop, and web.

## Gemini CLI, Antigravity CLI, and Claude Code compared

Plans and models checked December 15, 2026.

|  | Gemini CLI (`gemini`) | Antigravity CLI (`agy`) | Claude Code (`claude`) |
| --- | --- | --- | --- |
| Who it's for | Organizations with Gemini Code Assist Standard or Enterprise, and paid API keys | Free, Google AI Pro, and Google AI Ultra accounts, and Google Cloud teams | Claude Pro, Max, Ultra, Team, and Enterprise plans, or API billing |
| Starting price | Included with a Code Assist license, or pay per token | $0, with a quota that refreshes weekly | $20 a month, or $17 a month billed annually |
| Models | Gemini models, chosen by Auto or by you | Gemini 4 Hydrogen on free accounts; Gemini 4 Neon, Gemini 4 Carbon, Claude Sonnet 5.5, and Claude Opus 5.5 on paid plans | Claude models; Opus 5.5 by default |
| Source | Open source (Apache 2.0) | See Google's terms | Proprietary |
| MCP config | `~/.gemini/settings.json` | `~/.gemini/config/mcp_config.json` | `claude mcp add` |
| Scripting | Headless mode | `agy -p` | `claude -p` |

## Which Google CLI should you use?

Google introduced Antigravity CLI in May 2026 and [moved individual accounts to it](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) on June 18. It's written in Go, runs several agents in the background, and shares its agent harness with the Antigravity desktop app. It keeps Gemini CLI's main building blocks: Agent Skills, hooks, subagents, and extensions, which are now called plugins.

Gemini CLI is still maintained for Code Assist teams. Its [README](https://github.com/google-gemini/gemini-cli) recommends Antigravity CLI for Gemini 4 and later models, because Gemini CLI's harness was tuned for earlier generations.

If you're moving from one to the other, `agy` detects an existing Gemini CLI setup on first launch and offers to convert it. You can also run `agy plugin import gemini` to bring extensions across. Google's [migration guide](https://antigravity.google/docs/cli/gcli-migration) lists the paths that change.

## Models

Gemini CLI's `[/model](https://geminicli.com/docs/cli/model)`[ command](https://geminicli.com/docs/cli/model) offers Auto, which picks between Pro and Flash models based on the task, or a specific model that you name.

Antigravity CLI's [model list](https://antigravity.google/docs/models) depends on your plan. Every account gets Gemini 4 Hydrogen. Paid Google AI Pro and Ultra plans add Gemini 4 Neon, Gemini 4 Carbon, Claude Sonnet 5.5, and Claude Opus 5.5. Paid plans also have Orchestrator, which pairs a larger model for planning with a faster one for edits and tests.

Claude Code [defaults to Claude Opus 5.5](https://code.claude.com/docs/en/model-config) on every subscription plan. You can switch to Sonnet 5.5 or Haiku 5.5 for lighter work, or to Fable 5.2 for the hardest tasks. Fable is included on Max and Ultra for up to half your weekly limit, and uses paid credits on Pro.

We haven't included a benchmark score, because results for a coding agent depend on the model, the harness, and the effort setting together. Try two or three real tasks from your own repository in each tool. That will tell you more than a leaderboard.

## Context windows

Current Claude models have a [1 million token context window](https://platform.claude.com/docs/en/about-claude/models/overview), and Claude Code compacts a session near 400,000 tokens by default. Antigravity lists [up to 512,000 tokens](https://antigravity.google/docs/models) for Gemini 4 Neon. In Gemini CLI, the window depends on the model you pick. Any of these holds a large slice of a codebase at once.

What fills the window matters as much as its size. When an agent needs information from outside your code, such as how a library behaves in its latest release, a few relevant excerpts leave more room for your files than whole documentation pages do. [Parallel's Search API](https://parallel.ai/products/search) is built around that idea: it returns compact excerpts, ranked by how useful they are for the model's next step.

## Pricing and limits

**Antigravity CLI** is free to start, with a quota that [refreshes weekly](https://antigravity.google/docs/plans). Google AI Pro and Ultra have higher quotas that refresh every five hours, up to a weekly limit. You can also run it on your own Gemini API key.

**Gemini CLI** comes with Gemini Code Assist licenses, at [1,500 requests per user per day on Standard and 2,000 on Enterprise](https://geminicli.com/docs/resources/quota-and-pricing). With a paid API key, you pay for the tokens you use.

**Claude Code** is included in [Claude's paid plans](https://claude.com/pricing). Pro is $20 a month, or $17 a month billed annually. Max is $100 a month for 5x Pro's usage. Ultra is $200 a month for 10x Pro's weekly usage, with no five-hour limit for verified accounts. Claude Code shares its limits with the Claude apps.

## Permissions and automation

The agents start with different defaults. Antigravity CLI [asks before it writes files, runs shell commands, or uses web tools](https://antigravity.google/docs/cli/features), and has an `auto` mode that approves workspace edits and runs commands in a sandbox. Interactive Claude Code sessions [start in auto mode](https://code.claude.com/docs/en/permission-modes), where a classifier reviews actions in the background. Both have a plan mode that explores the code before changing it.

For scripts and CI, all three can run a single prompt without the interactive interface. Claude Code also has an official [GitHub Action](https://code.claude.com/docs/en/github-actions) that responds to `@claude` mentions or runs on a schedule.

## Giving any of them better web access

Every model has a training cutoff, so a coding agent needs the web to check a library's latest release or look up a new error message. All three tools can search the web on their own, and Google's agents have Google Search built in, with its index coverage and freshness.

[Parallel MCP](https://parallel.ai/mcp) is an additional option (we make it). It returns excerpts dense enough to work from without opening each page, and it behaves the same way in every client, so your setup carries over if you switch agents. Search, fetch, and decisions are free with no API key. Signing in or adding a key adds `web_research` and higher rate limits.

In Claude Code, [register it with one command](https://docs.parallel.ai/integrations/mcp/quickstart):

### Shell

```shell
claude mcp add --transport http parallel https://mcp.parallel.ai/mcp
```

In Gemini CLI, add it to your settings file:

### ~/.gemini/settings.json

```json
{
  "mcpServers": {
    "Parallel": {
      "httpUrl": "https://mcp.parallel.ai/mcp"
    }
  }
}
```

In Antigravity CLI, add it to the MCP config file, then type `/mcp` to check that it's connected:

### ~/.gemini/config/mcp_config.json

```json
{
  "mcpServers": {
    "parallel": {
      "serverUrl": "https://mcp.parallel.ai/mcp"
    }
  }
}
```

Our guides to the best MCP servers for [Gemini CLI](https://parallel.ai/articles/best-mcp-servers-for-gemini-cli) and [Antigravity](https://parallel.ai/articles/best-mcp-servers-for-antigravity) cover what else is worth adding.

## Frequently asked questions

### Is Gemini CLI still free?

Free individual access moved to Antigravity CLI on June 18, 2026. Gemini CLI itself is still open source, and you can use it with a Gemini Code Assist Standard or Enterprise license or a paid API key.

### What is the main difference between Gemini CLI and Claude Code?

Gemini CLI is Google's open source agent for Gemini models, used mainly by organizations on Google Cloud. Claude Code is Anthropic's proprietary agent for Claude models, included in Claude's paid plans from $20 a month.

### Can I use Claude models in Antigravity CLI?

Yes. Paid Google AI Pro and Ultra plans include Claude Sonnet 5.5 and Claude Opus 5.5. Enterprise accounts can use them once an administrator turns them on.

### Can you use a Google CLI and Claude Code together?

Yes. They install separately and can work in the same repository. Because they all support MCP, you can connect the same external tools to each.

### Which is better for coding tasks?

It depends on your plan, your models, and your codebase. Antigravity CLI is the easiest to try, since it starts at $0. Claude Code is the direct route to Anthropic's models and tooling. Run the same few tasks in both and compare how much you had to correct.

## Start building

Add [Parallel MCP](https://parallel.ai/mcp) to whichever agent you choose, or [start building](https://docs.parallel.ai/home) with Parallel's Search API.
