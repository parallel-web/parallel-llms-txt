# How Parallel boosted throughput 2.7× and cut vector search latency by up to 60% using NVIDIA cuVS

## Summary

Parallel uses NVIDIA cuVS, an open-source library for GPU-accelerated vector search, to power Turbo mode in Parallel Search. Agents send high volumes of search queries, and each one needs fresh, relevant pages within milliseconds. Turbo mode uses dense retrieval on NVIDIA GPUs to find pages by meaning rather than keyword.

We built Turbo mode to return web results in under 200 milliseconds. Since every dense query has to search every partition of our index before results are merged and ranked, partition scan time matters when many agents search at once. We migrated our vector search from a customized setup to **NVIDIA cuVS 26.08** and changed how we scan index partitions.

### Key highlights

- **2.7× the throughput on the same GPUs:** At peak test load, one four-GPU RTX PRO 6000 Blackwell server processed 5,408 query vectors per second, up from 1,984, with identical top-10 and top-128 results, so the speedup costs no recall.
- **Up to 60% lower median vector search latency:** With 32 concurrent requests and four vectors per request, median latency fell from 68 ms to 27 ms.
- **1.7× higher recall on filtered searches:** Filtering on GPU workers raised recall 1.7× on real filtered search queries.
- **4.6× faster index builds:** One GPU builds a production-size index partition about 4.6× faster than a CPU graph index on a 160-core node.

## How NVIDIA GPUs and cuVS keep up with a web-scale index

Rebuilding our dense web index frequently means we have to generate partitions quickly and pack them into GPU memory. NVIDIA cuVS IVF-RaBitQ compresses each vector to 1 bit per dimension (about 120 bytes per vector with index overhead), so a single 96 GB NVIDIA RTX PRO 6000 Blackwell Server Edition GPU can hold hundreds of millions of vectors. With cuVS, one GPU builds a production-size index partition about 4.6× faster than a CPU graph index (HNSW) on a 160-core node.

High per-GPU throughput lowers both latency and fleet cost, and cuVS lets us tune index scans for our workloads while NVIDIA maintains the underlying kernels.

### Scaling search for growing agent workloads

Growing agent traffic, new index tiers, and filtered search demanded higher throughput from every GPU. Getting more work out of each GPU meant moving to upstream cuVS, with native Blackwell kernels.

Upgrading to upstream cuVS 26.08 and tuning how we scan partitions addressed these challenges, starting with throughput and latency under concurrent load. Two changes drive the speedup: the vector search library now compiles native kernels for Blackwell GPUs, and we restructured how the index scan uses memory so more work runs on the GPU in parallel. As a result, throughput holds up at large batch sizes.

### Throughput and median vector search latency under load

We benchmarked the upgrade on a production 4-GPU RTX PRO 6000 node holding one index partition per GPU, using real query embeddings and production search settings. Each load level ran for 60 seconds after warm-up. The table below reports query vectors per second, with median request latency in parentheses. Concurrent workloads gained up to 2.7× higher throughput and up to 60% lower median latency.

| Vectors per request | Concurrent requests | Previous solution: query vectors/s | Previous solution: p50 latency (ms) | cuVS + tuning: query vectors/s | cuVS + tuning: p50 latency (ms) | Throughput | Latency change |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 32 | 1,531 | 21 | 3,104 | 10 | 2.0× | −52% |
| 4 | 32 | 1,880 | 68 | 4,824 | 27 | 2.6× | −60% |
| 16 | 1 | 1,520 | 10.5 | 3,136 | 5.1 | 2.1× | −51% |
| 16 | 32 | 1,984 | 128 | 5,408 | 95 | 2.7× | −26% |

To put these numbers in context, the diagram below follows one query from an AI agent to its results. The green step is where NVIDIA cuVS runs: each RTX PRO 6000 GPU searches its own index partition, and that step is where the 2.7× throughput and lower latency come from.

![](https://cdn.sanity.io/images/5hzduz3y/production/f731d5ef60ec06d8d315fc7a09bb82385e5dbdb8-1120x640.svg)

## Scaling web retrieval for high-volume financial workflows at Rogo

[Rogo uses Parallel](https://parallel.ai/blog/case-study-rogo) as the primary web search provider for its financial research agents. To prepare a client meeting brief, an agent can use the Search API, powered by NVIDIA cuVS, with domain and date filters to find a recent company announcement, then use the Extract API to read that announcement alongside other sources in a single request.

Regular index updates keep those narrow searches fast and accurate as banking teams query throughout the day. At peak, Rogo sends hundreds of thousands of requests to Parallel in a day, with an error rate below 0.002%.

> "We adopted Parallel as the primary web search provider for our financial research agents. When a banker asks what changed ahead of a client meeting, our agents need fast retrieval across specific sites and recent dates to pull the latest announcement and read the source. On our busiest days, we send Parallel hundreds of thousands of requests, and Parallel’s throughput keeps our agents responsive under peak load."
>
> — Strib Walker, Head of Product at Rogo, Rogo

## What’s next

We plan to contribute our production optimizations back to the open-source NVIDIA cuVS project, including tiled list scans for large batches, so other teams with similar production performance and scale requirements can benefit. In the meantime, every Turbo mode query already runs on this stack. Point your agent at the Search API and get fresh, filtered web results in under 200 milliseconds.

[Start building for free](https://platform.parallel.ai) or dive into our [docs](https://docs.parallel.ai/getting-started/overview).
