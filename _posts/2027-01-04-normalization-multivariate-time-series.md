---
title: "Should you normalize multivariate time series before computing distances?"
date: 2027-01-04
header:
  teaser: blog/normalization-multivariate-time-series/zscore-ranks.png
permalink: /blog/normalization-multivariate-time-series/
excerpt: "Per-channel z-score is the default preprocessing step for multivariate time series, but in our SIGMOD 2025 study not normalizing at all ranked first. What changes when a series has many channels, and what to do about it."
tags:
  - time series
  - distance measures
  - similarity search
---

**TL;DR.** When dealing with multiple channels, normalizing your data is actually two decisions: choosing a formula, and deciding whether to calculate its statistics per channel or across all channels at once. In our SIGMOD 2025 study (evaluating 13 normalizations on 30 datasets using 1-nearest-neighbor classification), the standard choice of per-channel z-score ranked 12th out of 14 options, while not normalizing at all came in first. However, no single normalization was statistically significantly better than the others. My take is that the formulas we tested were originally designed for single series, which is where future improvements should focus. Our [first post on this study](/blog/distance-measures-multivariate-time-series/) covered the main findings. This post focuses on normalization: the options, the results across different families of measures, and what we can conclude. I coauthored this paper with Haojun Li, Fan Yang, Odysseas Papapetrou, and John Paparrizos.

## Why normalize at all

Our paper highlights two classic examples. Two stocks might follow similar price patterns but trade at different volumes, which is a difference in **scale**. Similarly, two recordings of the same song might be played in different octaves, representing a difference in **offset**. In both scenarios, comparing raw values yields a large distance despite the identical underlying pattern. Normalization aims to remove these differences before comparison.

For a single time series, researchers have proposed many normalization methods. Our study evaluates eight of them: z-score, min-max, mean, median, unit-length, adaptive scaling, sigmoid, and hyperbolic tangent, alongside "Nonorm" (leaving the data raw). For a long time, z-score was considered the best choice for single series. However, Paparrizos et al. showed this was a misconception for univariate data. We wanted to see if the same holds true when a series has multiple channels. Previously, multivariate distance research had, at most, only tried per-channel z-score.

## What changes with more than one channel

A multivariate series contains multiple channels, which are often recorded by different sensors or devices. This setup introduces a question that never arises with a single series: where should we calculate our statistics? The paper defines two **channel-dependency models** that apply to normalization in the same way they apply to distance measures:

- **Channel-independent (suffix -I).** Treat each channel as an independent series. For example, Z-score-I calculates a separate mean and standard deviation for each individual channel.
- **Channel-dependent (suffix -D).** Treat all channels as a single entity and calculate statistics across the entire dataset. Z-score-D computes a single global mean and standard deviation, then uses these two values to scale every channel.

<figure>
  <a href="/images/blog/normalization-multivariate-time-series/channel-normalization.png" target="_blank" rel="noopener"><img src="/images/blog/normalization-multivariate-time-series/channel-normalization.png" alt="Three line charts of the same two synthetic channels. Left, raw: channel 1 is a small wave around 0, channel 2 is a larger wave between about 12 and 29. Middle, per-channel z-score: both channels have the same amplitude and are centered on 0. Right, z-score over all channels: channel 2 keeps a much larger amplitude and offset than channel 1, which is nearly flat." style="width:100%"></a>
  <figcaption>The same two channels under the two models. Per-channel z-score puts both on the same scale, so the difference in size between channels is gone. Z-score over all channels keeps it. (Illustration with synthetic data; click to enlarge.)</figcaption>
</figure>

This distinction matters. As the paper points out, when channels have different scales, distance calculations can become biased toward the channels with the largest values. While per-channel scaling eliminates this bias, it also discards any information contained in the relative sizes of the channels. Whether that relative information is valuable depends on your dataset.

Note that not every formula supports both approaches. Only five methods have a channel-dependent version: z-score, min-max, mean, median, and unit-length. Other formulas, like sigmoid, have no statistics to share across channels, making them inherently channel-independent (this also applies to hyperbolic tangent and adaptive scaling). Combining both models yields 8 channel-independent and 5 channel-dependent variants. Along with Nonorm, this gives us the 14 options evaluated in our study.

## What the study found

We evaluated these options on the 30 datasets in the UEA archive using a 1-nearest-neighbor classifier across all the distance measures in our study. The paper ranks the 14 options overall and within each family of measures (lock-step, sliding, elastic, kernel, feature-based, model-based, and embedding).

<figure>
  <a href="/images/blog/normalization-multivariate-time-series/zscore-ranks.png" target="_blank" rel="noopener"><img src="/images/blog/normalization-multivariate-time-series/zscore-ranks.png" alt="Dot chart of ranks from 1 (best) to 14 for three of the 14 normalization options, in each measure family and overall. Nonorm ranks 4, 2, 2, 7, 1, 3, 1 for lock-step, sliding, elastic, kernel, feature, model and embedding, and 1 overall. Z-score-I ranks 12, 11, 4, 8, 13, 14, 9 and 12 overall. Z-score-D ranks 7, 4, 1, 1, 5, 10, 5 and 2 overall." style="width:100%"></a>
  <figcaption>Three of the 14 options per measure family, read off the meta-ranking table in the paper. Lower is better. Per-channel z-score (Z-score-I) sits in the bottom half for six of the seven families, and not normalizing (Nonorm) is in the top four for all but kernel measures. (Redrawn from Figure 4a of the paper; the full table has all 14 rows. Click to enlarge.)</figcaption>
