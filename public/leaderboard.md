# Search Capability Leaderboard

Last updated Dec 21, 2026

What's the best model for agentic search?

Large language models rely on web search to find information that isn't available in the model weights, but not all models benefit equally. We use standard and proprietary benchmarks to evaluate how well top models orchestrate searches and synthesize results into correct answers. See the Methodology section below.

Insights

* Average lift from search across all models: +38.0 points
* [Mistral 5 Flash](/leaderboard/mistral-5-flash) (Gold, Search Intelligence): Highest Search Intelligence Score (81.2). Great for tasks that require complex reasoning and maximum accuracy.
* [SubQ Savant 1.4](/leaderboard/subq-savant-1-4) (Gold, Search Efficiency): Most cost-efficient model ($17.0 per 1K tasks). Great for most queries, at 2.7× lower cost than the top model.
* [Mistral 5 Nano](/leaderboard/mistral-5-nano): Largest lift from search (+56.9). Most improved when paired with search.

## Search Intelligence Leaderboard

| Rank | Model                                                               | Weights | Score with Search | Score without Search | Lift  | Cost per 1K tasks | Time per task |
| ---- | ------------------------------------------------------------------- | ------- | ----------------- | -------------------- | ----- | ----------------- | ------------- |
| 1    | [Mistral 5 Flash](/leaderboard/mistral-5-flash)                     | Open    | 81.2              | 29.5                 | +51.6 | $45.0             | 63.9s         |
| 2    | [Claude Fable 5.2](/leaderboard/claude-fable-5-2)                   | Closed  | 81.0              | 56.2                 | +24.8 | $1,076            | 67.9s         |
| 3    | [GPT-6.3 Astra](/leaderboard/gpt-6-3-astra)                         | Closed  | 79.1              | 46.9                 | +32.2 | $749              | 75.6s         |
| 4    | [Gemini 4 Neon](/leaderboard/gemini-4-neon)                         | Closed  | 78.9              | 40.2                 | +38.7 | $361              | 117s          |
| 5    | [Mistral 5 Nano](/leaderboard/mistral-5-nano)                       | Open    | 78.8              | 21.9                 | +56.9 | $31.3             | 59.5s         |
| 6    | [Gemini 4 Argon](/leaderboard/gemini-4-argon)                       | Closed  | 78.7              | 35.4                 | +43.3 | $407              | 123s          |
| 7    | [DeepSeek V4.1 Flash (1214)](/leaderboard/deepseek-v4-1-flash-1214) | Open    | 78.5              | 32.9                 | +45.6 | $23.1             | 62.0s         |
| 8    | [Muse Ember 1.1](/leaderboard/muse-ember-1-1)                       | Closed  | 78.5              | 30.3                 | +48.3 | $24.0             | 51.3s         |
| 9    | [Ergo 1.0](/leaderboard/ergo-1-0)                                   | Open    | 78.4              | 30.3                 | +48.1 | $138              | 78.6s         |
| 10   | [Sakana Fugu Ultra v2](/leaderboard/fugu-ultra-v2)                  | Closed  | 77.7              | 44.0                 | +33.7 | $1,552            | 158s          |
| 11   | [Gemini 4 Carbon](/leaderboard/gemini-carbon)                       | Closed  | 77.7              | 40.7                 | +37.0 | $865              | 331s          |
| 12   | [MiniMax M4](/leaderboard/minimax-m4)                               | Closed  | 77.4              | 29.0                 | +48.5 | $139              | 131s          |
| 13   | [GLM 5.4](/leaderboard/glm-5-4)                                     | Closed  | 77.2              | 26.8                 | +50.4 | $268              | 299s          |
| 14   | [SubQ Savant 1.5](/leaderboard/subq-savant-1-5)                     | Closed  | 76.9              | 31.2                 | +45.7 | $30.1             | 137s          |
| 15   | [Gemini Helium](/leaderboard/gemini-helium)                         | Closed  | 76.7              | 44.9                 | +31.8 | $342              | 78.0s         |
| 16   | [Muse Glimmer 1.5](/leaderboard/muse-glimmer-1-5)                   | Open    | 76.5              | 21.0                 | +55.5 | $43.5             | 43.3s         |
| 17   | [Claude Opus 5.5](/leaderboard/claude-opus-5-5)                     | Closed  | 76.1              | 43.0                 | +33.0 | $422              | 33.2s         |
| 18   | [Sakana Namazu](/leaderboard/sakana-namazu)                         | Closed  | 76.0              | 22.6                 | +53.4 | $146              | 91.4s         |
| 19   | [Hy4](/leaderboard/hy4)                                             | Open    | 75.4              | 30.2                 | +45.3 | $94.4             | 250s          |
| 20   | [GPT-6.2 Sol](/leaderboard/gpt-6-2-sol)                             | Closed  | 75.3              | 40.9                 | +34.3 | $185              | 57.3s         |
| 21   | [SubQ Savant 1.4](/leaderboard/subq-savant-1-4)                     | Closed  | 75.2              | 29.5                 | +45.7 | $17.0             | 93.0s         |
| 22   | [OpenRouter Auto (max)](/leaderboard/openrouter-auto)               | Closed  | 75.0              | 32.5                 | +42.5 | $196              | 92.5s         |
| 23   | [GPT-6.2 Astra](/leaderboard/gpt-6-2-astra)                         | Closed  | 75.0              | 44.2                 | +30.8 | $340              | 30.1s         |
| 24   | [Sakana Fugu Max](/leaderboard/fugu-max)                            | Closed  | 74.4              | 29.0                 | +45.4 | $169              | 66.2s         |
| 25   | [Kimi K3.1 Pro](/leaderboard/kimi-k3-1-pro)                         | Closed  | 74.2              | 38.8                 | +35.5 | $268              | 257s          |
| 26   | [Gemini 4 Hydrogen](/leaderboard/gemini-hydrogen)                   | Closed  | 74.2              | 33.8                 | +40.3 | $181              | 80.5s         |
| 27   | [Claude Sonnet 5.5](/leaderboard/claude-sonnet-5-5)                 | Closed  | 74.1              | 33.2                 | +40.9 | $796              | 500s          |
| 28   | [Claude Fable 5.1](/leaderboard/claude-fable-5-1)                   | Closed  | 73.4              | 46.8                 | +26.5 | $1,762            | 416s          |
| 29   | [Qwen3.8 27B](/leaderboard/qwen3-8-27b)                             | Open    | 72.9              | 18.5                 | +54.4 | $97.7             | 272s          |
| 30   | [Qwen4 35B A3B](/leaderboard/qwen4-35b-a3b)                         | Open    | 72.7              | 16.3                 | +56.4 | $22.8             | 118s          |
| 31   | [Pareto 26.9](/leaderboard/pareto-26-9)                             | Closed  | 72.5              | 39.7                 | +32.8 | $184              | 211s          |
| 32   | [INTELLECT-4](/leaderboard/intellect-4)                             | Open    | 71.8              | 23.5                 | +48.3 | $18.8             | 259s          |
| 33   | [Muse Wonder 1.0](/leaderboard/muse-wonder-1-0)                     | Closed  | 71.3              | 35.3                 | +36.0 | $709              | 287s          |
| 34   | [Inkling 2 Mini](/leaderboard/inkling-2-mini)                       | Open    | 70.9              | 15.4                 | +55.5 | $24.9             | 116s          |
| 35   | [GPT-6 Astra](/leaderboard/gpt-6-astra)                             | Closed  | 70.8              | 43.0                 | +27.9 | $401              | 83.7s         |
| 36   | [GPT-6.1 Sol](/leaderboard/gpt-6-1-sol)                             | Closed  | 70.4              | 39.8                 | +30.6 | $130              | 353s          |
| 37   | [Claude Opus 5](/leaderboard/claude-opus-5)                         | Closed  | 70.0              | 37.2                 | +32.8 | $1,012            | 342s          |
| 38   | [GPT-6.1 Terra](/leaderboard/gpt-6-1-terra)                         | Closed  | 69.2              | 30.2                 | +39.0 | $43.7             | 38.9s         |
| 39   | [Particle-1](/leaderboard/particle-1)                               | Closed  | 69.2              | 31.4                 | +37.8 | $48.4             | 82.5s         |
| 40   | [DeepSeek V4.1 Flash (1017)](/leaderboard/deepseek-v4-1-flash-1017) | Open    | 68.9              | 32.9                 | +36.0 | $125              | 540s          |
| 41   | [MiniMax M3.1 Flash](/leaderboard/minimax-m3-1-flash)               | Closed  | 68.8              | 27.1                 | +41.7 | $43.8             | —             |
| 42   | [Pareto 26.10](/leaderboard/pareto-26-10)                           | Closed  | 68.6              | 34.8                 | +33.8 | $116              | 436s          |
| 43   | [Ember-1](/leaderboard/ember-1)                                     | Closed  | 67.9              | 29.9                 | +38.0 | $335              | 487s          |
| 44   | [GPT-5.6 Sol](/leaderboard/gpt-5-6-sol)                             | Closed  | 67.7              | 41.4                 | +26.3 | $269              | 107s          |
| 45   | [Muse Spark Open](/leaderboard/muse-spark-open)                     | Open    | 67.2              | 35.5                 | +31.8 | $171              | 360s          |
| 46   | [Gemini 3.7 Flash](/leaderboard/gemini-3-7-flash)                   | Closed  | 66.8              | 39.4                 | +27.4 | $130              | 229s          |
| 47   | [GPT-6 Sol](/leaderboard/gpt-6-sol)                                 | Closed  | 66.6              | 37.9                 | +28.7 | $183              | 260s          |
| 48   | [Claude Sonnet 5](/leaderboard/claude-sonnet-5)                     | Closed  | 66.6              | 22.8                 | +43.8 | $688              | 846s          |
| 49   | [Muse Spark 1.3](/leaderboard/muse-spark-1-3)                       | Closed  | 66.1              | 30.3                 | +35.8 | $142              | 274s          |
| 50   | [Qwen3.8 Max](/leaderboard/qwen3-8-max)                             | Closed  | 66.0              | 28.9                 | +37.1 | $221              | —             |
| 51   | [Grok 4.7 Medium](/leaderboard/grok-4-7)                            | Closed  | 66.0              | 21.1                 | +44.8 | $252              | 521s          |
| 52   | [Gemini 3.8 Flash](/leaderboard/gemini-3-8-flash)                   | Closed  | 65.1              | 39.0                 | +26.1 | $177              | 317s          |
| 53   | [Hy4 Preview](/leaderboard/hy4-preview)                             | Open    | 64.6              | 30.6                 | +33.9 | $93.2             | 722s          |
| 54   | [Mistral Large 4.0](/leaderboard/mistral-large-4-0)                 | Closed  | 64.4              | 21.4                 | +43.0 | $136              | —             |
| 55   | [MiMo v2.6 Pro](/leaderboard/mimo-v2-6-pro)                         | Open    | 64.4              | 29.7                 | +34.7 | $76.5             | —             |
| 56   | [Kimi K3](/leaderboard/kimi-k3)                                     | Open    | 64.2              | 30.6                 | +33.6 | $266              | 432s          |
| 57   | [Claude Haiku 5.5](/leaderboard/claude-haiku-5-5)                   | Closed  | 62.9              | 23.5                 | +39.4 | $24.3             | 162s          |
| 58   | [DeepSeek V4.1 Flash](/leaderboard/deepseek-v4-1-flash)             | Open    | 62.7              | 27.0                 | +35.7 | $35.8             | 549s          |
| 59   | [GLM 5.3](/leaderboard/glm-5-3)                                     | Open    | 62.7              | 21.9                 | +40.8 | $78.5             | 308s          |
| 60   | [GPT-6 Luna](/leaderboard/gpt-6-luna)                               | Closed  | 61.9              | 28.0                 | +33.9 | $33.1             | 391s          |
| 61   | [Step 5 Preview](/leaderboard/step-5-preview)                       | Open    | 61.1              | 27.8                 | +33.3 | $118              | 387s          |
| 62   | [Ultramarine 1 Flash](/leaderboard/ultramarine-1-flash)             | Open    | 61.1              | 24.0                 | +37.1 | $87.2             | 165s          |
| 63   | [MiMo v2.6 Flash](/leaderboard/mimo-v2-6-flash)                     | Open    | 60.9              | 22.4                 | +38.5 | $25.2             | 1323s         |
| 64   | [GLM 5.3 Flash](/leaderboard/glm-5-3-flash)                         | Open    | 60.8              | 20.4                 | +40.4 | $16.6             | 99.1s         |
| 65   | [GPT-5.6 Luna](/leaderboard/gpt-5-6-luna)                           | Closed  | 60.7              | 26.9                 | +33.9 | $36.2             | 98.0s         |
| 66   | [Nemotron 3.5 Super VL](/leaderboard/nemotron-3-5-super-vl)         | Open    | 59.1              | 17.0                 | +42.2 | $93.9             | 181s          |
| 67   | [Gemini 3 Flash](/leaderboard/gemini-3-flash-preview)               | Closed  | 58.6              | 34.1                 | +24.5 | $114              | 276s          |
| 68   | [DeepSeek V4 Pro](/leaderboard/deepseek-v4-pro)                     | Open    | 58.4              | 30.5                 | +27.9 | $110              | 383s          |
| 69   | [Hunyuan 3](/leaderboard/hy3)                                       | Open    | 58.2              | 22.6                 | +35.6 | $28.4             | 363s          |
| 70   | [Beam](/leaderboard/beam)                                           | Open    | 56.0              | 28.8                 | +27.2 | $161              | —             |
| 71   | [GLM-5.2](/leaderboard/glm-5-2)                                     | Open    | 54.3              | 18.4                 | +35.9 | $66.6             | 301s          |
| 72   | [Nemotron 3 Ultra 550B](/leaderboard/nemotron-3-ultra-550b-a55b)    | Open    | 53.0              | 15.3                 | +37.7 | $113              | 328s          |
| 73   | [MiniMax M3](/leaderboard/minimax-m3)                               | Open    | 52.6              | 23.1                 | +29.5 | $41.1             | 291s          |
| 74   | [MiMo v2.5](/leaderboard/mimo-v2-5)                                 | Open    | 49.5              | 13.4                 | +36.1 | $23.5             | 894s          |
| 75   | [Laguna S 2.1](/leaderboard/laguna-s-2-1)                           | Open    | 39.5              | 12.3                 | +27.2 | $21.4             | 459s          |
| 76   | [Nemotron 3.5 Lightning](/leaderboard/nemotron-3-5-lightning)       | Open    | 37.9              | 9.8                  | +28.0 | $12.1             | 176s          |
| 77   | [Command A Plus](/leaderboard/command-a-plus)                       | Open    | 34.8              | 5.0                  | +29.8 | $40.1             | 149s          |

