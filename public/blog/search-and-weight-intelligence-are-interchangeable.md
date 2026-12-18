# Measuring Search like a Model with Log-Perplexity

Measuring search in the same units as language model progress.

Authors: Devin Gupta

Labs have been trying to agree on a shared way to pace frontier model development. Public benchmarks are becoming saturated too fast to be a useful evaluation metric, and compute limits don’t account for smarter algorithms. Pretraining loss and perplexity have become the default for these labs to evaluate progress.

OpenAI recently published the [perplexity of its base models](https://openai.com/index/perplexity-and-intelligence/), and Anthropic followed with [its own pretraining loss curve](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier). Both labs treat this number as their main record of progress: how well a model predicts text it hasn’t seen. This metric only measures what a model knows from its weights. A model that can search doesn’t need to know everything in advance, or pay to carry that knowledge on every forward pass.

We measured search the way the labs measure pretraining. On recent documents, Qwen3.5-2B with good search results reaches slightly lower loss than Qwen3.5-4B without search. Better weights and better search both lower loss, so they can go on one scale. That scale shows what search is worth, and which knowledge belongs in the model and which in the index.

## 1\. Search quality should be measured in perplexity

Search should be evaluated by how much it improves a language model’s next-token predictions. We call the reduction in predictive loss information gain.

Given a text prefix _x_, its continuation _y_, and search results _r_:

IG\=log⁡2pθ(y∣x,r)pθ(y∣x)\\mathrm{IG}=\\log\_2\\frac{p\_\\theta(y\\mid x,r)}{p\_\\theta(y\\mid x)}IG\=log2​pθ​(y∣x)pθ​(y∣x,r)​

If search doubles the probability the model assigns to the correct next token, it contributes one bit of information gain. Averaging over the target tokens gives the reduction in log-perplexity (bits per token). This puts search and improvements to model weights in the same units.

To measure this, we give Qwen3.5-4B the first 200 tokens of 1,200 recent documents and measure its loss on the next 200 tokens. We repeat the measurement with up to 1,500 tokens of retrieved text, including a condition that removes verbatim-matching results or same-doc pages. We also found letting the model think for an equivalent number of tokens doesn’t lower log-perplexity loss.

Figure 1\. Predictive loss with and without search. Interactive figure: [Predictive loss with and without search](/blog/search-and-weight-intelligence/figure-1-predictive-loss.html)

Figure 2\. Explore how search changes the probability of individual tokens. Interactive figure: [How search changes individual predictions](/blog/search-and-weight-intelligence/figure-2-token-information-gain.html)

The heatmap reveals where search is most useful. Much of ordinary language is already predictable from the model’s weights. But knowing the name of an obscure company or the result of a particular experiment can make the model dramatically better at predicting a passage. Search is a way to supply the information that is missing, rather than language structure the model already knows.

This is a useful change in how we think about retrieval. A document can be highly relevant to a query and still add little to the model’s predictions. Information gain measures the value of a document _to the model receiving it_. As models get better, what constitutes a good search result can change, even for the same query.

## 2\. What better search is worth: compared with other search tools

We can use information gain to compare search systems directly. We evaluate three search providers on 200 recent documents using the same base model. Specialized search systems reduce loss more than a conventional SERP API, including after removing verbatim-matching results.

Figure 3\. Predictive loss across search providers. Interactive figure: [Information gain by search provider](/blog/search-and-weight-intelligence/figure-4-provider-information-gain.html)

## 3\. What better search is worth: compared with more parameters

We ran a comparison with prefix-only, SerpAPI, and Parallel retrieval across ten Olmicro and Qwen3.5 base checkpoints on the same 200 documents. We found better search can replace a 2× jump in model size, in the tested small model regime. On recent documents, giving Qwen3.5-2B high quality search results lowers its loss past Qwen3.5-4B running only on its model weights. Instead of paying to double parameter count on every forward pass, you can get the same or better loss reduction by improving retrieval.

Figure 4\. Predictive loss versus reader compute. Interactive figure: [Predictive loss versus reader compute](/blog/search-and-weight-intelligence/figure-5-olmicro-scaling.html)

We can also express prediction gains in pretraining terms. Between the Qwen3.5-2B and 4B prefix-only baselines on the same 200 documents, a reduction of 0.01 bits per byte corresponds to approximately 12% more estimated pretraining compute, assuming a common training-token budget and interpolating in log compute between the checkpoints. These small-model comparisons illustrate how to measure the trade-off. The results from Inkling 2 Mini show that mixture-of-experts models with more world knowledge also benefit from search.

There is a more fundamental reason to study this trade-off. Imagine a model that has memorized a billion randomly assigned product codes. Even if its prediction loss is zero on that task, storing those codes in dense weights means paying to activate a huge amount of memory on every forward pass. An index can retrieve the one code that matters to the current request. Both systems can predict perfectly, but their computation scales very differently.

The same principle applies to the web. A rule of grammar is useful across billions of predictions and is worth encoding in model weights. A particular company’s registration number may be useful once in a million requests. Why should a model pay the cost of accessing that information on every request? A searchable memory allows its total capacity to grow independently of the computation used at inference time.

This is why search is an interesting problem even as language models get much better. We should think of the model and the index as parts of a single prediction system, and optimize both against the same objective. The question is not how much of the internet a model can memorize, but how much of it the model can use at inference.

## References

1. \[1\]OpenAI, Perplexity and Intelligence (2026) [openai.com/index/perplexity-and-intelligence/](https://openai.com/index/perplexity-and-intelligence/)
2. \[2\]Anthropic, Measuring Model Capabilities for Pacing the Frontier (2026) [anthropic.com/research/measuring-capabilities-pacing-frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)
3. \[3\]Scaling Laws for Neural Language Models (2020) [openai.com/index/scaling-laws-for-neural-language-models/](https://openai.com/index/scaling-laws-for-neural-language-models/)
4. \[4\]Improving Language Models by Retrieving from Trillions of Tokens (2022) [proceedings.mlr.press/v162/borgeaud22a.html](https://proceedings.mlr.press/v162/borgeaud22a.html)
5. \[5\]Scaling Retrieval-Based Language Models with a Trillion-Token Datastore (2024) [arxiv.org/abs/2407.12854](https://arxiv.org/abs/2407.12854)
6. \[6\]Qwen3 Technical Report (2025) [arxiv.org/html/2505.09388v1](https://arxiv.org/html/2505.09388v1)
7. \[7\]To Memorize or to Retrieve (2026) [arxiv.org/abs/2604.00715](https://arxiv.org/abs/2604.00715)