</figure>

Here are my main takeaways, with explicit notes on which claims come directly from the paper:

- **Per-channel z-score is consistently weak.** It ranks 12th overall and lands in 8th place or lower for every family except elastic measures (as stated in the paper). In the ranking table, it comes in last (14th) for model-based measures, 13th for feature-based, and 12th for lock-step measures.
- **Not normalizing is hard to beat.** Nonorm ranks first overall and lands in the top four for every family except kernel measures (as stated in the paper). The paper notes that this aligns with previous studies on the UEA archive, meaning it is not just a quirk of our experimental setup.
- **Channel-dependent z-score does better, but the picture is mixed.** This is my own reading of the table rather than an official claim from the paper. Z-score-D ranks 2nd overall and 1st for both elastic and kernel measures, yet it drops to 10th place for model-based measures.
- **The differences are not statistically significant.** According to the Friedman-Nemenyi test, no single method or group of methods performed significantly better than the others, whether overall or within any specific family. This means any rank differences in the chart above represent general trends rather than definitive proof.

## Is it the information the normalization throws away?

Earlier studies suggested that the scale and variance of individual channels help distinguish between classes, and that normalization inadvertently discards this useful signal. This is a reasonable hypothesis, and it implies that channel-dependent normalization, which preserves the relative scale between channels, should clearly beat Nonorm.

However, it does not. The paper reports that channel-dependent normalizations fail to show any statistically significant improvement over Nonorm. We conclude that losing channel-specific information is not the only issue. Instead, the normalization methods themselves, which were originally designed for single series, might be ill-suited for multivariate data. The paper highlights the need for new normalization techniques designed specifically for multivariate series, but it does not propose or test any, leaving this as an open research direction rather than a resolved finding.

## What I would do with this

- **Start without normalization.** For the classification tasks we evaluated, keeping the raw data is the baseline to beat. The paper uses Nonorm as its default for the rest of the analysis, including the recommendations detailed in our [first post](/blog/distance-measures-multivariate-time-series/).
- **If you do normalize, treat the channel model as a choice, not a default.** Z-score-D preserves relative channel scales and performed better than Z-score-I in our ranking table. You should test it against Nonorm on your specific dataset.
- **Do not pick by family from this table alone.** The family-level ranks represent results from a single study without statistically significant differences to back them up.
- **Know which formulas offer the choice.** Keep in mind that sigmoid, hyperbolic tangent, and adaptive scaling only exist in channel-independent versions.
- **Parameters were tuned across normalizations.** The paper notes that the optimal parameter values remained quite consistent across different normalization methods, meaning the rankings are not just an artifact of using a single fixed parameter setting.

## When these results may not carry over

- **Task.** Our normalization comparison is on classification using a 1-nearest-neighbor classifier. The paper uses Nonorm as the default for all subsequent analyses and does not repeat this comparison for clustering or anomaly detection tasks.
- **Data.** We used the UEA archive, which consists of 30 datasets resampled to equal length with missing values imputed via linear interpolation, following the original archive guidelines. Datasets that use different preprocessing steps, or where unequal channel scales matter to the task, might yield different results.
- **Tasks where the distortion is the signal**, such as anomaly detection. In these scenarios, the paper recommends choosing a distance measure that does not correct for distortions. For more details, see our [first post](/blog/distance-measures-multivariate-time-series/).
- **Distances other than the 30 measures in the study** were not evaluated.

## Links

- Paper page: [A Structured Study of Multivariate Time-Series Distance Measures](/publication/sigmod_2025), SIGMOD 2025, [doi:10.1145/3725258](https://doi.org/10.1145/3725258). You can find the normalization analysis in Section 5.1.1.
- Code and results: [github.com/TheDatumOrg/MTSDistEval](https://github.com/TheDatumOrg/MTSDistEval)
- Previous post on the same study: [Which distance measure should you use for multivariate time series?](/blog/distance-measures-multivariate-time-series/)

## Cite this

{% raw %}
```bibtex
@article{dhondt2025structured,
  author    = {d'Hondt, Jens E. and Li, Haojun and Yang, Fan and Papapetrou, Odysseas and Paparrizos, John},
  title     = {A Structured Study of Multivariate Time-Series Distance Measures},
  journal   = {Proceedings of the ACM on Management of Data},
  volume    = {3},
  number    = {3},
  articleno = {121},
  pages     = {1--29},
  year      = {2025},
  month     = jun,
  publisher = {Association for Computing Machinery},
  doi       = {10.1145/3725258}
}
```
{% endraw %}