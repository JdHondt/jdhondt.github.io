---
title: "Synthetic data that keeps the correlations: Generative Correlation Manifolds"
date: 2026-12-02
header:
  teaser: blog/gcm-synthetic-data-higher-order-correlations/orders-of-correlation.png
permalink: /blog/gcm-synthetic-data-higher-order-correlations/
excerpt: "How to generate synthetic data whose pairwise and higher-order Pearson correlations match a source dataset, with one Cholesky decomposition."
tags:
  - correlation
  - synthetic data
  - data mining
---

**TL;DR.** Most synthetic data generators are evaluated on means, variances, and sometimes pairwise correlations. But real-world systems often depend on relationships among three or more variables. A generator can match simple summary statistics while losing these deeper connections. Generative Correlation Manifolds (GCM) is a lightweight method from our 2025 white paper. For z-normalized data, all higher-order Pearson correlations are deterministic functions of the pairwise correlation matrix. If you reproduce that pairwise matrix, you reproduce the entire hierarchy. GCM does this with a single Cholesky decomposition and no training. This post explains the core idea, outlines the four steps, shares the code, and is clear about what the paper does and does not show.

## Why summary statistics are not enough

Imagine three variables: a gene (A), a lifestyle factor (B), and a health outcome (C). If we only look at pairs, A and C might seem weakly linked, and the same goes for B and C. However, the health risk might only become significant when both A and B are present at the same time. This is a **higher-order correlation**: a relationship that involves a group of three or more variables jointly, which pairwise correlations can hide. This is the same kind of structure that [Correlation Detective](/blog/multivariate-correlations-correlation-detective/) searches for in real datasets.

<figure>
  <a href="/images/blog/gcm-synthetic-data-higher-order-correlations/orders-of-correlation.png" target="_blank" rel="noopener"><img src="/images/blog/gcm-synthetic-data-higher-order-correlations/orders-of-correlation.png" alt="Two diagrams of three variables A, B and C. Left, titled pairwise correlations (2nd-order): three blue edges between the pairs. Right, titled 3rd-order correlation: one shaded triangle covering all three variables." style="width:70%;display:block;margin:0 auto"></a>
  <figcaption>Orders of correlation. A pairwise correlation relates two variables at a time. A higher-order correlation relates a whole group jointly. (Figure 1 of the paper; click to enlarge.)</figcaption>
</figure>

The paper focuses on how we validate synthetic data. If we only evaluate a generator using aggregate statistics like means and variances, it can look successful and still miss these group relationships. A model trained on such data learns a flawed picture of the problem, and the paper expects this gap to hurt performance on real-world data. The paper points to finance (such as cascading correlations during market crises), biology (gene regulation networks), and social networks as domains where these structures matter.

The paper highlights existing approaches and their limitations:

- **GANs and VAEs, and transformer-based generators.** While they can generate realistic data, they offer no mathematical guarantees that they will preserve relationships between features, including higher-order ones.
- **Copula-based methods.** Some can theoretically preserve the entire correlation structure, but they often become computationally intractable in high dimensions and require complex parameter estimation.
- **SMOTE and ADASYN.** These methods focus on balancing classes rather than preserving relationships among features.

## The idea: the pairwise matrix is the blueprint

I will keep this to Pearson correlation, which is the scope of the paper. The core insight comes from our earlier work on multivariate correlations: for z-normalized data, higher-order correlations do not contain new information. Instead, they are deterministic functions of the pairwise correlations.

Consider the **multipole** correlation, which measures how close a group of vectors is to being linearly dependent. For a group X of z-normalized vectors, this value equals one minus the smallest eigenvalue of their pairwise correlation matrix (Lemma 1 in the appendix, a result originally from Agrawal et al.). This means that once you know the pairwise correlations of a group, you already know its multipole correlation. No other details about the data are needed.

This insight flips the generation problem on its head. Instead of trying to learn a complex joint distribution and hoping it preserves group relationships, we can start directly with the pairwise correlation matrix of the source data and ensure the synthetic data matches it. The paper refers to this matrix as the relational blueprint of the data, and the set of datasets sharing this blueprint as a "manifold", which gives the method its name.

## How it works

GCM consists of four straightforward steps (Section 4), building on the classic approach for generating correlated random variables.

<figure>
  <a href="/images/blog/gcm-synthetic-data-higher-order-correlations/pipeline.png" target="_blank" rel="noopener"><img src="/images/blog/gcm-synthetic-data-higher-order-correlations/pipeline.png" alt="Four boxes in a row joined by arrows. 1 Blueprint: source data D to correlation matrix C. 2 Decompose: Cholesky, C equals L L transpose. 3 Generate: Z, independent standard normal noise. 4 Transform: S equals Z L, then z-normalize each column." style="width:100%"></a>
  <figcaption>The four GCM steps. (Redrawn from the process description in Section 4 of the paper; click to enlarge.)</figcaption>
</figure>

