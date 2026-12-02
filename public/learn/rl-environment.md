# RL environment

An RL environment is the setup a model acts in during reinforcement learning: the tasks it gets, the tools it can call, and the check that scores its result. This entry covers what goes into one for language models and agents, what makes an environment trustworthy, and how web search fits without leaking answers.

An RL environment is the setting a model interacts with during reinforcement learning: it presents a task, accepts the model's actions, returns observations from tools, and scores the outcome with a reward the training algorithm can optimize.

**An RL environment for an LLM agent**

```text
 ┌──────────────── environment ────────────────┐
 │                                             │
 │  task sampler ──▶ task + context            │
 │                       │                     │
 │                       ▼                     │
 │  tools ◀── action ── POLICY ── answer ──┐   │
 │  (sandbox,  ── obs ──▶                  │   │
 │   search,                               ▼   │
 │   browser)                       verifier   │
 │                                      │      │
 └──────────────────────────────────────┼──────┘
                                        ▼
                               reward ─▶ trainer
```

## What is an RL environment?

In classic reinforcement learning, an environment is a simulator such as a game or a robot arm, with states, actions, and rewards. For language models the idea is the same but the parts are different. The state is the conversation so far. The actions are generated text and tool calls. The observations are tool outputs: a compiler error, a test result, a page of search results. The episode ends when the model submits an answer, and a verifier or grader turns that answer into a reward. One pass through an episode is a rollout.

Labs and vendors now build environments as products: a set of tasks, a sandbox to run them in, tools, and a scoring function, packaged so a training run can sample thousands of episodes in parallel. Coding environments built from real repositories, browser environments built on copies of websites, and research environments with web search are the common types.

## Key characteristics

- **Verifiable outcomes.** The reward should come from a check that can't be argued with, such as a test suite or a resolved answer. See [RLVR](https://parallel.ai/learn/rlvr).
- **Realistic tools.** The closer the tools are to the ones the model will use in production, the more training reward predicts deployed quality.
- **Sealed answers.** Nothing in the environment should expose the solution: not git history, not hidden test files, not the live web. When it does, the policy learns to fetch answers instead of solving tasks. See [reward hacking](https://parallel.ai/learn/reward-hacking).
- **Reproducible.** The same task should give the same observations on every rollout, so changes in reward reflect the policy, not a changing world.
- **Fast and cheap to step.** A rollout batch waits for its slowest tool call, so tool latency directly sets GPU utilization.

## Example

A lab builds a research environment from forecasting questions that resolved during 2026. Each task carries the date it opened. The agent gets a web search tool and a page-read tool, both answered by a [point-in-time search](https://parallel.ai/learn/point-in-time-search) pinned to that date, so the environment shows the web as it stood while the question was open. The verifier compares the forecast with the outcome. Because the tools run on a dated snapshot rather than the live web, every rollout of the same task sees the same pages, and none of them report the result. Parallel's [Lookback](https://docs.parallel.ai/search/lookback) provides this kind of dated Search and Extract for RL environments.

## Related terms

- [RLVR](https://parallel.ai/learn/rlvr): reinforcement learning with rewards from a deterministic check.
- [Tool calling](https://parallel.ai/learn/tool-calling): how a model invokes the tools an environment exposes.
- [Look-ahead bias](https://parallel.ai/learn/look-ahead-bias): information from after the simulated date reaching the model.
- [Web search for reinforcement learning](https://parallel.ai/articles/web-search-for-reinforcement-learning): options for giving RL agents search.

## FAQ

**What is the difference between an RL environment and a benchmark?**

A benchmark scores a fixed model once. An RL environment produces a reward on every rollout so a training algorithm can change the model. Many environments are built from benchmark-style tasks, which is why a leak in one tends to show up in the other.

**What is a rollout?**

One episode in the environment: the model receives a task, takes actions and tool calls until it answers, and gets a reward. Training runs sample many rollouts per task.

**Can an RL environment use the live web?**

It can, but a live web tool lets the policy look up answers published after the task was written. A dated snapshot keeps real web results while hiding everything captured after the task's cutoff.

[**Start Building**](https://docs.parallel.ai/home)