## Search Efficiency Leaderboard

Most cost-efficient models scoring at or above the median Search Intelligence Score (69.2), cheapest first. Costs are per 1,000 tasks.

| Rank | Model                                                               | Cost per 1K tasks | Score with Search |
| ---- | ------------------------------------------------------------------- | ----------------- | ----------------- |
| 1    | [SubQ Savant 1.4](/leaderboard/subq-savant-1-4)                     | $17.0             | 75.2              |
| 2    | [INTELLECT-4](/leaderboard/intellect-4)                             | $18.8             | 71.8              |
| 3    | [Qwen4 35B A3B](/leaderboard/qwen4-35b-a3b)                         | $22.8             | 72.7              |
| 4    | [DeepSeek V4.1 Flash (1214)](/leaderboard/deepseek-v4-1-flash-1214) | $23.1             | 78.5              |
| 5    | [Muse Ember 1.1](/leaderboard/muse-ember-1-1)                       | $24.0             | 78.5              |
| 6    | [Inkling 2 Mini](/leaderboard/inkling-2-mini)                       | $24.9             | 70.9              |
| 7    | [SubQ Savant 1.5](/leaderboard/subq-savant-1-5)                     | $30.1             | 76.9              |
| 8    | [Mistral 5 Nano](/leaderboard/mistral-5-nano)                       | $31.3             | 78.8              |
| 9    | [Muse Glimmer 1.5](/leaderboard/muse-glimmer-1-5)                   | $43.5             | 76.5              |
| 10   | [GPT-6.1 Terra](/leaderboard/gpt-6-1-terra)                         | $43.7             | 69.2              |
| 11   | [Mistral 5 Flash](/leaderboard/mistral-5-flash)                     | $45.0             | 81.2              |
| 12   | [Particle-1](/leaderboard/particle-1)                               | $48.4             | 69.2              |
| 13   | [Hy4](/leaderboard/hy4)                                             | $94.4             | 75.4              |
| 14   | [Qwen3.8 27B](/leaderboard/qwen3-8-27b)                             | $97.7             | 72.9              |
| 15   | [GPT-6.1 Sol](/leaderboard/gpt-6-1-sol)                             | $130              | 70.4              |
| 16   | [Ergo 1.0](/leaderboard/ergo-1-0)                                   | $138              | 78.4              |
| 17   | [MiniMax M4](/leaderboard/minimax-m4)                               | $139              | 77.4              |
| 18   | [Sakana Namazu](/leaderboard/sakana-namazu)                         | $146              | 76.0              |
| 19   | [Sakana Fugu Max](/leaderboard/fugu-max)                            | $169              | 74.4              |
| 20   | [Gemini 4 Hydrogen](/leaderboard/gemini-hydrogen)                   | $181              | 74.2              |
| 21   | [Pareto 26.9](/leaderboard/pareto-26-9)                             | $184              | 72.5              |
| 22   | [GPT-6.2 Sol](/leaderboard/gpt-6-2-sol)                             | $185              | 75.3              |
| 23   | [OpenRouter Auto (max)](/leaderboard/openrouter-auto)               | $196              | 75.0              |
| 24   | [Kimi K3.1 Pro](/leaderboard/kimi-k3-1-pro)                         | $268              | 74.2              |
| 25   | [GLM 5.4](/leaderboard/glm-5-4)                                     | $268              | 77.2              |
| 26   | [GPT-6.2 Astra](/leaderboard/gpt-6-2-astra)                         | $340              | 75.0              |
| 27   | [Gemini Helium](/leaderboard/gemini-helium)                         | $342              | 76.7              |
| 28   | [Gemini 4 Neon](/leaderboard/gemini-4-neon)                         | $361              | 78.9              |
| 29   | [GPT-6 Astra](/leaderboard/gpt-6-astra)                             | $401              | 70.8              |
| 30   | [Gemini 4 Argon](/leaderboard/gemini-4-argon)                       | $407              | 78.7              |
| 31   | [Claude Opus 5.5](/leaderboard/claude-opus-5-5)                     | $422              | 76.1              |
| 32   | [Muse Wonder 1.0](/leaderboard/muse-wonder-1-0)                     | $709              | 71.3              |
| 33   | [GPT-6.3 Astra](/leaderboard/gpt-6-3-astra)                         | $749              | 79.1              |
| 34   | [Claude Sonnet 5.5](/leaderboard/claude-sonnet-5-5)                 | $796              | 74.1              |
| 35   | [Gemini 4 Carbon](/leaderboard/gemini-carbon)                       | $865              | 77.7              |
| 36   | [Claude Opus 5](/leaderboard/claude-opus-5)                         | $1,012            | 70.0              |
| 37   | [Claude Fable 5.2](/leaderboard/claude-fable-5-2)                   | $1,076            | 81.0              |
| 38   | [Sakana Fugu Ultra v2](/leaderboard/fugu-ultra-v2)                  | $1,552            | 77.7              |
| 39   | [Claude Fable 5.1](/leaderboard/claude-fable-5-1)                   | $1,762            | 73.4              |

