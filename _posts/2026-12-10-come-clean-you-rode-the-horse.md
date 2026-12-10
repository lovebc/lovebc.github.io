---
published: true
title: "Come Clean: You Rode the Horse"
layout: post
author: Bradley C. Love
image: /images/blog/come-clean-horse.jpg
comments: false
mathjax: false
---

It's 1875 and you're in the Old West. Imagine traveling the one hundred miles from Wagon Mound to Santa Fe. If someone asked you how you completed the journey in a day, it would be absurd to say you walked yourself. This is the situation we are in with AI use. Just come clean: you rode the horse. I'll argue there is no shame in being an AI equestrian, and that it would be foolish to remain a dusty pedestrian with holes in your boots and a lot to say about the dignity of walking.

Recently, I have experienced how rapidly computational science is changing. Previously, I organized the BrainGPT project with many volunteers from around the world, and after several months of hard work, we showed [LLMs can predict neuroscience results better than neuroscientists](https://www.nature.com/articles/s41562-024-02046-9). The project was led by [Xiaoliang Luo](https://don-tpanic.github.io/website/), who is now working in AI Safety.

In late October, a few days before a trip to China, I decided to try out whether LLMs can forecast which studies would replicate (i.e., which ones you should trust), using the [SCORE dataset](https://www.cos.io/score) as a testbed. What took months before took days, plus a week of follow-up to complete the project. I had been using LLMs for a while, including for coding assistance, but my mind was blown when I ran Claude Code locally on my Nvidia DGX Spark, giving it full access to my GitHub repo and making calls to Google Cloud for larger jobs. It was like Claude was unshackled, free in its native environment. Using this tool appropriately was a game changer. A one-person team with Claude Code, a single Nvidia box (see figure), and support from Google for Startups accomplished quickly what, until recently, would have taken 20 people about 7 months to complete.

<figure class="fig">
<div class="fig-row">
<img src="{{ site.baseurl }}/images/blog/claude-betty-shannon.jpg" alt="Black-and-white photo of Claude and Betty Shannon" title="Figure 1" style="flex: 1.498">
<img src="{{ site.baseurl }}/images/blog/betty-dgx-spark.jpg" alt="The Nvidia DGX Spark computer named Betty, on a wire shelf" title="Figure 1" style="flex: 0.75">
</div>
<figcaption>
  <div class="inner-caption centered">
  <b>Figure 1: My Nvidia box is named in honor of Betty Shannon, who helped Claude Shannon, the namesake of Anthropic's Claude, in his work.</b>
  </div>
</figcaption>
</figure>

In Beijing, I had the pleasure of speaking at ["The Human Mind and Society in the AI Era,"](https://natureconferences.streamgo.live/the-human-mind-and-society-in-the-ai-era/agenda) co-organized by Peking University and Nature, where I presented early results. The audience asked great questions, and the interest from the room, including from a journal in attendance, inspired me to finish the work and submit for publication. Using data from the SCORE replication project, I found that the models compare favorably with expert forecasters and prediction markets, and they do it through generic pattern recognition rather than reasoning.

To make the point that things have changed, I deliberately wrote this paper, now under review, as a single author, since the aforementioned project took many people months of hard work to complete. The nature of doing science is forever changed.

<figure class="fig fig-wide">
<a href="https://doi.org/10.31222/osf.io/dntmq_v1"><img src="{{ site.baseurl }}/images/blog/replication-method.png" alt="Method diagram: a fixed prompt template with one claim's abstract, tested claim and original finding is given to a language model, with reasoning off or on. The model answers yes or no plus a probability, giving two readouts: a token score, p(yes) divided by p(yes) plus p(no), and a stated score, the probability the model writes divided by 100." title="Figure 2" class="u-max-full-width centered"></a>
<figcaption>
  <div class="inner-caption centered">
  <b>Figure 2: A ridiculously simple prompting approach yields replication predictions that are better than human experts. See paper for more:</b> Love, B. C. (2026). Large language models predict which studies replicate by pattern recognition. <i>MetaArXiv</i>. <a href="https://doi.org/10.31222/osf.io/dntmq_v1">https://doi.org/10.31222/osf.io/dntmq_v1</a> (also at <a href="https://zenodo.org/records/4383262">Zenodo</a>)
  </div>
</figcaption>
</figure>

The same goes for a company I formed, [EmpiriQal](https://empiriqal.ai/), which seeks to change how science is produced and consumed. Rather than raise funds to develop a first product, I just built it myself, and now I will turn my attention to raising funds to build the big app: forecasting all possible outcomes for any scientific experiment with calibrated probabilities. Check out what's there if you want to know the probability that a scientific study will replicate (i.e., can be trusted and built upon) in any area of research. Upload a paper and get a replication probability with an explanation (plus other goodies!). Example judgments are shown in the figure below.

<figure class="fig">
<a href="https://empiriqal.ai/"><img src="{{ site.baseurl }}/images/blog/empiriqal-splash.png" alt="The EmpiriQal home page, showing replication forecasts for four widely cited findings" title="Figure 3" class="u-max-full-width centered fig-screenshot"></a>
<figcaption>
  <div class="inner-caption centered">
  <b>Figure 3: Will this finding replicate? Give EmpiriQal any paper or claim and get back a replication probability, with the evidence for and against. Shown are real reports on four widely cited findings. </b>
  </div>
</figcaption>
</figure>

What does this mean for scientific collaboration and building products? My thinking has changed. While I of course value technical people, so much friction is reduced with coding agents properly used. It's like having your own team. And it's not just former professors who backed away from hands-on coding over the years (I put my time in on 68000 assembly; cut me some slack). I hear the same thing from legit hackers. I now could see hiring a way broader array of people, including people primarily with soft skills.

I also wonder if there is a strange logic, like it's easier to do a project alone (with input and discussion from colleagues; presenting and feedback are still vital) to reduce implementation friction and coordination challenges. I wonder if we are heading toward a world where one person who knows what needs to be done and has the vision is better than 2, 3, or 4 people. Maybe the benefits don't accrue until there are 5 great people in sync, unless the overall task can be neatly divided and is modular, which is usually not the case when things are developing in flux. In the meantime, before I get my posse (funders, step up!), I will fearlessly work on git's main branch :-)

So, back to the horse. You still needed to learn to ride the horse, take care of the horse, and know where you were going. It was your journey, but in no way did you walk a hundred miles in a day. Come clean and be proud of what you accomplished. That is what I am doing with [this paper](https://doi.org/10.31222/osf.io/dntmq_v1) and [my current product offering](https://empiriqal.ai/).

<figure class="fig">
<img src="{{ site.baseurl }}/images/blog/come-clean-horse.jpg" alt="A smiling cowboy in a blue fringed shirt waves from a rearing horse beside a windmill in the desert" title="Figure 4" class="u-max-full-width centered">
<figcaption>
  <div class="inner-caption centered">
  <b>Figure 4: Pushing to main, Santa Fe Trail edition. Commit message: "walked here."</b>
  </div>
</figcaption>
</figure>

<p class="post-tags">#MetaScience #ReplicationCrisis #AIforScience #AI4S #ClaudeCode #FutureOfScience</p>