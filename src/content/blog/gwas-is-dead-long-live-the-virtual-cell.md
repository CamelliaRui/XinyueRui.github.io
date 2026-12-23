---
title: "GWAS Is Dead, Long Live the Virtual Cell"
date: 2026-12-22T12:00:00Z
tags: ["insights", "AIVC", "GWAS", "AI drug discovery"]
excerpt: "Can virtual cell models help us choose better drug targets? What I’ve learned from working in statistical genetics and building virtual cells."
draft: false
---

Trained as a statistical geneticist and now building virtual cell models, I keep experiencing a persistent sense of history repeating itself right before our eyes.

Last year, I stumbled across Andrew Carroll's post, [*"The virtual cell will be more like GWAS than AlphaFold"*](https://andrewcarroll.github.io/2025/12/23/the-virtual-cell-will-be-more-like-GWAS-than-AlphaFold.html)<sup>[1](#ref-1)</sup>. At the time, I had not yet studied virtual cell paradigms in depth. Returning to his piece recently, its core thesis hit me with remarkable clarity.

Below are my personal perspectives after working closely with virtual cell models in 2026.

## 1. History Repeats Itself

Decades ago, the rapid rise of Genome-Wide Association Studies (GWAS) transformed drug discovery, propelling statistical genetics forward through millions of genetic associations to untangle complex disease architecture. Today, virtual cell models are following a remarkably similar trajectory. Both paradigms ultimately strive to solve early-stage target discovery within a drug development pipeline that typically spans over a decade.

* **Human Genetics:** Human genetic evidence acts as Nature's perturbation experiment, linking naturally occurring genetic variants across populations to complex disease phenotypes<sup>[2](#ref-2)</sup>. Targets backed by human genetics are two to four times more likely to achieve clinical success<sup>[3](#ref-3),[4](#ref-4)</sup>, making genetic validation a standard operational requirement across major pharmaceutical companies like Regeneron and Genentech.

