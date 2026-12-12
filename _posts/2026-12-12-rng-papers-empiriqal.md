---
published: false
title: "Seed 42: Do Papers with Made-Up Numbers Look Less Trustworthy?"
layout: post
author: Bradley C. Love
image: /images/blog/empiriqal-splash.png
comments: false
mathjax: false
---

Two days ago, [Blacklight](https://blacklight.science/posts/papers-report-rng-data/) published a list of 500 papers whose data contain the output of a random number generator. These numbers are not described as simulations. They are presented as measurements. The list covers 136 journals. Nature Communications has the most papers on it (168), followed by PLOS One, Nature, PeerJ, Communications Biology and Scientific Reports. Some of these papers have been cited hundreds of times. None has a retraction or an editorial notice.

## How do you catch a random number?

The trick is simple. Computers can't make true randomness. A random number generator starts from a number called a seed and produces a fixed stream of numbers. The same seed always gives the same stream. People who need random-looking numbers in a hurry tend to use a few common generators with a few common seeds. For example, `np.random.seed(42)` is in countless Python tutorials. Blacklight's software took the source data deposited with more than a million papers and checked them against the streams that common generators produce from common seeds.

Here are two examples from their post. In a 2026 PLOS One paper, the oxygen uptake of 15 athletes in a 3000 m time trial is exactly `3.58 + 0.25 * np.random.randn(15)` with seed 42. Blacklight puts the chance of a match this close by accident at around 1 in 10<sup>200</sup>. In a 2021 Nature paper, a histogram of 78 "direction angles" supports a claim about how dying cells move. The source data match MATLAB's default normal generator: draw 1,236 numbers, keep the last 78, multiply by 30 and round to four decimals. All 78 values match.

After setting aside legitimate uses (described simulations, jitter added to plots, imputation in proteomics), Blacklight says it found thousands of cases, and that the 500 on the list are the tip of the iceberg. The scan only catches common generators with common seeds, and only in papers whose raw data are deposited. Blacklight estimates that over 1% of empirical papers have this problem. It also reports that the rate has doubled in the past year, which it puts down to AI tools making fabrication easier. Blacklight is careful to say it makes no claims about intent. Some of these numbers may be placeholders that were never replaced, or simulations whose description was left out. But a placeholder that ends up as a published figure supporting a published claim is still a problem, and in many of these cases fabrication is hard to explain away.

## Could a replication forecaster see it?

I recently built [EmpiriQal](https://empiriqal.ai/), which gives the probability that a scientific finding will replicate. It grew out of [my work](https://doi.org/10.31222/osf.io/dntmq_v1) showing that large language models predict which studies replicate about as well as expert forecasters and prediction markets (see my [previous post](/blog/come-clean-you-rode-the-horse)). You give it a paper. It extracts the main claim and the statistics behind it, then estimates how likely that claim is to replicate, given the reported evidence and how plausible the result is in light of the wider literature.

EmpiriQal was not designed to catch fraud. It never sees the raw data, so it can't spot a seed-42 stream. It reads the abstract, the claim and the statistic reported for it, nothing more. So can it pick up the signal by other means? That is an open question, and an interesting one. Do people who fake data also do work that looks less trustworthy? That would fit if they chase shaky hypotheses, the kind that might need faked data to come out right.

## The study

EmpiriQal needs the full paper, so the study uses open-access papers only, both the flagged papers and their controls. I took Blacklight's list and, for every flagged paper, found a control: the most similar open-access research article (by semantic search on title and abstract) in the same journal, published close in time and not itself on the list. "Close in time" meant within 30 days. Where no control was found, I widened the window to 90 days, and then to a year.

Each paper went through EmpiriQal exactly as an uploaded PDF does. The main claim was extracted and scored. An important caveat: the claim scored is the one EmpiriQal extracts as the paper's main finding, not necessarily the one that rests on the generated numbers. The same is true for the control paper. So this is not a test of whether EmpiriQal flags the fabricated result itself. It tests whether papers with RNG data look weaker overall.

The study had a useful side effect. Many flagged papers are in materials science, devices and chemistry. These papers report results as fold changes or means with error bars, without statistical tests. EmpiriQal's extraction was dropping most of them because it found no "significant" claim. I widened the rule to accept a clear numerical comparison against a baseline or control, and checked that it still rejects null results and essays. That fix is now live on the site, so the study improved the product along the way.

## Results

305 pairs had a scored claim on both sides. The rest dropped out, mostly because the publisher served a web page instead of a PDF. Some had no control at all: no similar open-access article appeared in the same journal within a year.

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
| Other journals (128 on the list, 47 in the analysis) | 210 | 69 |
| **Total** | **500** | **305** |

Most of Nature's papers are behind a paywall, so only 2 of its 20 could be used.

The papers cover a wide range of research. OpenAlex, an open catalogue of scholarly work, assigns each paper a domain. Of all 500 papers on Blacklight's list, 162 are in the life sciences, 156 in the health sciences, 151 in the physical sciences and 28 in the social sciences (3 are unclassified). The 305 flagged papers in the analysis have a similar spread (see below). Because each control is the closest match by topic in the same journal, it is usually in the same area: the same OpenAlex domain in 251 of 305 pairs (82%), and the same field in 193 (63%).

Papers on Blacklight's list got a median replication probability of 64%, compared with 72% for their matched controls. The means are closer: 59.8% vs 63.1%, a difference of 3.2 percentage points (95% CI 0.4 to 6.1), paired t(304) = −2.24, p = .026. A Wilcoxon signed-rank test (p = .023) and a simple sign test agree: the flagged paper scored lower in 168 pairs and higher in 128 (p = .023).

So the effect is reliable but weak (d<sub>z</sub> = −0.13). It points the same way in Nature Communications (151 pairs, −3.7 points, paired t(150) = −1.94, p = .055) and in the other journals together (154 pairs, −2.8 points, t(153) = −1.29, p = .20). Neither half is significant alone, as you'd expect with an effect this small.

## Exploratory: which areas drive it?

I did not plan this breakdown in advance, so treat it as a lead for future work, not a finding.

**Version A: OpenAlex's classification.** By domain:

| Domain | Pairs | Flagged mean | Control mean | Difference | Flagged median | Control median | Paired t-test |
|---|---|---|---|---|---|---|---|
| Physical sciences | 97 (32%) | 62.6% | 64.3% | −1.7 | 71% | 72% | t(96) = −0.64, p = .52 |
| Health sciences | 95 (31%) | 57.8% | 63.2% | −5.4 | 59% | 73% | t(94) = −1.91, p = .059 |
| Life sciences | 91 (30%) | 57.6% | 62.1% | −4.5 | 54% | 72% | t(90) = −1.97, p = .052 |
| Social sciences | 22 (7%) | 65.1% | 60.7% | +4.4 | 75% | 70% | t(21) = 0.83, p = .42 |

By field (fields with at least 10 pairs):

| Field | Pairs | Difference | Paired t-test |
|---|---|---|---|
| Medicine | 81 | −3.4 | t(80) = −1.15, p = .26 |
| Biochemistry, genetics and molecular biology | 54 | −0.7 | t(53) = −0.26, p = .80 |
| Engineering | 37 | +3.5 | t(36) = 0.86, p = .40 |
| Neuroscience | 20 | −10.5 | t(19) = −2.46, p = .024 |
| Environmental science | 14 | +4.6 | t(13) = 0.71, p = .49 |
| Materials science | 14 | −4.9 | t(13) = −0.78, p = .45 |
| Computer science | 14 | −11.1 | t(13) = −1.38, p = .19 |
| Health professions | 12 | −16.3 | t(11) = −1.89, p = .085 |
| Psychology | 10 | +9.7 | t(9) = 1.33, p = .22 |

The gap is in the health and life sciences, where flagged papers have medians about 14 to 18 points below their controls. The physical sciences show almost none, and the small social-science group goes the other way.

**Version B: my own classification**, made by reading each flagged paper's title and journal. It puts sports, exercise and rehabilitation studies under medicine and health, and machine learning under computing:

| Area | Pairs | Flagged mean | Control mean | Difference | Flagged median | Control median | Paired t-test |
|---|---|---|---|---|---|---|---|
| Life sciences (cell and molecular biology, neuroscience, genetics, immunology, microbiology, plants) | 121 (40%) | 57.8% | 60.0% | −2.2 | 54% | 61% | t(120) = −1.01, p = .31 |
| Physical sciences, engineering and computing (catalysis, materials, devices, photonics, machine learning) | 88 (29%) | 62.5% | 63.8% | −1.3 | 71% | 71% | t(87) = −0.47, p = .64 |
| Medicine and health (clinical studies, rehabilitation, sports and exercise science, public health) | 73 (24%) | 58.4% | 68.2% | −9.8 | 61% | 81% | t(72) = −3.21, p = .002 |
| Psychology and social sciences | 23 (8%) | 64.4% | 59.8% | +4.7 | 77% | 64% | t(22) = 0.90, p = .38 |

On this sorting, the gap is concentrated in medicine and health: flagged papers score almost 10 points below their controls, with a 20-point gap in medians.

## What it means

A tool that never sees the data and wasn't built to find fraud still separates papers with fabricated numbers from their nearest neighbors, a little. The claims in these papers look less likely to replicate, judged only by their reported statistics and their fit with the literature. That is modest evidence for the idea that people who fabricate data also tend to make claims that are harder to believe in the first place. It is also outside evidence that EmpiriQal's scores measure something real.

To be clear about the limits: the effect is far too small to flag any single paper, and nobody should be accused because of a replication score. Detecting fabrication takes the kind of forensic work Blacklight did. But the two approaches complement each other. Forensics catches the needle. Forecasting tells you which parts of the haystack deserve a closer look.

<p class="post-tags">#MetaScience #ReplicationCrisis #ResearchIntegrity #AIforScience #FutureOfScience</p>
