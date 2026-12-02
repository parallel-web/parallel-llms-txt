# Look-ahead bias

Look-ahead bias makes a backtest or evaluation look better than reality by letting it use information that wasn't available on the date being simulated. This entry covers how it shows up in finance and in AI agents, the less obvious ways it creeps in, an example, and how point-in-time data and point-in-time search prevent it.

Look-ahead bias is an error in a backtest or evaluation where the simulation uses information that would not have been available at the time being simulated, making a strategy, model, or agent appear more accurate than it would have been.

**Where look-ahead bias comes from**

```text
        allowed                │       look-ahead
  ─────────────────────────────┼──────────────────────▶ time
                               t0 (decision)
  filings as first released    │  restated figures
  prices up to t0              │  revised economic data
  news published before t0     │  edits to older articles
                               │  the outcome itself
```

## What is look-ahead bias?

The classic finance case is a trading backtest that uses data stamped with the period it describes rather than the date it was released. Quarterly earnings, for example, are reported weeks after the quarter ends, and are sometimes restated later. A backtest that trades on Q1 results on March 31 is using numbers no one had yet. Quant teams prevent this with point-in-time datasets, which keep each figure as it was known on each date.

AI agents add a newer source. An agent with web search can read today's web while pretending to be in the past, so a forecasting or research backtest picks up later coverage, later edits, and the outcome itself. The model's own training data is another: a model trained after the event may simply remember how it ended.

## Common sources

- **Release timing.** Using a figure before its publication date.
- **Revisions and restatements.** Using the corrected number instead of the first one released.
- **Survivorship.** Testing only on companies or assets that still exist.
- **Live web search.** Searching the current web from a simulated past date.
- **Date filters on search.** Keeping pages with an earlier publish date but reading their current, possibly edited, text. A [2026 ACL study](https://aclanthology.org/2026.acl-short.65/) found date-filtered results revealed the answer outright for 41% and 55% of forecasting questions on the two engines it tested.
- **Model knowledge.** A model whose training data postdates the event.

## Example

A team backtests an agent that predicts whether companies will beat earnings estimates. The agent's search tool reads the live web with a publication-date filter set to the day before each report. Several results are preview articles from before the report that were later updated with the actual numbers. The backtest beats the analyst consensus by a wide margin. Rerun with a [point-in-time search](https://parallel.ai/learn/point-in-time-search) that answers from copies of pages captured before the cutoff, the same agent lands close to the consensus. The difference was look-ahead bias. Parallel's [Lookback](https://docs.parallel.ai/search/lookback) is one way to hold an agent's search and page reads to a cutoff.

## Related terms

- [Point-in-time search](https://parallel.ai/learn/point-in-time-search): search answered from the index as it stood at a past moment.
- [AI agents in finance](https://parallel.ai/learn/ai-agents-in-finance): where agent backtests are most common.
- [Reward hacking](https://parallel.ai/learn/reward-hacking): the training-time counterpart, where a model finds the answer instead of deriving it.
- [How to backtest AI agents without look-ahead bias](https://parallel.ai/articles/backtest-ai-agents-without-look-ahead-bias): a step-by-step setup.

## FAQ

**Is look-ahead bias the same as data leakage?**

It is a kind of data leakage. Data leakage covers any information reaching a model that it shouldn't have. Look-ahead bias is the time-based case, where the leaked information comes from after the simulated date.

**How do you avoid look-ahead bias in a backtest?**

Use point-in-time data for every input, including search, timestamp each decision, and only allow information released before that timestamp. For AI agents, also choose test periods after the model's training cutoff.

**What is the difference between look-ahead bias and hindsight bias?**

Hindsight bias is a human tendency to believe an outcome was predictable after it happened. Look-ahead bias is a technical flaw in a test, where future data is used by mistake.

[**Start Building**](https://docs.parallel.ai/home)
