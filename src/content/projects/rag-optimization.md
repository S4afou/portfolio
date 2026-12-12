---
title: 'RAG Optimization with Genetic Algorithms'
shortTitle: 'RAG Optimization'
summary: >-
  A genetic algorithm tunes the retrieval half of a RAG pipeline over four
  documentation corpora, with a frozen baseline and a test split scored once.
ownership: >-
  Three-person school project. I built the 150-question human evaluation set,
  the fixed prompt renderer and its 2,000-token budget, and the embedding pin;
  teammates built the GA runner and the demo.
timeframe: 'Nov to Dec 2026'
stack:
  - Python
  - FAISS
  - BGE-small
  - BM25
  - Qwen3
  - Ollama
  - Genetic algorithms

problem: >-
  A retrieval pipeline has dozens of knobs, and most teams tune them by hand on
  the same questions they later report. We wanted the search to be automatic,
  the baseline frozen before it started, and the test split touched exactly
  once, so the headline number would mean something.

research:
  - citation: >-
      Lewis et al. (2020), “Retrieval-Augmented Generation for
      Knowledge-Intensive NLP Tasks,” NeurIPS.
    takeaway: >-
      RAG splits the problem into retrieval and generation, and the retriever
      decides what the model is even allowed to answer. That made retrieval
      quality worth optimizing on its own, with the generator held fixed.
  - citation: >-
      Thakur et al. (2021), “BEIR: A Heterogeneous Benchmark for Zero-shot
      Evaluation of Information Retrieval Models,” NeurIPS Datasets and
      Benchmarks.
    takeaway: >-
      Retrieval quality does not transfer cleanly across corpora. We measured
      on our own four documentation sets instead of trusting a leaderboard,
      and kept one combined index because a question may target any domain.
  - citation: >-
      Cormack, Clarke & Buettcher (2009), “Reciprocal Rank Fusion Outperforms
      Condorcet and Individual Rank Learning Methods,” SIGIR.
    takeaway: >-
      RRF combines rankings without training, which is why it could be a
      genome gene rather than a model to fit. Alpha shifts the weight between
      the dense and lexical lists and lets the search choose the blend.
  - citation: >-
      Järvelin & Kekäläinen (2002), “Cumulated Gain-based Evaluation of IR
      Techniques,” ACM Transactions on Information Systems.
    takeaway: >-
      nDCG@10 rewards putting the answering passage early, which is what a
      token-limited prompt needs. Recall@5 stayed as a guard so the search
      could not buy rank and quietly drop coverage.
  - citation: >-
      Holland (1975), “Adaptation in Natural and Artificial Systems,”
      University of Michigan Press.
    takeaway: >-
      Tournament selection, crossover and mutation can search a discrete space
      without gradients. We kept the genome to three retrieval genes so every
      candidate could be scored on one laptop without re-embedding the corpus.

comparison:
  - option: 'Genetic search over three retrieval genes'
    strengths: >-
      Evaluated 341 unique genomes in about 18 minutes on one laptop, with a
      cache for repeats. The winner lifted human-dev nDCG@10 from 0.677 to
      0.784 and recall@5 from 0.780 to 0.860.
    limits: >-
      The final winner first appeared in generation 1; the next 19 generations
      moved the best by 0.0004. The genome excludes chunking, reranking and
      prompt changes, so the search only optimizes inside a fixed frame.
    verdict: >-
      A real end-to-end result with a reproducible run record. A wider genome
      needs its own index and a separate embedding pass per chunk size.
  - option: 'Exhaustive grid over the same genes'
    strengths: >-
      Simple, deterministic, and easy to explain; no selection or mutation to
      justify in a write-up.
    limits: >-
      Alpha is continuous to four decimal places, so the grid is effectively
      hundreds of thousands of points. A full sweep would not exercise the GA
      at all, and it would need a hand-chosen discretisation first.
    verdict: >-
      Rejected. The GA covers a large space on a fixed budget; the grid only
      works after the space has been discretised by hand.
  - option: 'Dense-only baseline (alpha = 1.0)'
    strengths: >-
      One retriever, no fusion weight to tune, and the baseline the guard was
      registered against. Human-dev fitness 0.660.
    limits: >-
      Ignores exact lexical matches that documentation questions often need.
      Its recall@5 is 0.780 against the winner's 0.860.
    verdict: >-
      The reference point. The GA moved alpha to 0.4012, so the winner is a
      genuine dense/BM25 blend, not a dense model with extra steps.
  - option: 'BGE-small-en-v1.5 versus all-MiniLM-L6-v2'
    strengths: >-
      BGE keeps 512 tokens of context and was pinned by revision. On this
      corpus, 41% of passages are longer than MiniLM's 256-token window.
    limits: >-
      BGE is slower to embed on CPU; the build is paid once per corpus and
      cached, so query encoding stays in the milliseconds.
    verdict: >-
      BGE won on coverage of the corpus, not on a leaderboard alone. MiniLM
      remained the fallback for a machine that could not tolerate the build.

