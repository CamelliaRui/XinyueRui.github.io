---
title: "The Bitter Lesson in Biology"
date: 2026-12-23T12:00:00Z
tags: ["insights", "virtual cells", "active learning"]
excerpt: "What does it mean to scale biology when ground truth is expensive?"
draft: false
---

*What does it mean to scale biology when ground truth is expensive?*

<figure class="feedback-loop">
  <img src="/blog/the-bitter-lesson-in-biology/feedback-loop.webp" width="1774" height="887" alt="A cell culture, a virtual cell, and a laptop running code with three AI agents form a feedback loop." />
  <figcaption>Illustration generated with OpenAI’s image model.</figcaption>
</figure>

This year, we've spent an enormous amount of effort trying to simulate biology. The promise is compelling. If we could predict the outcome of an experiment computationally, we could dramatically reduce the cost of scientific discovery.

But lately, I've been wondering whether we are caught in a paradox.

To eliminate the need for experiments, we need models that generalize beyond the experiments we have already conducted. Yet the biological contexts where we most desperately need generalization are often precisely those where we have collected the least experimental evidence. We are trying to get closer to stimulating responses in human tissues, by collecting data that is closer to human tissue.

Rich Sutton's original *The Bitter Lesson* argues that general-purpose methods capable of leveraging increasing computation historically outperform approaches built around extensive human-engineered knowledge.<sup id="cite-1">[1](#ref-1)</sup>

But there's an interesting distinction between biology and domains where AI has experienced remarkable success.

|  | AI in coding | AI in biology |
| --- | --- | --- |
| Generate a hypothesis | Write a program | Propose a biological mechanism |
| Verify a hypothesis | Execute tests | Conduct experiments |
| Feedback latency | Seconds to minutes | Hours to months |
| Ground truth | Often programmatically verifiable | Frequently noisy and context-dependent |
| Cost of exploration | Relatively low | Potentially substantial |
| Scaling bottleneck | Compute, data, verification | Experimental capacity, data diversity, verification |

## What Is the True Unit of Scaling in Biology?