## Release Date and Cost per Correct Answer

| Model                                                               | Released     | Cost per 1K correct answers | Score with Search |
| ------------------------------------------------------------------- | ------------ | --------------------------- | ----------------- |
| [Mistral 5 Flash](/leaderboard/mistral-5-flash)                     | Dec 17, 2026 | $55.4                       | 81.2              |
| [Claude Fable 5.2](/leaderboard/claude-fable-5-2)                   | Nov 9, 2026  | $1,329                      | 81.0              |
| [GPT-6.3 Astra](/leaderboard/gpt-6-3-astra)                         | Dec 11, 2026 | $946                        | 79.1              |
| [Gemini 4 Neon](/leaderboard/gemini-4-neon)                         | Nov 18, 2026 | $458                        | 78.9              |
| [Mistral 5 Nano](/leaderboard/mistral-5-nano)                       | Dec 17, 2026 | $39.7                       | 78.8              |
| [Gemini 4 Argon](/leaderboard/gemini-4-argon)                       | Oct 13, 2026 | $517                        | 78.7              |
| [DeepSeek V4.1 Flash (1214)](/leaderboard/deepseek-v4-1-flash-1214) | Dec 14, 2026 | $29.4                       | 78.5              |
| [Muse Ember 1.1](/leaderboard/muse-ember-1-1)                       | Dec 8, 2026  | $30.6                       | 78.5              |
| [Ergo 1.0](/leaderboard/ergo-1-0)                                   | Dec 1, 2026  | $176                        | 78.4              |
| [Sakana Fugu Ultra v2](/leaderboard/fugu-ultra-v2)                  | Sep 11, 2026 | $1,997                      | 77.7              |
| [Gemini 4 Carbon](/leaderboard/gemini-carbon)                       | Nov 10, 2026 | $1,114                      | 77.7              |
| [MiniMax M4](/leaderboard/minimax-m4)                               | Dec 3, 2026  | $180                        | 77.4              |
| [GLM 5.4](/leaderboard/glm-5-4)                                     | Dec 2, 2026  | $347                        | 77.2              |
| [SubQ Savant 1.5](/leaderboard/subq-savant-1-5)                     | Dec 21, 2026 | $39.2                       | 76.9              |
| [Gemini Helium](/leaderboard/gemini-helium)                         | Dec 18, 2026 | $447                        | 76.7              |
| [Muse Glimmer 1.5](/leaderboard/muse-glimmer-1-5)                   | Dec 18, 2026 | $56.8                       | 76.5              |
| [Claude Opus 5.5](/leaderboard/claude-opus-5-5)                     | Sep 22, 2026 | $555                        | 76.1              |
| [Sakana Namazu](/leaderboard/sakana-namazu)                         | Aug 3, 2026  | $192                        | 76.0              |
| [Hy4](/leaderboard/hy4)                                             | Nov 4, 2026  | $125                        | 75.4              |
| [GPT-6.2 Sol](/leaderboard/gpt-6-2-sol)                             | Nov 17, 2026 | $246                        | 75.3              |
| [SubQ Savant 1.4](/leaderboard/subq-savant-1-4)                     | Dec 2, 2026  | $22.6                       | 75.2              |
| [OpenRouter Auto (max)](/leaderboard/openrouter-auto)               | —            | $262                        | 75.0              |
| [GPT-6.2 Astra](/leaderboard/gpt-6-2-astra)                         | Nov 17, 2026 | $454                        | 75.0              |
| [Sakana Fugu Max](/leaderboard/fugu-max)                            | Sep 11, 2026 | $227                        | 74.4              |
| [Kimi K3.1 Pro](/leaderboard/kimi-k3-1-pro)                         | Oct 23, 2026 | $361                        | 74.2              |
| [Gemini 4 Hydrogen](/leaderboard/gemini-hydrogen)                   | Nov 12, 2026 | $244                        | 74.2              |
| [Claude Sonnet 5.5](/leaderboard/claude-sonnet-5-5)                 | Sep 28, 2026 | $1,074                      | 74.1              |
| [Claude Fable 5.1](/leaderboard/claude-fable-5-1)                   | Sep 1, 2026  | $2,402                      | 73.4              |
| [Qwen3.8 27B](/leaderboard/qwen3-8-27b)                             | Aug 14, 2026 | $134                        | 72.9              |
| [Qwen4 35B A3B](/leaderboard/qwen4-35b-a3b)                         | Dec 3, 2026  | $31.4                       | 72.7              |
| [Pareto 26.9](/leaderboard/pareto-26-9)                             | Sep 17, 2026 | $253                        | 72.5              |
| [INTELLECT-4](/leaderboard/intellect-4)                             | Dec 18, 2026 | $26.2                       | 71.8              |
| [Muse Wonder 1.0](/leaderboard/muse-wonder-1-0)                     | Oct 12, 2026 | $995                        | 71.3              |
| [Inkling 2 Mini](/leaderboard/inkling-2-mini)                       | Nov 20, 2026 | $35.1                       | 70.9              |
| [GPT-6 Astra](/leaderboard/gpt-6-astra)                             | Sep 3, 2026  | $566                        | 70.8              |
| [GPT-6.1 Sol](/leaderboard/gpt-6-1-sol)                             | Sep 29, 2026 | $185                        | 70.4              |
| [Claude Opus 5](/leaderboard/claude-opus-5)                         | Jul 24, 2026 | $1,446                      | 70.0              |
| [GPT-6.1 Terra](/leaderboard/gpt-6-1-terra)                         | Oct 26, 2026 | $63.1                       | 69.2              |
| [Particle-1](/leaderboard/particle-1)                               | Oct 28, 2026 | $70.0                       | 69.2              |
| [DeepSeek V4.1 Flash (1017)](/leaderboard/deepseek-v4-1-flash-1017) | Oct 17, 2026 | $182                        | 68.9              |
| [MiniMax M3.1 Flash](/leaderboard/minimax-m3-1-flash)               | Oct 19, 2026 | $63.6                       | 68.8              |
| [Pareto 26.10](/leaderboard/pareto-26-10)                           | Oct 1, 2026  | $169                        | 68.6              |
| [Ember-1](/leaderboard/ember-1)                                     | Sep 23, 2026 | $494                        | 67.9              |
| [GPT-5.6 Sol](/leaderboard/gpt-5-6-sol)                             | Jul 9, 2026  | $397                        | 67.7              |
| [Muse Spark Open](/leaderboard/muse-spark-open)                     | Oct 15, 2026 | $255                        | 67.2              |
| [Gemini 3.7 Flash](/leaderboard/gemini-3-7-flash)                   | Aug 13, 2026 | $194                        | 66.8              |
| [GPT-6 Sol](/leaderboard/gpt-6-sol)                                 | Sep 22, 2026 | $274                        | 66.6              |
| [Claude Sonnet 5](/leaderboard/claude-sonnet-5)                     | Jun 30, 2026 | $1,033                      | 66.6              |
| [Muse Spark 1.3](/leaderboard/muse-spark-1-3)                       | Sep 2, 2026  | $215                        | 66.1              |
| [Qwen3.8 Max](/leaderboard/qwen3-8-max)                             | Aug 3, 2026  | $334                        | 66.0              |
| [Grok 4.7 Medium](/leaderboard/grok-4-7)                            | Sep 21, 2026 | $381                        | 66.0              |
| [Gemini 3.8 Flash](/leaderboard/gemini-3-8-flash)                   | Sep 2, 2026  | $272                        | 65.1              |
| [Hy4 Preview](/leaderboard/hy4-preview)                             | Aug 28, 2026 | $144                        | 64.6              |
| [Mistral Large 4.0](/leaderboard/mistral-large-4-0)                 | Oct 6, 2026  | $212                        | 64.4              |
| [MiMo v2.6 Pro](/leaderboard/mimo-v2-6-pro)                         | Sep 22, 2026 | $119                        | 64.4              |
| [Kimi K3](/leaderboard/kimi-k3)                                     | Jul 16, 2026 | $414                        | 64.2              |
| [Claude Haiku 5.5](/leaderboard/claude-haiku-5-5)                   | Oct 7, 2026  | $38.7                       | 62.9              |
| [DeepSeek V4.1 Flash](/leaderboard/deepseek-v4-1-flash)             | Sep 10, 2026 | $57.1                       | 62.7              |
| [GLM 5.3](/leaderboard/glm-5-3)                                     | Aug 14, 2026 | $125                        | 62.7              |
| [GPT-6 Luna](/leaderboard/gpt-6-luna)                               | Sep 22, 2026 | $53.5                       | 61.9              |
| [Step 5 Preview](/leaderboard/step-5-preview)                       | Sep 20, 2026 | $193                        | 61.1              |
| [Ultramarine 1 Flash](/leaderboard/ultramarine-1-flash)             | Oct 14, 2026 | $143                        | 61.1              |
| [MiMo v2.6 Flash](/leaderboard/mimo-v2-6-flash)                     | Sep 22, 2026 | $41.3                       | 60.9              |
| [GLM 5.3 Flash](/leaderboard/glm-5-3-flash)                         | Aug 26, 2026 | $27.2                       | 60.8              |
| [GPT-5.6 Luna](/leaderboard/gpt-5-6-luna)                           | Jul 9, 2026  | $59.7                       | 60.7              |
| [Nemotron 3.5 Super VL](/leaderboard/nemotron-3-5-super-vl)         | Oct 15, 2026 | $159                        | 59.1              |
| [Gemini 3 Flash](/leaderboard/gemini-3-flash-preview)               | Dec 17, 2025 | $194                        | 58.6              |
| [DeepSeek V4 Pro](/leaderboard/deepseek-v4-pro)                     | Aug 13, 2026 | $189                        | 58.4              |
| [Hunyuan 3](/leaderboard/hy3)                                       | Jul 6, 2026  | $48.8                       | 58.2              |
| [Beam](/leaderboard/beam)                                           | Oct 16, 2026 | $288                        | 56.0              |
| [GLM-5.2](/leaderboard/glm-5-2)                                     | Jun 16, 2026 | $123                        | 54.3              |
| [Nemotron 3 Ultra 550B](/leaderboard/nemotron-3-ultra-550b-a55b)    | Jun 4, 2026  | $213                        | 53.0              |
| [MiniMax M3](/leaderboard/minimax-m3)                               | Jun 1, 2026  | $78.1                       | 52.6              |
| [MiMo v2.5](/leaderboard/mimo-v2-5)                                 | Apr 22, 2026 | $47.6                       | 49.5              |
| [Laguna S 2.1](/leaderboard/laguna-s-2-1)                           | Jul 21, 2026 | $54.1                       | 39.5              |
| [Nemotron 3.5 Lightning](/leaderboard/nemotron-3-5-lightning)       | Aug 11, 2026 | $32.0                       | 37.9              |
| [Command A Plus](/leaderboard/command-a-plus)                       | May 20, 2026 | $115                        | 34.8              |

