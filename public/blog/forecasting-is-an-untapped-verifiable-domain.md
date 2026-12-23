# Forecasting is an untapped verifiable domain

Animated globe showing forecasting research sheets and orange evidence relay nodes.

## TL;DR

Forecasting is a natural fit for reinforcement learning because real-world outcomes let us score a model’s predictions. We post-trained GLM-5.3-Flash to forecast engagement on X product launch posts using Parallel Lookback. The model could search the web as it stood one minute before each post went live, and actual engagement gave us a verifiable reward. The model learned a unique research strategy that outperformed both Opus 5.5 and GPT-6.2 Sol on held-out posts, searching nearly 3.5 times as often as the base model on launch company information and account history.

## Introduction

**Every decision is a forecast:** whether this stock ticker will go up or down, which experiment has the highest likelihood of succeeding, whether a book will become a bestseller. The skill required to sift through disparate data sources, assess uncertainty, and make a final calibrated prediction has historically been restricted to tabular machine learning models or human “superforecasters”. These superforecasters historically had advantages in domains where structured data feeds either didn't capture the full story, or semantic and unstructured data offered unique insights. Our work building the Parallel Lookback index has led us to believe LLMs are now poised to completely revolutionize the field of forecasting. The same recipe that has allowed LLMs to become superhuman at math and coding also exists in forecasting: virtually unlimited training environments and completely verifiable rewards.

We foresee forecasting becoming one of the largest verifiable domains for post-training, with compute budgets possibly rivaling the current expenditures on math and coding. Models have improved rapidly in these domains through reinforcement learning largely because tasks can be generated cheaply at scale, reward signals tend to be less noisy, and improvements tend to generalize better at inference time.

We see three reasons forecasting is ready for post-training at scale.

1. LLMs can now sustain long-horizon, multi-hop tasks.
2. Historical web indexes now exist as gyms for forecasting agents to research and backtest their predictions on virtually any historical event. With Parallel Lookback, an agent can research a past event using only the web as it existed on the forecast date. Any event with sufficient coverage and a documented outcome can become a backtest.
3. The potential financial upside of well-calibrated forecasting agents that can outperform human forecasters is enormous.

Pro forecaster Ben Shindel explains why web search is important for forecasting:

> “Most forecasting questions are search problems. There are two kinds of gains on a question: gains from more research, and gains from better judgment. There’s a reward to thinking harder and smarter about what you already know, but also a reward to uncovering deeper information to support your forecast. The hard part is knowing where to look and which searches to run, and then to separate the signal from the noise in the thousands of pages they turn up. Parallel Lookback lets us train and test that skill honestly, by putting the model in the past with only the information it would have had at a point in time.”
>
> — Ben Shindel, pro forecaster

Leon Nacht, CTO of early Parallel Lookback customer Foundation Labs, describes what it means to train a forecasting model at scale:

> “We tested Parallel Lookback against other search providers, and against free Common Crawl search as a control. Lookback gave our forecasting models the best accuracy at a fraction of the cost. For a forecasting lab that's the whole equation: better evidence per question, at a price that lets us run it across millions of training rollouts. Lookback lets us search the web as it existed on any day without leaking the future, so we can train and backtest with confidence.”
>
> — Leon Nacht, CTO, Foundation Labs

## What we found

To test our theory, we asked: _given a product-launch post on X, can a model predict how much engagement it will get?_ Beyond learning from an account's past numbers, we wanted to know whether RL could improve a model's ability to research the context behind a launch, model potential outcomes, and discern between potentially viral and non-viral posts. We also saw this as a unique opportunity to imagine what new and creative forecasting skills could emerge with a historical search index.

We post-trained GLM-5.3-Flash, a 320B-parameter mixture-of-experts model, to forecast each launch's views, likes and replies. We let the forecasting agent search the web using Parallel's Lookback historical search index at the time of the post in order to learn about the product, investigate the company's X account, and learn about the broader ecosystem around the launch. After post-training, we saw a stark behavioral shift that correlated with improved metrics across the model's calibration, discriminatory ability, and ranking of X posts, surpassing both Opus 5.5 and GPT-6.2 Sol. We specifically found that the model stopped leaning on the account summary we gave it and started anchoring on comparable launches from competitors, scraping X timelines through third-party mirror sites to get the numbers, and reasoning about how X's algorithm amplifies a launch.