In language modeling, scaling laws describe performance improvements as model size, data, and compute increase.<sup id="cite-2">[2](#ref-2)</sup> In biological modeling, we have increasingly adopted the number of cells as a proxy for data scale. But cells are not tokens.<sup id="cite-3">[3](#ref-3)</sup>

Empirical evidence supports this distinction: a 2026 *Nature Methods* study evaluating 400 single-cell foundation models across 22.2 million cells found that performance frequently plateaued well before exhausting available data, showing no clear scaling laws for raw cell volume.<sup id="cite-4">[4](#ref-4)</sup>

Instead of measuring performance solely against the number of cells, we could study:

$$
\begin{gathered}
\text{Generalization} = f(\text{Compute},\,\text{Data Volume},\\
\text{Biological Diversity},\,\text{Experimental Design})
\end{gathered}
$$

And an even more interesting quantity:

$$
\begin{gathered}
\text{Scientific value of an experiment}\\
= \frac{\text{Expected information gain}}{\text{Experimental cost}}
\end{gathered}
$$

Instead of measuring performance solely against cell counts, we can evaluate expected information gain relative to experimental cost through the lens of Bayesian active learning:

$$
x^* = \underset{x \in \mathcal{X}}{\arg\max}
\frac{\mathbb{E}_{y \sim p(y \mid x, \mathcal{D})}
\left[D_{\mathrm{KL}}\!\left(p(\theta \mid \mathcal{D}, x, y) \,\Vert\, p(\theta \mid \mathcal{D})\right)\right]}{C(x)}
$$

Here, $\mathcal{D}$ represents our existing biological observations, $x$ a candidate experiment, $y$ its potential outcome, and $\theta$ the underlying biological parameters we seek to understand. $C(x)$ represents the experimental cost.

However, an experiment can be highly informative about a biological system without advancing our specific scientific goals. If our objective is therapeutic discovery, we must optimize for which uncertainty we resolve. Inspired by [Prediction-Oriented Bayesian Active Learning](https://proceedings.mlr.press/v206/bickfordsmith23a.html),<sup id="cite-5">[5](#ref-5)</sup> we formulate a cost-adjusted expected predictive information gain (EPIG) objective:

$$
x^* = \underset{x \in \mathcal{X}}{\arg\max}
\frac{\mathbb{E}_{x_* \sim p_{\mathrm{target}}}
\left[I(Y_x; Y_{x_*} \mid \mathcal{D})\right]}{C(x)}
$$

Here, $p_{\mathrm{target}}$ represents the distribution of disease-relevant biological contexts we ultimately care about. The conditional mutual information measures how much observing the outcome of a proposed experiment is expected to reduce our predictive uncertainty in those contexts.

Here, $p_{\mathrm{target}}$ represents the distribution of target biological contexts. For instance, generating primary immune cell data across diverse disease states yields far greater predictive value for therapeutic targets than generating additional data from an engineered cell line.

Yet a fundamental bottleneck remains: models can be confidently wrong about unobserved biology, as their uncertainty estimates are inherently constrained by existing knowledge and representations.

## A Scaling Law for Biology

Today, we pretrain models on scientific literature—a compressed, selectively reported fraction of discovery. To overcome representation bottlenecks, we should instead pretrain models on the experience of doing science itself: capturing reasoning, experimental hypotheses, actual outcomes, unrecorded failures, and iterative belief revisions.

I suspect that a scaling law for biology will emerge from the compounding of three things: biologically relevant data, human scientific expertise, and experimental feedback.

$$
K_t = K_0\left[1+r(B,H,F)\right]^t
$$

<figure>
  <a href="/blog/the-bitter-lesson-in-biology/scientific-learning.png" aria-label="Open the full-size scientific learning chart"><img src="/blog/the-bitter-lesson-in-biology/scientific-learning.png" width="2048" height="1434" loading="lazy" alt="Hypothetical knowledge growth after 20 experiments. Compounding gains of 20% reach 38.3 times the starting level, compared with 5 times for fixed gains." /></a>
  <figcaption>An illustrative hypothesis for how scientific knowledge might compound across experimental cycles.</figcaption>
</figure>

This reframes Rich Sutton’s Bitter Lesson for biology. While biology currently appears dependent on human domain expertise, the path forward isn't hand-coding human knowledge, but building general-purpose models that learn scientific intuition from experience—accumulating insights across a million scientific lifetimes.

## References

<ol class="post-references">
  <li id="ref-1">Sutton, R. <a href="https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf">The Bitter Lesson</a>. (2019). <a href="#cite-1" aria-label="Back to citation 1">↩</a></li>
  <li id="ref-2">Kaplan, J. <em>et al.</em> <a href="https://arxiv.org/abs/2001.08361">Scaling Laws for Neural Language Models</a>. <em>arXiv</em> (2020). <a href="#cite-2" aria-label="Back to citation 2">↩</a></li>
  <li id="ref-3">Tu, X. <a href="https://xinmingtu.cn/blog/2026/compressing-the-world/">Compressing the World</a>. <em>Xinming Tu</em>. <a href="#cite-3" aria-label="Back to citation 3">↩</a></li>
  <li id="ref-4">DenAdel, A. <em>et al.</em> <a href="https://doi.org/10.1038/s41592-026-03120-y">Evaluating the role of pretraining dataset size and diversity on single-cell foundation model performance</a>. <em>Nature Methods</em> <strong>23</strong>, 1447–1457 (2026). <a href="#cite-4" aria-label="Back to citation 4">↩</a></li>
  <li id="ref-5">Bickford Smith, F. <em>et al.</em> <a href="https://proceedings.mlr.press/v206/bickfordsmith23a.html">Prediction-Oriented Bayesian Active Learning</a>. in Proceedings of The 26th International Conference on Artificial Intelligence and Statistics vol. 206 7331–7348 (PMLR, 2023). <a href="#cite-5" aria-label="Back to citation 5">↩</a></li>
</ol>