1. **Blueprint.** Compute the pairwise correlation matrix C of the source dataset.
2. **Decompose.** Calculate the Cholesky decomposition C = L Lᵀ, where L is a lower triangular matrix.
3. **Generate.** Draw a matrix Z of independent standard normal random variables.
4. **Transform.** Compute S = Z L, and then z-normalize each column of S.

The final z-normalization step does not affect the correlations, because Pearson correlation is invariant under linear rescaling by a positive factor. This step is what puts S in the form the higher-order result needs (Appendix A.4.2).

**One caveat from the proof, stated in the paper itself.** The expected correlation matrix of S is equal to C, meaning S matches the target correlation structure "as the number of generated samples approaches infinity" (Appendix A.4.1). For any finite sample size, the empirical correlations of S will scatter around C. Because the paper does not quantify this variance and reports no experiments, you should verify the correlation matrix of your generated data rather than assuming it is a perfect match.

**Cost.** The Cholesky decomposition requires O(n³) operations for n variables, while generating m samples takes O(m · n²) operations. The paper notes that this cost is not trivial for very high-dimensional datasets. However, the method is non-iterative: once you compute the correlation matrix, generating new data requires only a single pass with no training loop.

## What the paper shows, and what it does not

This is a short white paper. It provides:

- A theorem and proof showing that, for z-normalized data, generating samples using the Cholesky factor of the pairwise correlation matrix preserves the same k-th order Pearson correlation structure as the source data, for all k up to the total number of dimensions.
- The algorithm and its computational complexity.
- Potential use cases and a call for collaboration.

The paper does not include experimental comparisons against GANs, VAEs, or copulas, nor does it provide runtime benchmarks or a privacy analysis. The conclusion itself notes that further research is required to fully understand the method's capabilities and limitations. Consequently, this post does not include a results table because there are no empirical results to report.

## When to use it, and when not to

- **Use it when the correlation structure is your primary concern.** Typical applications include stress-testing models with realistic multivariate inputs, augmenting small datasets, generating test data from a custom correlation matrix, and sharing proxy datasets (as outlined in the paper's use cases in Section 5).
- **Do not expect to capture relationships beyond Pearson correlation.** The paper notes that other multivariate dependencies, such as mutual information, non-linear relationships, or tensor-based structures, are out of scope. Preserving these structures is left for future work.
- **The marginal distributions come from the noise.** Step 3 draws standard normal values. The paper's mathematical guarantees apply only to correlations, making no claims about reproducing the shape of each individual variable's distribution. Do not assume that skewed or heavy-tailed variables will retain those shapes, and make sure to verify the marginal distributions if they are important for your application.
- **Evaluate privacy separately.** Although the paper lists privacy-preserving data sharing as a potential use case, it does not analyze what the correlation matrix itself might reveal about the source data. If your goal is to share sensitive information safely, you will need to conduct a separate privacy review.
- **Very wide datasets will be computationally expensive.** The O(n³) Cholesky decomposition step becomes a bottleneck when the number of variables, n, is very large.

## Running it

The code is available on GitHub and PyPI (`pip install gcm-syn`). The Python class supports the two main workflows described in the repository's README: mimicking an existing dataset, or generating a new dataset from a custom correlation matrix.

```python
import numpy as np
from gcm import GCM

# Mimic an existing dataset: here a 3-variable Gaussian sample stands in for your data.
cov = [[1.0, 0.8, 0.3],
       [0.8, 1.0, 0.6],
       [0.3, 0.6, 1.0]]
source_data = np.random.multivariate_normal([0, 0, 0], cov, 1000)

gcm = GCM()                 # preserve_stats=True: also match each column's mean and std
gcm.fit(source_data)
synthetic_data = gcm.sample(num_samples=500)

# Always compare the two matrices on your own data and sample size.
print(np.corrcoef(source_data, rowvar=False))
print(np.corrcoef(synthetic_data, rowvar=False))
```

To generate data from a specific correlation matrix instead, call `gcm.fit_from_correlation(target_corr)` with your target matrix, then call `sample` as shown above. If you initialize with `GCM(preserve_stats=False)`, the generated output remains standardized with a mean of 0 and a standard deviation of 1.

## Links

- Publication page: [Generative Correlation Manifolds](/publication/gcm_whitepaper_2025)
- White paper: [arXiv:2510.21610](https://arxiv.org/abs/2510.21610) ([PDF](/files/gcm_whitepaper.pdf))
- Code: [github.com/JdHondt/gcm](https://github.com/JdHondt/gcm)
- Background: The higher-order correlations that GCM preserves are the same ones targeted by [Correlation Detective](/publication/cd_journal_2024). GCM generates data that maintains these relationships, while Correlation Detective is designed to find them.

## Cite this

{% raw %}
```bibtex
@misc{dhondt2025gcm,
  author        = {d'Hondt, Jens E. and Punter, Wieger R. and Papapetrou, Odysseas},
  title         = {Generative Correlation Manifolds: Generating Synthetic Data with Preserved Higher-Order Correlations},
  year          = {2025},
  eprint        = {2510.21610},
  archivePrefix = {arXiv},
  doi           = {10.48550/arXiv.2510.21610}
}
```
{% endraw %}