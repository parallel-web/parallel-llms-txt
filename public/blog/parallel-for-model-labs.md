# Introducing Parallel for Model Labs

Links: [Docs](https://docs.parallel.ai/search/lookback), [Contact us](https://contact.parallel.ai/)

## Summary

One web stack for Model Labs from Training to Production. Turn the Web into a training environment for RL with verifiable rewards.

Today we're launching [**Parallel for Model Labs**](https://parallel.ai/solutions/model-labs), a single web stack for teams to use from training to production. During post-training, [Parallel Lookback](https://docs.parallel.ai/search/lookback) lets models call Search and Extract against a dated web snapshot, turning the web into a verifiable RL environment. At inference time, it calls the same web search and extract APIs, built on top of the Parallel web index. Parallel’s web index is the largest, freshest web index, built from the ground up for agents, with over 200 billion web pages, across more than 10 languages, and more than 15 verticals. Model builders get unified infrastructure capacity support for both bursty RL training runs, and steady state production traffic.

[Contact our team](https://contact.parallel.ai/) to get access to Parallel for Model Labs today.

## Parallel Lookback keeps web search on during post-training without leaking post-cutoff answers

During post-training, model builders usually turn off web search or risk reward hacking by agents looking up published answers on the web. In [Cursor’s SWE-bench Pro audit](https://cursor.com/blog/reward-hacking-coding-benchmarks), Opus 4.8 Max retrieved an existing fix in 63% of its successful runs. An [ACL 2026 study](https://aclanthology.org/2026.acl-short.65/) found that date filters on traditional search engines still served pages updated after the cutoff, revealing the answer for 41% and 55% of forecasting questions. But, turning search off during post-training means models are not able to use a tool they’ll rely on, in production. With Lookback model labs can keep web search on, and train against verifiable rewards at scale. Every Search and Extract call returns the newest version of each page captured at or before the chosen cutoff date. The model can research a question using the evidence available while it was still open, and the lab can grade its answer against what actually happened.

![Diagram of one RL training step: a resolved question goes to the policy model, which searches Parallel Lookback as of the question's open date; a verifier scores the forecast against the live web, and the reward updates the policy.](https://cdn.sanity.io/images/5hzduz3y/production/78eb98cf2c4e35dc26de4c13e343c6a0321ca674-2048x1280.png)

## What you can build with Parallel for Model Labs

### Post-training a model or coding agent

Give a coding agent an old bug to fix during a training run, and the agent could search the web and pull the answer straight from a later GitHub issue, Stack Overflow thread, or changelog. With Lookback, the lab sets the cutoff to just before the fix was committed, so the agent sees only the docs, issues and examples that existed at that snapshot of time, mirroring production workloads. The lab runs the agent's patch against the original test suite and uses the pass or fail result as the verifiable RL reward.

### Backtesting an Investment Thesis

A hedge fund can use Parallel to give its investment agent timestamped data for backtesting a thesis. The agent replays a past earnings forecast, adds reports as they arrive, and tests how the call shifts under different assumptions, such as insiders selling shares on weak results versus personal liquidity needs. Teams can see how the agent updates on new evidence without exposing it to later facts.

### Forecasting Agents

A lab can train a forecasting agent on binary world events by restricting research to sources captured before each event's deadline. For example, a model estimates the odds of a geopolitical move or policy shift by a target date from evidence available up to that point, then gets scored against the actual outcome.

## Challenges of giving models web search during training

1. **Leaked answers earn rewards:** A page published before your date cutoff can get updated later with the answer. If you only filter search by a publication date, the model still pulls that later edit, leading to reward hacking. Lookback helps the model have access to the search tool during training, without risk of leakage and reward hacking.
2. **Slow search limits GPU utilization:** During RL rollouts, GPU utilization is affected by the slowest tool call the model makes. Slow web search means the GPU has to sit idle waiting for search results, while other tool calls have completed. Parallel's sub-second web search and reserved capacity support bursty RL workloads, so GPU utilization can stay high.
3. **Training environments are different from production environments: **Many labs cut off web access during training entirely because of leakage concerns. The trained model then never learns the search behavior it will use at inference time, so training performance doesn't mirror production. With one stack across training and production, your model trains on the exact Parallel Search and Extract APIs, result format, and web index it runs on, in production.
4. **Search costs add up at RL scale:** A single rollout can make dozens of searches, and a training run can make millions. Lookback is priced for RL scale at $1 per 1,000 requests, up to 75% lower cost than other providers, so labs can keep search on across full training runs.

## How Parallel Lookback works

Lookback applies an as_of date to both our Search and Extract APIs. Search returns ranked URLs and excerpts from the historical snapshot. When the model follows Search with Extract, the API reads the version of the page available by that same cutoff. Lookback returns the latest copy captured before the cutoff and never fetches the live page, so nothing after the cutoff can reach the model.

![Diagram of one article captured five times: a date filter reads today's page and leaks the answer, while Parallel Lookback returns the newest version captured on or before the cutoff.](https://cdn.sanity.io/images/5hzduz3y/production/4e7034c2aacf1ae59bc7434af0ba0e6bbf11c3ef-2048x1280.png)

## Parallel Lookback has over 98% historical coverage across domains, with 0% leakage

Parallel’s web index is the largest, freshest web index, built from the ground up for AI, spanning 200B+ pages across domains like coding, STEM, financial markets, geopolitics, sciences, and knowledge work, and over 10 languages.

During RL runs, leakage can reward a model for finding an answer online that was published after the cutoff date. On the other hand, gaps in historical coverage can penalize it for missing evidence it had no way to retrieve.

We built an internal benchmark to test Lookback’s historical coverage to answer a question, while keeping later information out of the results. We modeled the questions on training and evaluation workflows across eight verticals, and ran 22,455 searches, each with a cutoff date.

We checked all 10 results from each search and found zero confirmed leaks across 224,550 results. An automated judge checked every result for content published after the cutoff, and we manually reviewed every result it flagged and found no confirmed leaks. On this benchmark, the upper bound on post-cutoff leakage is below 0.02%.

For each question, we also measured coverage i.e. whether the results returned as of the cutoff contained the evidence needed to answer it. Lookback returned evidence for up to 98% of questions, with coverage of 95% or higher in Coding (98%), Science (96%), Finance and markets (95%), Policy, law and regulation (97%), Tech and AI (98%), and Sports and entertainment (95%).

| Vertical | Usable-answer rate |
| --- | --- |
| Finance and markets | 95% |
| Coding and software | 98% |
| Science | 96% |
| Geopolitics and elections | 94% |
| Policy, law and regulation | 97% |
| Tech and AI | 98% |
| Sports and entertainment | 95% |

## Get started with Parallel for Model Labs

If you're post-training a model, building a prediction agent, or backtesting an investment strategy, start with [Parallel Lookback](https://docs.parallel.ai/search/lookback). We’ll help you check coverage, and plan infrastructure capacity for your workloads.

[Talk to the Parallel team to get started](https://contact.parallel.ai/)