approach:
  - >-
    Freeze the corpus: four documentation sets, 2,927 documents, cut into
    31,939 passages at 512 tokens with no overlap.
  - >-
    Embed once with BGE-small-en-v1.5 (384-d, L2-normalised) into a FAISS
    IndexFlatIP, and precompute dense top-100 and BM25 top-100 per split.
  - >-
    Define the genome: top_k 5 to 10, candidate_depth in {10, 20, 50, 100},
    and alpha in [0, 1] to four decimal places. Chunking, prompt, tokenizer and
    sampler settings stay fixed.
  - >-
    Score each genome on 663 generated-dev questions with
    fitness = nDCG@10 - 0.01 × (context tokens / 1000), under a recall@5 guard
    against the baseline.
  - >-
    Re-score the top 10 finalists on 100 human-dev questions, pick one winner,
    then score it once on 50 human-test questions and record the event in a
    committed ledger.

contribution:
  - >-
    I wrote the 150-question human evaluation set, with gold section IDs and
    support spans, and helped freeze the generated set against it.
  - >-
    I built the fixed prompt renderer and enforced the 2,000-token context
    budget, counting tokens with the pinned Qwen3 tokenizer.
  - >-
    I pinned BGE-small-en-v1.5 by revision and reproduced its benchmark on the
    full corpus, including the 512- versus 256-token truncation difference.
  - >-
    I wrote the project report and the defense deck. The GA runner and the demo
    interface were my teammates' work.

results:
  - name: nDCG@10 (human test)
    value: '0.776'
    context: Winner, scored once on 50 questions
  - name: Recall@5 (human test)
    value: '0.860'
    context: Winner, scored once on 50 questions
  - name: Fitness (human dev)
    value: '0.767'
    context: Winner; frozen baseline 0.660
  - name: Unique genomes
    value: '341'
    context: 40 × 20 budget, about 18 minutes

reflection: >-
  The honest result is that most of the search was unnecessary: the final
  winner first appeared in generation 1, and nineteen more generations moved
  the generated-dev best by 0.0004. The protocol still earned its keep: the
  baseline was frozen, the test split was scored once, and a second run with
  the same seed reproduced all 341 genomes, but the next version should spend
  the budget on a wider genome, not more generations. Chunking, reranking and
  query expansion were out of scope, so this is an optimization inside a fixed
  frame, not a finished RAG system.

cover:
  src: /projects/rag-optimization/cover.webp
  alt: The reading room of the Bibliothèque Claire-Martin in Quebec City, with a dark timber roof, Gothic arches and rows of bookshelves.
  caption: The project retrieves from four documentation corpora; the cover is a library, not a screenshot. Bibliothèque Claire-Martin, Quebec City. Photograph by Wilfredo Rodríguez, CC0.

gallery:
  - src: /projects/rag-optimization/learning-curve.webp
    alt: Official learning curve from the defense deck, showing best and mean fitness by generation.
    caption: From the defense deck. The official 40 × 20 run. The winner appears at generation 1, and a second run with the same seed reproduced the curve.
  - src: /projects/rag-optimization/baseline-vs-winner.webp
    alt: Defense slide comparing the baseline and the GA winner on human-dev nDCG@10, recall@5, fitness and context tokens.
    caption: From the defense deck. The winner on human dev, with the same token budget as the baseline. The one-shot human-test scores are in the metrics above.
  - src: /projects/rag-optimization/pipeline.webp
    alt: Defense slide showing the question going through dense and BM25 retrieval, RRF merge, top-k passages and a fixed Qwen3 model.
    caption: From the defense deck. The retrieval path. The genetic search varies the three retrieval genes; the prompt and model stay fixed.

repos:
  - label: GitHub repository
    url: https://github.com/S4afou/rag-optimization-genetic-algorithms
    status: published

featured: true
order: 1
---