## Experimental setup: post-training an X launch forecasting model

The task: given a product-launch post on X, predict how much engagement it will get. Prior work has shown that outcome-based RL improves LLM forecasting[[1]](#citation-1)[[2]](#citation-2)[[3]](#citation-3), including with agentic search inside the training loop[[4]](#citation-4). We post-trained GLM-5.3-Flash, a 320B-parameter mixture-of-experts model, to forecast each launch's views, likes and replies.

### Forecast format

For each metric the model assigns a probability to each of five bands:

| Metric | Bands |
| --- | --- |
| Views | <1k / 1k–10k / 10k–100k / 100k–1M / ≥1M |
| Likes | <10 / 10–100 / 100–1k / 1k–5k / ≥5k |
| Replies | <5 / 5–20 / 20–100 / 100–300 / ≥300 |

### Inputs and tools

For each launch the model receives:

- the post's text, its posting time, and how many videos are attached;
- a summary of the account's last 10 posts: median, mean and max views, likes and replies; engagement rates; how often it breaks 10k or 100k views; its recent trend and posting rhythm. Account history is the dominant feature in social-media popularity prediction[[5]](#citation-5);
- the two most recent posts in full;
- the band definitions for views, likes and replies.

We leave out follower counts on purpose. They were recorded after the launch, so they would leak the outcome.

The model gets up to 12 turns and 24 tool calls across three tools:

- `lookback_search(query)`: web search over Parallel's Lookback index, pinned to one minute before the post went live, so it returns only pages that existed by then.
- `extract(url)`: reads a single page as it was stored at that same cutoff.
- `submit_forecast(...)`: band probabilities for each metric, plus a two- to three-sentence rationale. This ends the episode.

The post itself, and every reaction to it, doesn't exist yet in that index. The model can research everything the poster's audience could have known that morning (the company, its funding, earlier launches and how they did, the competitive landscape) but it can never look up the answer. This matters because leakage is the central failure mode of forecasting backtests: prior work found it pervasive in generated forecasting questions[[2]](#citation-2) and hard to eliminate even with layered filters[[6]](#citation-6), which is why date-restricted retrieval has become standard[[7]](#citation-7).

### Evaluation: how we measure a forecast

A proper score separates into a calibration term and a discrimination term[[12]](#citation-12). Each forecast assigns a probability distribution across five discrete outcome bands, evaluated through two lenses:

#### Calibration and scoring

1. **Band accuracy.** How often is the model's top pick right? We take the band it gives the highest probability and count how often the post landed there. Always guessing the most common band scores 36%.
2. **Ranked probability score (RPS).** Measures forecast accuracy across all cutoff thresholds. For each boundary between bands, we square the difference between the model's cumulative probability and the actual outcome (0 or 1), then average across all boundaries. A score of zero indicates a perfect forecast.
3. **Expected calibration error (ECE).** Do the model's probabilities match how often things happen? We group its forecasts by the probability they gave a post of clearing a band boundary, compare each group's average probability with the share of posts that cleared it, and average the gaps. Zero is perfect.

We also report every score after base-rate recalibration, which asks whether a model would score better if it knew how common viral launches are in this dataset. We multiply each band's probability by how often that band occurs in the training set divided by how often the model predicts it, rescale to sum to 1, and score again.

#### Ranking

1. **Multi-band AUC.** The probability that the model ranks a post that cleared a band boundary above one that did not. We compute it at each of the four band boundaries for views, likes and replies, and average the twelve values. 0.5 is chance and 1.0 is perfect.
2. **C-index.** Pick any two posts that landed in different bands. How often does the model rank the higher one higher? We rank by expected band, which is each band's number weighted by its probability.

### Data, training and reward

The dataset is 920 product-launch posts published on X between July 2 and November 24, 2026. We sampled on the outcome: each viral launch (≥120k views and ≥10× the account's median) is paired with a non-viral launch from an account of similar size, so about 42% of the posts are viral. We split by time and by account: 636 posts for training (Jul 2 – Oct 13), 140 for validation (Oct 13 – Nov 4) and 144 for test (Nov 4 – Nov 24), with no account in more than one split. Training setup details are provided in the [appendix](#appendix-training-details).

We structured the reward in three progressive stages so the agent could build up capabilities sequentially:

1. **Calibration (steps 0–24):** We started with a standard ranked probability score (RPS) reward, a proper scoring rule[[8]](#citation-8), to penalize confident miscalibrations. This quickly taught the model to express honest uncertainty and stop under-forecasting potential breakouts within the first five steps.
2. **Breakout discrimination (steps 25–34):** To prevent uniform hedging, we introduced a cross-post ranking reward, in the spirit of tournament and ranking rewards used elsewhere in RL[[9]](#citation-9)[[10]](#citation-10). Comparing forecasts against a bank of ~2,000 recent posts rewarded the model whenever it correctly ranked viral launches above baseline ones (weighted at 0.2).
3. **Full multi-band ordering (steps 35–50):** Finally, we scaled the ranking reward across all four band cut-offs (weight 0.32), training the model to maintain precise relative ordering across every level of engagement.

## Results

After 50 training steps, our post-trained model matched or exceeded Opus 5.5 and GPT-6.2 Sol on every measure of calibration and ranking. It got there by developing a research strategy quite different from both frontier models: it searches more, reads the account's past posts on X directly instead of reasoning from follower count, and looks for comparable launches by other accounts.

| Metric | Untrained | Post-trained | Opus 5.5 | GPT-6.2 Sol | XGBoost |
| --- | --- | --- | --- | --- | --- |
| Band accuracy ↑ | 0.390 (0.440) | **0.498 (0.547)** | 0.433 (0.535) | 0.434 (0.521) | 0.456 |
| RPS ↓ | 0.158 (0.127) | **0.109 (0.103)** | 0.136 (0.104) | 0.144 (0.109) | 0.119 |
| ECE ↓ | 0.145 (0.060) | 0.064 (0.040) | 0.141 (0.067) | 0.152 (0.069) | **0.032** |
| Multi-band AUC ↑ | 0.784 (0.769) | **0.867** (0.869) | 0.865 **(0.870)** | 0.854 (0.861) | 0.770 |
| C-index ↑ | 0.720 (0.731) | **0.820 (0.821)** | 0.785 (0.801) | 0.772 (0.790) | 0.724 |

Table 1. Test set: 144 held-out launches, two forecasts per post. Scores are as submitted, with scores after base-rate recalibration in parentheses. XGBoost is not recalibrated, so its scores stay the same. Source: Parallel, Held-out X launches

### Calibration and scoring

Even after recalibration, our post-trained GLM-5.3-Flash matches or slightly edges out Opus 5.5 and GPT-6.2 Sol on measures of calibration. RL pushes the model to hinge its forecast on signals beyond the dataset's mix or simple numerical heuristics.

From step 0 to step 50 on validation posts, band accuracy rises from 0.426 to 0.502 (XGBoost 0.469), RPS falls from 0.156 to 0.108 (XGBoost 0.118) and ECE falls from 0.155 to 0.062 (XGBoost 0.034).

Figure 1. Band accuracy, RPS and ECE over 50 training steps. Validation is the 140 held-out posts, scored every five steps. Training is each step's own batch, averaged over the last five steps. The dotted line is XGBoost on the validation posts. Source: Parallel, Held-out X launches

Our held-out dataset deliberately over-samples viral posts (roughly 40%, far exceeding baseline X distributions). In order to obtain a fair baseline, we fit a simple XGBoost model directly on this mix, calibrating it to the target prevalence and allowing it to fit over key numerical indicators like an account's historical median views. Standard frontier models, by contrast, maintain a substantially lower prior on breakout events, in line with the hedging documented for frontier-model forecasters[[11]](#citation-11). Across 58 viral launches, they rarely assigned peak probability to the actual outcome band (achieving only 6% band accuracy on breakouts versus 68% on typical posts), degrading their overall score on key edge cases. For this reason, we evaluate calibration against both XGBoost and base-rate recalibrated versions of every model in order to account for the opportunity our model has during RL to learn the base rate across virality bands.

### Ranking

Ranking is the real intellectual crux of forecasting. By step 50, our post-trained model surpasses both Opus 5.5 and GPT-6.2 Sol on C-index (an advantage that holds even after base-rate recalibration), and matches frontier performance on multi-band AUC. It did not start there: untrained GLM-5.3-Flash sits near XGBoost on every ordering metric, and optimizing RPS alone during Stage 1 left ranking essentially flat through step 24, consistent with prior reports that proper-score rewards mostly buy calibration[[8]](#citation-8)[[13]](#citation-13). Discrimination moved only once we placed the ranking targets directly in the reward function: turning on the breakout ranking reward at step 25 started a steady climb in C-index, and expanding that reward across all four cut-offs (multi-band AUC) at step 35 pushed full-spectrum ordering higher still.

From step 0 to step 50 on validation posts, multi-band AUC rises from 0.824 to 0.867 (Opus 5.5 0.881, GPT-6.2 Sol 0.886) and C-index rises from 0.771 to 0.830 (Opus 5.5 0.815, GPT-6.2 Sol 0.814).

Figure 2. Ranking metrics over the same 50 steps, on the same validation and training posts. Dotted lines are Opus 5.5 and GPT-6.2 Sol on the validation posts. Source: Parallel, Held-out X launches

The mechanism is straightforward: optimizing the exact metric you care about directly as the RL reward lets the policy reliably hill-climb the corresponding validation objective, whereas relying on a calibration proxy does not. It also shows where ranking skill comes from. On average, non-semantic models like XGBoost fall well behind on full ordering because their features offer little discriminatory signal on posts with similar account histories, while uncalibrated Opus 5.5 and GPT-6.2 Sol show genuinely strong discrimination. It's this fine-grained judgment and feature selection that separates superforecasters, whether human or AI, from simple numerical models. As Ben Shindel said, “_The hard part is knowing where to look and which searches to run, and then to separate the signal from the noise in the thousands of pages they turn up._” It's within these thousands of pages that discriminatory signal resides, which is why the advent of LLMs for forecasting is so exciting.

## What the model learned to research

The coolest part is _how_ RL earned those gains. Especially after step 35, the model effectively became a paranoid doomscroller, compulsively reading posts from competitors and the account's history (average phrase usage per rollout, step 0 → step 50):

| Phrase | Step 0 | Step 50 |
| --- | --- | --- |
| “I already have enough information…” | 0.51 | 0.04 |
| “Let me verify…” | 0.11 | 3.79 |
| “previous / past / earlier launches” | 0.15 | 1.26 |
| “how their earlier post performed / did” | 0.02 | 0.92 |

From step 0 to step 50 on validation posts, searches per forecast rise from 3.3 to 11.5, page reads from 0.1 to 4.1 and tokens generated from 1,304 to 4,663.

Figure 3. How much the model researches before each forecast, over 50 training steps. Searches, page reads and tokens generated all climb after step 35. Source: Parallel, Held-out X launches

This is the opposite of what prior work reports, where RL-trained forecasting and search agents learned to search less[[4]](#citation-4)[[14]](#citation-14). Along the way, it diverged sharply from both frontier baselines. Opus 5.5 barely searches and anchors mostly on the account's usual numbers plus a generic launch bump. GPT-6.2 Sol searches broadly from the outside, evaluating product quality alongside Hacker News, Product Hunt, funding, and press buzz. Post-trained GLM-5.3-Flash largely drops funding, outside buzz, and follower counts, and digs straight into X itself, targeting x.com directly and pulling historical engagement through third-party X mirror sites (which we audited to confirm zero leakage of the launch post).

Share of forecasts, untrained (step 0) to post-trained (step 50). Sites: x.com 8% to 90%, X mirror sites 2% to 74%, company site 9% to 31%, news and press 12% to 6%. Searches: this account's earlier posts 57% to 99%, funding and press 30% to 12%. Evidence cited: the account's earlier launches 49% to 73%, follower count or audience 45% to 11%, funding and backers 29% to 3%.

Figure 4. How the model's research changed between the untrained model (step 0) and the post-trained model (step 50), on the validation posts. Rows are sorted by the size of the change. Source: Parallel, Held-out X launches

Inside X, RL taught the model several concrete research strategies it rarely used before training:

- **Cross-comparing against competitor and category launches:** Rather than treating an account's usual engagement as a ceiling, the model checks the company site and product category, then hunts down how similar vertical launches by competitors performed (for instance, benchmarking a new analytics or robotics launch against recent breakouts in that exact genre). Retrieving similar past posts with their outcomes is a known lever in popularity prediction[[15]](#citation-15).
- **Pulling the account's own past launches:** Instead of leaning on the summary statistics handed to it in the prompt, it looks up specific earlier announcements from the same account to see how the impressions on a specific account vary with post topic and tone.
- **Decoding raw data and snapshot timing:** When third-party mirror sites return unlabeled rows of engagement numbers, the trained model cross-checks them against known counts in the prompt to work out which column is replies, reposts, and likes. It even learned to check when a cached page was captured and adjusted stale launch-day view counts upward for later accumulation.
- **Modeling X's engagement dynamics non-linearly:** Rather than multiplying a flat like-rate by projected views, it reasons that algorithmic pushes reach colder audiences, so like-to-view ratios decline sharply as views climb, while also weighing posting time and quote-post amplification.

With that raw X data, the model focuses on three direct signals: how the account's own earlier launches performed, how comparable competitor launches in the same category performed, and how likes and replies scale non-linearly with views.

## Live testing

Finally, in order to measure how our post-trained model generalizes to live inference with real-time search, we evaluated our post-trained model against Opus 5.5 and GPT-6.2 Sol on December 8th on 42 product launches posted that day. We ran the forecasts the same evening, before the outcomes had settled. Each model received the same inputs and tools as in training: the post text, the account's recent history, and search restricted to one minute before the post went live. Every model forecast each post twice, and we scored the forecasts against the view, like, and reply counts roughly 30 hours after posting.

| Model | Band accuracy ↑ | RPS ↓ | C-index ↑ |
| --- | --- | --- | --- |
| Post-trained GLM-5.3-Flash | **0.532** | **0.090** | 0.769 |
| Opus 5.5 | 0.452 | 0.102 | **0.790** |
| GPT-6.2 Sol | 0.492 | 0.103 | 0.783 |
| Untrained GLM-5.3-Flash | 0.429 | 0.117 | 0.716 |

Table 2. Live evaluation on 42 launches posted December 8, two forecasts per post, scored about 30 hours after posting. Source: Parallel, Held-out X launches

The gains from post-training carry over to live posts. The post-trained model improves on the untrained model across all three metrics, and it has the best band accuracy and RPS of the four. Opus and Sol order the launches slightly better on C-index. With only 42 posts, the differences between our model and the two frontier models are within noise in both directions, so we read this as the post-trained model performing on par with Opus and Sol on live launches.

Actual views and the views band each model forecast. @magnific (https://x.com/magnific/status/2122796270796636163): 672,307 views; post-trained 100k–1M, untrained 10k–100k, Opus 5.5 10k–100k, GPT-6.2 Sol 10k–100k. @vercel_dev (https://x.com/vercel_dev/status/2120583758244151327): 7,397 views; post-trained 10k–100k, the other three 1k–10k. @4n1rudh4 (https://x.com/4n1rudh4/status/2120183671923912774): 512,473 views; post-trained 100k–1M, untrained 1k–10k, Opus 5.5 10k–100k, GPT-6.2 Sol 1k–10k. @openaidevs (https://x.com/openaidevs/status/2122824859491205152): 68,447 views; post-trained 100k–1M, untrained 10k–100k, Opus 5.5 10k–100k, GPT-6.2 Sol 100k–1M. @ttrimoreau (https://x.com/ttrimoreau/status/2122730570228678992): 64,556 views; post-trained 10k–100k, the other three 1k–10k.

Figure 5. Five launches from the 144-post test set: three where post-training fixed the views forecast and two where it broke it. A model's band is its most likely views band across two forecasts. Source: Parallel, Held-out X launches

## Discussion

The prospect of general-purpose forecasting agents is incredibly exciting. Beyond the immediate applicability in domains like trading, logistics, and politics, it's mind-boggling to imagine the possible training environments that can be constructed with a Lookback search index. Think, _Claude, will this X launch go viral?_ That could be post-trained now with full verifiability in the same way math and coding are.

Beyond training specialized models for a single narrow domain like we did, we foresee generalized forecasting models increasingly demanding a wide breadth of training domains, proprietary and siloed data feeds, and potentially enormous compute budgets[[16]](#citation-16)[[17]](#citation-17). It's hard to overstate how invaluable Parallel's Lookback search index is for the creation of these environments: practically any resolved event with enough of a web footprint is an eligible verifiable training target, and now forecasting models that have historically been cornered into restrictive time series feeds have unlocked the entire internet as a backtesting feature set or training target. If you are a part of a lab or even a hobbyist exploring post-training general-purpose forecasting models, please get in touch with us.

## Appendix: training details

We fit a rank-32 LoRA adapter to GLM-5.3-Flash on Tinker (learning rate 1e-4, sampling temperature 1.0, no KL penalty). Each step runs about 256 full research-and-forecast rollouts: 16 posts × 16 attempts for the first 25 steps, then 8 posts × 32. Advantages are group-relative, as in GRPO[[18]](#citation-18): each attempt is credited with its reward minus the average reward across attempts on the same post, so the model learns from what separated its better attempts from its worse ones on the same launch, not from which launches were easy to call. We do not divide by the group's standard deviation, which has been found to push forecasters toward overconfidence[[1]](#citation-1)[[3]](#citation-3). The full run took 50 steps, about 12,800 rollouts, with the validation set scored every five steps, and cost roughly $2,300 in Tinker compute.

## References

[1] Turtel et al., "Outcome-based Reinforcement Learning to Predict the Future," 2025. <https://arxiv.org/abs/2505.17989>

[2] Chandak, Goel, Prabhu et al., "Scaling Open-Ended Reasoning to Predict the Future," 2025. <https://arxiv.org/abs/2512.25070>

[3] Ye, Zhang, Liu et al., "AlphaBet: Reinforcement Learning for LLM Event Forecasting Agents," 2026. <https://arxiv.org/abs/2610.22684>

[4] Afifi, Kiulian, Polishko et al., "Do Your Own Research: Learning to Forecast by Learning to Search," 2026. <https://arxiv.org/abs/2610.01955>

[5] Ye, Zhang, Wu et al., "MVP: Winning Solution to SMP Challenge 2025 Video Track," 2025. <https://arxiv.org/abs/2507.00950>

[6] Murphy, "Agentic Forecasting with Structured Linguistic Beliefs," 2026. <https://arxiv.org/abs/2604.18576>

[7] Halawi, Zhang, Yueh-Han et al., "Approaching Human-Level Forecasting with Language Models," 2024. <https://arxiv.org/abs/2402.18563>

[8] Turtel, Wilczewski, Skotheim et al., "How Proper Scoring Rules Shape LLM Forecasting," 2026. <https://arxiv.org/abs/2608.28482>

[9] Yang, Chen, Yang et al., "Tournament-GRPO: Group-Wise Tournament Rewards for Reinforcement Learning in Open-Ended Long-Form Generation," 2026. <https://arxiv.org/abs/2605.26958>

[10] Zhang, Wang, Qiu et al., "REARANK: Reasoning Re-ranking Agent via Reinforcement Learning," 2025. <https://arxiv.org/abs/2505.20046>

[11] Alur, Stadie, Kang et al., "AIA Forecaster: Technical Report," 2025. <https://arxiv.org/abs/2511.07678>

[12] Dimitriadis, Gneiting & Jordan, PNAS, 2021. <https://pmc.ncbi.nlm.nih.gov/articles/PMC7923594>

[13] Yue, Chen, Lu et al., "Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?," 2025. <https://arxiv.org/abs/2504.13837>

[14] Wang, Qian, Zhong et al., "Acting Less is Reasoning More! Teaching Model to Act Efficiently," 2025. <https://arxiv.org/abs/2504.14870>

[15] Xu et al., AAAI 2025. <https://ojs.aaai.org/index.php/AAAI/article/view/32078>

[16] Thinking Machines Lab, "Training LLMs to Predict World Events (Guest Post with Mantic)." <https://www.thinkingmachines.ai/news/training-llms-to-predict-world-events/>

[17] Thinking Machines Lab, "Training a Scalable Forecasting Agent (Guest Post with Mantic)." <https://thinkingmachines.ai/news/training-a-scalable-forecasting-agent/>

[18] Shao, Wang, Zhu et al., "DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models," 2024. <https://arxiv.org/abs/2402.03300>
