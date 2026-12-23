# Proactive agent

A proactive agent is what turns a personal assistant from something you have to remember to ask into something that taps you on the shoulder when a fare drops or a meeting moves. This entry covers where the term ambient agent came from, heartbeat polling versus event-driven monitors, the design trade-offs around alerts and cost, and a price-drop monitor in code.

A proactive agent is an AI agent that acts or sends a message without waiting for a prompt, because a schedule came due or something in the world changed. The same idea is often called an ambient agent: it runs in the background and speaks up only when there is something worth the user's attention.

**Two ways a proactive agent gets triggered**

```text
  HEARTBEAT (poll)               EVENT-DRIVEN (push)

  ┌────────────────┐             ┌────────────────────┐
  │ timer, e.g.    │             │ web monitor checks │
  │ every 30 min   │             │ daily on its own   │
  └───────┬────────┘             └─────────┬──────────┘
          ▼                                │ material
  ┌────────────────┐                       │ change only
  │ agent wakes,   │                       ▼
  │ checks inbox,  │             ┌────────────────────┐
  │ calendar, web  │             │ webhook to agent   │
  └───┬────────┬───┘             └─────────┬──────────┘
      ▼        ▼                           ▼
   nothing   notify              ┌────────────────────┐
   new:      user                │ agent decides,     │
   quiet                         │ notifies user      │
                                 └────────────────────┘
```

## What is a proactive agent?

Most agents are reactive. They start when a person sends a message and stop when they reply. A proactive agent has a second way to start: a trigger that fires while the person is busy with something else. A flight price drops, a restock appears, a meeting moves, a bill arrives, and the agent notices and does something about it.

LangChain's Harrison Chase put a name on this in [Introducing ambient agents](https://blog.langchain.com/introducing-ambient-agents) (January 14, 2025): "Ambient agents listen to an event stream and act on it accordingly, potentially acting on multiple events at a time." The same post stresses that ambient agents aren't necessarily fully autonomous, and describes three human-in-the-loop patterns for them: notify, question, and review.

Consumer products now market this directly. Poke calls itself "proactive, private, personal, and right in your texts." OpenAI describes [dots](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/) as personal assistants that "find ways to help before you ask." Meta's [design notes for Muse](https://introducing.muse.ai/) say it works on a schedule and in response to relevant events, and notifies the user only when something is meaningfully new or needs input.

## How it works

There are two trigger patterns, and many agents use both.

**Heartbeats (polling).** The agent wakes on a timer and checks a short list of things. In OpenClaw, the [heartbeat](https://docs.openclaw.ai/automation/index) is a periodic agent turn, every 30 minutes by default, that batches routine checks such as inbox and calendar in one turn; exact-time jobs like "brief me at 8 a.m." go to cron instead. Heartbeats are simple and context-aware, but every tick costs a model turn whether or not anything changed.

**Event-driven (push).** Something outside the agent watches the world and calls the agent only when there's news. For web changes, that's a monitor: you describe what to watch in plain language, it checks on its own schedule, and it sends a webhook when it detects a material change. The agent sleeps between events, so a quiet week costs only the checks.

|  | Heartbeat | Event-driven monitor |
| --- | --- | --- |
| Who checks | The agent, every tick | A separate service |
| Model cost | One turn per tick | Only when an event arrives |
| Best for | Inbox, calendar, to-dos | Prices, restocks, news, web pages |
| Risk | Token spend on quiet ticks | Missing changes the query doesn't cover |

## Design concerns

- **Alert precision.** False alarms teach people to ignore the agent. Fire on material changes only, and include enough context in the message that the user can act without asking a follow-up.
- **Cost per check.** Multiply checks by users. A daily check is about 30 a month per watch; an hourly one is about 720.
- **Quiet hours.** A fare drop at 3 a.m. can wait until morning unless the user said otherwise. Store time zones and delivery windows with the user's preferences.
- **Consent.** Let users see, pause, and delete what the agent is watching, and ask before acting on a trigger that spends money. Regulators are writing this down: the UK FCA's [good-practice page on personal AI agents](https://www.fca.org.uk/publications/good-and-poor-practice/personal-ai-agents) describes explicit, easily revocable consent and clear ways to stop an agent.

## Example

A user asks their [personal AI agent](https://parallel.ai/learn/personal-ai-agent) to tell them if a Nintendo Switch 2 goes below $450. The agent creates a Parallel [Monitor](https://parallel.ai/products/monitor) with an `event_stream` type, a daily frequency, and a webhook pointing at its own backend, and stores the user ID in `metadata` so the event can be routed back:

### Create a price-drop monitor, then cancel it

```python
from parallel import Parallel

client = Parallel()  # reads PARALLEL_API_KEY

monitor = client.monitor.create(
    type="event_stream",
    frequency="1d",
    processor="lite",
    settings={"query": "Price drops below $450 for a new Nintendo Switch 2 "
                       "at major US retailers"},
    webhook={"url": "https://example.com/hooks/parallel",
             "event_types": ["monitor.event.detected"]},
    metadata={"user_id": "u_123", "item": "switch-2"},
)
print(monitor.monitor_id, monitor.status, monitor.frequency)

# When the user no longer wants alerts:
client.monitor.cancel(monitor.monitor_id)
```

When we ran this on December 10, 2026, the create call returned an `active` monitor with a `1d` frequency, and the cancel call moved it to `cancelled`. A live monitor runs once at creation and then on its schedule, and it posts `monitor.event.detected` to the webhook only when it finds something new. The agent then checks the price itself and texts the user a link.

As of December 2026, Monitor costs $3 per 1,000 checks on `lite` and $10 per 1,000 on `base`, so one daily watch is about 30 checks, or roughly $0.09 a month on `lite`. For more setups, see [price drop alerts in ChatGPT](https://parallel.ai/articles/price-drop-alerts-in-chatgpt) and [web monitoring for AI agents](https://parallel.ai/articles/web-monitoring-software-how-to-set-up-real-time-monitoring-for-ai-agents).

## Related terms

- [Personal AI agent](https://parallel.ai/learn/personal-ai-agent): an agent that acts for one person across daily life.
- [AI agent](https://parallel.ai/learn/ai-agent): the general pattern of a model calling tools in a loop.
- [Agentic workflow](https://parallel.ai/learn/agentic-workflow): multi-step processes that agents run.
- [Agentic commerce](https://parallel.ai/learn/agentic-commerce): agents that research and buy for a person.

## FAQ

**What is the difference between a proactive agent and an ambient agent?**

They describe the same behavior from different angles. "Proactive" stresses that the agent starts on its own; "ambient," the term LangChain introduced in January 2025, stresses that it runs in the background on an event stream.

**What is an agent heartbeat?**

A recurring wake-up where the agent checks a short list of things and decides whether anything needs attention. OpenClaw's default heartbeat interval is 30 minutes.

**Should I poll or use webhooks?**

Use a heartbeat for things the agent already has access to and checks cheaply, like an inbox. Use event-driven monitors for changes on the open web, where most checks find nothing and you only want to pay a model turn when something happened.

**How do I stop a proactive agent from spamming users?**

Trigger on material changes, batch low-priority updates into a digest, respect quiet hours, and let users mute or cancel any watch.

[**Start Building**](https://docs.parallel.ai/home)
