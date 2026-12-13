---
published: true
title: "Seed 42: Do Papers with Made-Up Numbers Look Less Trustworthy?"
layout: post
author: Bradley C. Love
image: /images/blog/empiriqal-splash.png
comments: false
mathjax: false
---

I always thought data faking was something rare that was becoming rarer. I also thought the affliction was largely confined to social scientists making poppy counterintuitive claims. Both those assertions turn out to be false.


A few days ago, [Blacklight](https://blacklight.science/posts/papers-report-rng-data/) published a list of 500 papers whose data contain the output of a random number generator, which is indicative of the authors generating their own data. These generated numbers are not described as simulations, but as measurements. For example, imagine faking data from a drug study where the cheater assigns the mean to each condition then adds a random number to each participant to create believable variation.

<figure class="fig">
<img src="{{ site.baseurl }}/images/blog/fake-it-unicorn.jpg" alt="A unicorn whose horn is an ice cream cone, with banners reading 'Fake it 'til you make it'" class="u-max-full-width centered">
<figcaption>
  <div class="inner-caption centered">
  Fake it until you make it with a random number generator. Image: <a href="https://spin.atomicobject.com/dont-fake-it-til-you-make-it/">Atomic Object</a>.
  </div>
</figcaption>
</figure>

Blacklight's naughty list covers 136 journals. Nature Communications has the most papers on it (168), followed by PLOS One, Nature, PeerJ, Communications Biology and Scientific Reports. These papers are more prevalent in the Physical sciences, Health sciences, and Life sciences, than the Social sciences. I guess the technical folks in the Physical sciences have mastered their random number generators! Some of these papers have been cited hundreds of times. None has a retraction or an editorial notice.

In this blog, I will review how Blacklight found these irregularities and will consider whether EmpiriQal.ai, which assesses the probability of replication, can differentiate these faked papers from controls. One hypothesis is that people fake data when their hypothesis is implausible. If so, EmpiriQal might pull out this signal even though our platform is decidedly not designed to detect fraud.

## How did Blacklight uncover the random fraudsters?

Computers are deterministic and random numbers are not actually random. Instead, a random number generator starts from a number called a seed and produces a fixed sequence of numbers. The same seed always generates the same sequence. While the seed can be set, many people use a default or common seed. Blacklight's software took the source data deposited with more than a million papers and checked them against the streams that common generators produce from common seeds. Notice this will underestimate fraud from folks that used an uncommon seed or a "random" seed such as one based on the computer's clock.

Here are two examples from their post. In a 2026 PLOS One paper, the oxygen uptake of 15 athletes in a 3000 m time trial is exactly `3.58 + 0.25 * np.random.randn(15)` with seed 42 (a common seed used in Python tutorials, perhaps influenced by the [Hitchhiker's Guide to The Galaxy](https://hitchhikers.fandom.com/wiki/42)). Blacklight puts the chance of a match this close by accident at around 1 in 10<sup>200</sup>. In a 2021 Nature paper, a histogram of 78 "direction angles" supports a claim about how dying cells move. The source data match MATLAB's default normal generator: draw 1,236 numbers, keep the last 78, multiply by 30 and round to four decimals. All 78 values match. So, in addition to being busted for cooking the numbers, we know these authors still use MATLAB.

<figure class="fig">
<img src="{{ site.baseurl }}/images/blog/hitchhikers-42.jpg" alt="'42!' scrawled in charcoal on a pale wall" class="u-max-full-width centered">
<figcaption>
  <div class="inner-caption centered">
  Why 42? See the <a href="https://hitchhikers.fandom.com/wiki/42">Hitchhiker's Guide wiki</a>.
  </div>
</figcaption>
</figure>

After setting aside legitimate uses (described simulations, jitter added to plots, imputation in proteomics), Blacklight says it found thousands of cases, and that the 500 on the list are the tip of the iceberg. The scan only catches common generators with common seeds, and only in papers whose raw data are deposited. Blacklight estimates that over 1% of empirical papers have this problem. It also reports that the rate has doubled in the past year, which it puts down to AI tools making fabrication easier. Blacklight is careful to say it makes no claims about intent. Some of these numbers may be placeholders that were never replaced, or simulations whose description was left out. But a placeholder that ends up as a published figure supporting a published claim is still a problem, and in many of these cases fabrication is hard to explain away.

## Could a replication forecaster see it?

I recently built [EmpiriQal](https://empiriqal.ai/), which gives the probability that a scientific finding will replicate. It grew out of [my work](https://doi.org/10.31222/osf.io/dntmq_v1) showing that large language models predict which studies replicate about as well as expert forecasters and prediction markets (see my [previous post](/blog/come-clean-you-rode-the-horse)). You upload a paper and EmpiriQal extracts the main claim and the statistics behind it. Then, EmpiriQal estimates how likely that claim is to replicate, given the reported evidence and how plausible the result is in light of the wider literature.

<figure class="fig">
<a href="https://empiriqal.ai/"><img src="{{ site.baseurl }}/images/blog/empiriqal-splash.png" alt="The EmpiriQal home page, showing replication forecasts for four widely cited findings" class="u-max-full-width centered fig-screenshot"></a>
<figcaption>
  <div class="inner-caption centered">
  Will this finding replicate? Give EmpiriQal any paper or claim and get back a replication probability, with the evidence for and against. Shown are real reports on four widely cited findings.
  </div>
</figcaption>
</figure>

EmpiriQal was not designed to catch fraud. It never sees the raw data, so it can't spot a seed-42 sequence. It reads the abstract, the claim and the statistic reported for it, nothing more. So can it pick up the signal by other means? That is an open question, and an interesting one. Do people who fake data also do work that appears less trustworthy? That would fit if they chase shaky hypotheses, the kind that might need faked data to succeed.

## The study

EmpiriQal needs the full paper, so the study uses open-access papers only, both the flagged papers and control papers on similar topics published in the same journal within 90 days of the flagged paper. Out of Blacklight's 500 flagged papers, I was able to create 305 pairs of flagged and control papers for the analysis using EmpiriQal.

Each paper went through EmpiriQal exactly as an uploaded PDF does, but using our API. The main claim was extracted and scored. An important caveat: the claim scored is the one EmpiriQal extracts as the paper's main finding, not necessarily the one that rests on the generated numbers. The same is true for the control paper. So this is not a test of whether EmpiriQal flags the fabricated result itself. It tests whether papers with problematic random data look weaker overall.

The 305 pairs come from 55 journals. Nature Communications provides half of them, because it is both the largest source on Blacklight's list and fully open access:

| Journal | On Blacklight's list | Pairs analyzed |
|---|---|---|
| Nature Communications | 168 | 151 |
| PLOS One | 47 | 34 |
| Communications Biology | 14 | 12 |
| Scientific Reports | 12 | 10 |
| Frontiers in Psychology | 10 | 10 |
| Frontiers in Medicine | 10 | 9 |
| Frontiers in Public Health | 9 | 8 |
| Nature | 20 | 2 |
| Other journals | 210 | 69 |
| **Total** | **500** | **305** |


I analyzed a good representation of Blacklight's list with the exception of Nature due to its paywall.

## Results


Papers on Blacklight's list got a median replication probability of 64%, compared with 72% for their matched controls. The means are closer: 59.8% vs 63.1%, a difference of 3.2 percentage points (95% CI 0.4 to 6.1), paired t(304) = −2.24, p = .026. A Wilcoxon signed-rank test (p = .023) and a simple sign test agree: the flagged paper scored lower in 168 pairs and higher in 128 (p = .023). So the effect is reliable but weak (d<sub>z</sub> = −0.13).

**OpenAlex's area classification:** 

| Domain | Pairs | Flagged mean | Control mean | Difference | Flagged median | Control median |
|---|---|---|---|---|---|---|
| Physical sciences | 97 (32%) | 62.6% | 64.3% | −1.7 | 71% | 72% |
| Health sciences | 95 (31%) | 57.8% | 63.2% | −5.4 | 59% | 73% | 
| Life sciences | 91 (30%) | 57.6% | 62.1% | −4.5 | 54% | 72% | 
| Social sciences | 22 (7%) | 65.1% | 60.7% | +4.4 | 75% | 70% | 


Health and life sciences stand out for the gap between flagged and control papers. Surprisingly, the gap in Social Sciences goes opposite the predicted direction, albeit with a small and noisy sample. I am not sure how Blacklight sampled these fields, but it's clear problems exist well outside the Social sciences.


## What it means

A tool that never sees the data and wasn't built to find fraud still separates papers with fabricated numbers from a matched control paper. The claims in the papers that Blacklight flagged look less likely to replicate, judged only by their reported statistics and their fit with the literature. That is modest evidence for the idea that people who fabricate data also tend to make claims that are harder to believe in the first place. It is also outside evidence that EmpiriQal's scores measure something real.

To be clear about the limits: the effect is far too small to flag any single paper, and nobody should ever be accused of wrongdoing because of a replication score. Detecting fabrication takes the kind of forensic work Blacklight did. Of course, EmpiriQal is designed to assess whether work, most of which does not contain randomly generated data, replicates. So, if that's of interest to you, please visit [EmpiriQal.ai](https://empiriqal.ai/) and try out the tool.

<p class="post-tags">#MetaScience #ReplicationCrisis #ResearchIntegrity #AIforScience #AI4S #FutureOfScience</p>