## Methodology

Our goal here is to measure how effective models are at using search. For simplicity, we combine publicly accepted benchmark datasets with our own WISER benchmark into a composite score. This is not meant to reflect the comprehensive evaluations Parallel runs internally. We use the following evaluation datasets: [DeepSearchQA](https://www.kaggle.com/benchmarks/google/dsqa) (DSQA): Google's benchmark of multi-step research questions. [Humanity's Last Exam](https://lastexam.ai) (HLE): Expert-written questions that need web-grounded reasoning. [WISER](https://parallel.ai/blog/search-api-benchmark) (WISER): Parallel's own benchmark of real-world business research queries.

### Example questions

Shortened examples from public benchmark materials. The scored sample may differ.

* DSQA  
#### Research across sources  
Using Macrotrends for NVIDIA’s stock performance and Worldometer for U.S. GDP, identify years from 2020 through 2023 when annual stock gains exceeded 125% and GDP growth exceeded 2.5%.  
Find both data series, align the years, and return every year that meets both thresholds.  
[DeepSearchQA paper, Table 3](https://storage.googleapis.com/deepmind-media/DeepSearchQA/DeepSearchQA%5Fbenchmark%5Fpaper.pdf)
* HLE  
#### Specialist knowledge  
In hummingbirds, how many tendon pairs does the sesamoid bone within the m. depressor caudae insertion support?  
Interpret specialist anatomy terms and establish the precise count from relevant evidence.  
[Humanity’s Last Exam examples](https://lastexam.ai/)
* WISER  
#### Business research  
For Salesforce’s FY2024, calculate the share of subscription and support revenue from Tableau’s reporting segment. Compare it with Salesforce’s 2023 CRM market share.  
Identify the reporting segment, calculate its revenue share, and compare it with a separate market estimate.  
[Parallel’s WISER examples](https://parallel.ai/blog/search-api-benchmark)

Each model answers the same 100 questions per benchmark, with and without Parallel Search Fast mode and Extract. Tool budgets are fixed; code execution is disabled. Once the tool budget is exhausted, we request a final answer with tools disabled. Reasoning settings and token limits may vary by model to reflect provider recommendations, when provided.

Search Intelligence Score: DSQA F1, HLE accuracy, and WISER accuracy, weighted equally on a 0–100 scale. F1 allows partial credit for incomplete answers and penalizes incorrect items. Scores use all 100 questions per benchmark; failed and pending tasks count as zero. Lift: the difference between a model's score with search and without. Search Efficiency Leaderboard: models at or above the median score (69.2), ranked by cost per 1,000 tasks, cheapest first. Costs include inference and estimated Search and Extract usage, excluding grading. Cost records are incomplete and may omit recovery attempts. Time per task: average seconds from question to final answer across available records, with equal weight for each benchmark. Pareto frontier: no other model beats it on both axes (cheaper and higher scoring on Search Intelligence vs. Cost; higher scoring with larger lift on Search Lift). Weights: open models publish downloadable weights, under any licence; closed models are available only through an API. Cost per correct answer: cost per task divided by the share of answers a model gets right (Search Intelligence Score ÷ 100), shown per 1,000 correct answers, with the same cost caveats. Release date: when the model's lab first made it publicly available, from the lab's own announcement.