* **Virtual Cell Models:** These models simulate transcriptomic responses to genetic or pharmacological perturbations *in silico*. Applying virtual cells to target discovery is now an active frontier across ambitious biotech startups<sup>[5](#ref-5)</sup> and major technology leaders<sup>[6](#ref-6)</sup>.

[![Human genetics and experimental perturbation screens offer complementary evidence for drug target discovery and validation.](/blog/gwas-is-dead-long-live-the-virtual-cell/drug-target-discovery.jpg)](/blog/gwas-is-dead-long-live-the-virtual-cell/drug-target-discovery.jpg)

The motivation behind this momentum stems from a persistent productivity bottleneck in therapeutics. Only about 12 new drug targets emerge each year<sup>[7](#ref-7)</sup>, and advancing from a validated target to IND clearance remains a long, arduous process where human genetics is only one piece of the puzzle. Because experimental feedback loops are slow, virtual cells offer a compelling proposition: a rapid *in-silico* feedback loop to de-risk candidate targets prior to committing to costly wet-lab validation.

## 2. Biological Evaluation Is Brutally Hard

Today, most virtual cell evaluations rely on standard statistical metrics<sup>[8](#ref-8)</sup> to assess perturbation predictions. While these provide convenient computational baselines, they often fail to capture meaningful biological insights.

If target discovery is our ultimate objective, shouldn't we directly measure model capabilities on actual target nomination tasks? Are we optimizing for proxy computational metrics instead of true biological outcomes? This fundamental question remains actively debated within our team.

Encouragingly, the field is beginning to establish dedicated biological benchmarks for target discovery, spanning real-world initiatives like Alzheimer's target prediction challenges<sup>[9](#ref-9)</sup> and pioneering efforts at insitro<sup>[2](#ref-2)</sup>. However, evaluating genuine progress requires rigorous validation frameworks—such as twin-cell benchmarks<sup>[10](#ref-10)</sup>—without which demonstrating real therapeutic utility remains exceptionally challenging.

Despite this grand vision, measuring virtual cell success at the target level carries inherent complexities:

1. **The Attribution Gap:** Target success depends on multiple layers of evidence and is rarely a direct output of virtual cell models alone. Consequently, it is difficult to attribute a target's ultimate clinical success specifically to a virtual cell's contribution, allowing only rough retrospective estimates.
2. **Lack of Clean Target Labels:** High-confidence target labels are difficult to curate from public repositories such as Open Targets or ClinicalTrials.gov. For instance, a target might remain listed in Phase II for decades in public databases, even though the internal project was terminated long ago.

[![Two challenges in evaluating target predictions are attributing success to one model and identifying outdated clinical trial labels.](/blog/gwas-is-dead-long-live-the-virtual-cell/target-evaluation.jpg)](/blog/gwas-is-dead-long-live-the-virtual-cell/target-evaluation.jpg)

Currently, we can only estimate a target's probability of success using multi-layered evidence as a proxy for virtual cell/perturbation screens nomination capabilities. We simply cannot afford to wait for multi-year Phase III clinical trial results to evaluate a model's real-world contribution.

## 3. Generalization Is a Major Gap

This year, Arc's Virtual Cell Challenge 2026<sup>[11](#ref-11)</sup> presented a tougher test for the field by requiring models to perform zero-shot generalization across unstudied cell lines.

Interestingly, Illumina won first place using a straightforward statistical transfer model trained on their massive one-billion-cell atlas<sup>[12](#ref-12)</sup>. This reinforced the perspective that in perturbation prediction modeling, comprehensive data scale remains paramount.

Consequently, when CellGemma<sup>[6](#ref-6)</sup> demonstrated apparent strong generalizability despite pretraining solely on observational data with a cell-to-sentence backbone, the community remained cautious. A closer examination of CellGemma revealed that its reported generalizability was partially overstated, as models often outperformed baseline metrics primarily by remaining heavily conditioned on population means.

The generalization gap for virtual cell models remain on:

* **Cellular Context:** Providing models with precise cellular context enables them to recover significantly stronger disease signals, as demonstrated in recent benchmark iterations.
* **Unseen Cell Lines & Tissues:** Generalizing to unstudied cell lines requires robust biological priors. Moving from isolated single cells to complex tissue microenvironments represents the next major frontier.

## 4. The Missing Link to Causal Gene Regulation

On the Latent Space podcast with Fabian Theis, co-host Brandon Anderson compared DNA to a recipe book and each cell to a dish made from a different combination of ingredients<sup>[13](#ref-13)</sup>. Fully capturing cellular complexity requires embedding gene regulation directly into model architectures.

Learning gene regulation is intrinsically difficult because gene regulatory networks (GRNs) in humans are immensely complex. During graduate school, I studied gene regulation using single-cell RNA sequencing (scRNA-seq), which provides a static snapshot of gene expression. Later, during research at Genentech, we explored GRNs by jointly modeling scRNA-seq and scATAC-seq data; however, simplified models often struggle to capture dynamic transcription factor binding. As highlighted in a recent review<sup>[14](#ref-14)</sup>, computationally inferred GRNs are highly sensitive to methodological choices and frequently fail to recover true causal relationships observed in physical perturbation screens.

As I was reflecting on these GRN modeling challenges, a new preprint<sup>[15](#ref-15)</sup> titled *"Cells are not sentences: rank-based tokenization in single-cell foundation models limits the capture of gene regulation"* (such as Cell2Sentence<sup>[16](#ref-16)</sup> and CellGemma<sup>[6](#ref-6)</sup>) illuminated the technical constraints of current rank-tokenized foundation models, which existed as one school of virtual cell models.

If capturing GRNs directly from perturbation screens remains challenging, an alternative approach is to model gene regulation directly from sequence-level DNA context.

Virtual cell models (cell-state models) and sequence-to-function (S2F) models have largely developed in isolation. However, recent work demonstrates that unifying both paradigms is essential to unlocking causal gene regulation<sup>[17](#ref-17)</sup>. Breakthroughs such as AG2<sup>[18](#ref-18)</sup> further bridge single-cell biology with human genetic variance.

[![Sequence-to-function and virtual cell models connect DNA sequence and cellular responses to causal gene regulation.](/blog/gwas-is-dead-long-live-the-virtual-cell/causal-gene-regulation.jpg)](/blog/gwas-is-dead-long-live-the-virtual-cell/causal-gene-regulation.jpg)

## 5. Where We Go From Here

Despite current technical hurdles, I remain deeply optimistic. Capital and talent are accelerating progress, driving rich community engagement and open peer review. Transparency—such as public evaluations of foundation models—is rapidly refining the field's methodologies.

To advance AI-driven target discovery, future research must focus on five key pillars:

1. **Reason from Biological First Principles:** Identify fundamental biological questions and tailor model architectures specifically to address them.
2. **Integrate Human Genetics:** Connect virtual cell predictions directly with population-scale genetic variation.
3. **Enrich Cellular Context:** Incorporate richer biological microenvironments to improve disease signal extraction.
4. **Refine Evaluation Frameworks:** Establish robust, biology-first benchmarks that reflect genuine therapeutic utility.
5. **Close the Experimental Loop:** Feed computational predictions back into active wet-lab validation cycles.

Ultimately, I believe that virtual cell models applied to target discovery will likely align with Trait Causal Models<sup>[19](#ref-19)</sup>, where human genetics, perturbation screens, and multi-omics unite into a unified iterative feedback loop.

[![Trait causal models combine human genetics, perturbation screens and multi-omics to prioritize targets and learn from experimental validation.](/blog/gwas-is-dead-long-live-the-virtual-cell/trait-causal-models.jpg)](/blog/gwas-is-dead-long-live-the-virtual-cell/trait-causal-models.jpg)

## Closing

How long will current virtual cell paradigms endure? While the "bitter lesson" for biological modeling may not have fully arrived, it could be right around the corner<sup>[20](#ref-20)</sup>. Challenges that seem daunting today will become tractable as we build robust verification layers<sup>[21](#ref-21)</sup> and iterate on ground-truth perturbation datasets and genetic architecture of complex traits from population level human genetics data.

*All four figures in this post were generated with Google Gemini.*

## References & Bibliography

1. <span id="ref-1" class="scroll-mt-28"></span>[The Virtual Cell Will Be More Like Gwas Than Alphafold. *Andrew Carroll* (2025).](https://andrewcarroll.github.io/2025/12/23/the-virtual-cell-will-be-more-like-GWAS-than-AlphaFold.html)
2. <span id="ref-2" class="scroll-mt-28"></span>[Koller, D. Mapping Causal Human Biology. *Deep Phenotype, a Substack by insitro* (2026).](https://deepphenotype.substack.com/p/mapping-causal-human-biology-9e7)
3. <span id="ref-3" class="scroll-mt-28"></span>[Nelson, M. R. *et al.* The support of human genetic evidence for approved drug indications. *Nat. Genet.* **47**, 856–860 (2015).](https://paperpile.com/b/q0YbqF3k/wbUS)
4. <span id="ref-4" class="scroll-mt-28"></span>[Minikel, E. V., Painter, J. L., Dong, C. C. & Nelson, M. R. Refining the impact of genetic evidence on clinical success. *Nature* **629**, 624–629 (2024).](https://paperpile.com/b/q0YbqF3k/hlOO)
5. <span id="ref-5" class="scroll-mt-28"></span>[Businesswire. Xaira Therapeutics Launches X-Cell, Its First Virtual Cell Model, Trained on the Largest-Ever Genome-Wide Perturbation Dataset, X-Atlas/Pisces. *Xaira Therapeutics* (2026).](https://www.xaira.com/news/xaira-therapeutics-launches-x-cell-its-first-virtual-cell-model-trained-on-the-largest-ever-genome-wide-perturbation-dataset-x-atlas-pisces)
6. <span id="ref-6" class="scroll-mt-28"></span>[CellGemma. *Google DeepMind*.](https://deepmind.google/models/gemma/cellgemma/)
7. <span id="ref-7" class="scroll-mt-28"></span>[Halip, L. *et al.* The evolving landscape of drug targets. *Nat. Rev. Drug Discov.* 1–16 (2026).](https://paperpile.com/b/q0YbqF3k/u8lT)
8. <span id="ref-8" class="scroll-mt-28"></span>[ArcInstitute *et al.* cell-eval. Github.](https://paperpile.com/b/q0YbqF3k/Axqs)
9. <span id="ref-9" class="scroll-mt-28"></span>[Alzheimer’s Translation Challenge —. *Prima Mente*.](https://www.primamente.com/challenges/)
10. <span id="ref-10" class="scroll-mt-28"></span>[TwinBench: Building unbiased metrics to benchmark Virtual Cells.](https://deeplife.co/resources/twinbench-toward-unbiased-virtual-cells-benchmarks)
11. <span id="ref-11" class="scroll-mt-28"></span>[Virtual Cell Challenge. *Virtual Cell Challenge*.](https://virtualcellchallenge.org/)
12. <span id="ref-12" class="scroll-mt-28"></span>[Virtual Cell Challenge 2026: Winners and Wrap-Up. (2026).](https://arcinstitute.org/news/virtual-cell-challenge-2026-wrap-up)
13. <span id="ref-13" class="scroll-mt-28"></span>[Honicky, R. J. Controlling Biology - Fabian Theis, Helmholtz Munich. *Latent Space* (2026).](https://latent.space/p/controlling-biology-fabian-theis-helmholtz-munich/)
14. <span id="ref-14" class="scroll-mt-28"></span>[Mitra, S., Li, J. & Leslie, C. S. Emerging frontiers for AI in single-cell genomics. *Mol. Cell* **86**, 4131–4148 (2026).](https://paperpile.com/b/q0YbqF3k/eoUU)
15. <span id="ref-15" class="scroll-mt-28"></span>[Xue, Z. *et al.* Cells are not sentences: rank-based tokenization in single-cell foundation models limits the capture of gene regulation. *bioRxiv* 2026.12.16.774671 (2026).](https://doi.org/10.64898/2026.12.16.774671)
16. <span id="ref-16" class="scroll-mt-28"></span>[Levine, D. *et al.* Cell2Sentence: Teaching large language models the language of biology. *bioRxivorg* (2024).](https://doi.org/10.1101/2023.09.11.557287)
17. <span id="ref-17" class="scroll-mt-28"></span>[Murphy, A. *et al.* Modeling gene regulation across cellular contexts with deep learning. *Genomics x AI Blog* (2026).](https://doi.org/10.5281/ZENODO.24374087)
18. <span id="ref-18" class="scroll-mt-28"></span>[Gayoso, A. *et al.* AlphaGenome 2 predicts regulatory activity and variant effects across cell states. *bioRxiv* 2026.11.11.765857 (2026).](https://doi.org/10.64898/2026.11.11.765857)
19. <span id="ref-19" class="scroll-mt-28"></span>[Dann, E. *et al.* Trait Causal Models: from GWAS, perturbations, and omics to predictive models of human biology. (2026).](https://web.stanford.edu/group/pritchardlab/publications/pdfs/DannSpence26-preprint.pdf)
20. <span id="ref-20" class="scroll-mt-28"></span>[Tu, X. Compressing the World. *Xinming Tu*.](https://xinmingtu.cn/blog/2026/compressing-the-world/)
21. <span id="ref-21" class="scroll-mt-28"></span>[Wang, B. AI is Solving Math. Here Is How Biology Gets Its Turn. *X* (2026).](https://x.com/BoWang87/status/2124953951418401274)
