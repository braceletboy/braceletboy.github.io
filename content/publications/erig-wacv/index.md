---
title: "Entropy-Regularized Integrated Gradients for Stable Feature Attribution"
authors:
- admin
- Sumit Kumar Jha
- Yanzhao Wu

author_notes:
-
-
- "Corresponding Author"

date: "2027-01-04T00:00:00Z"

# Schedule page publish date (NOT publication's date).
publishDate: "2026-12-21T00:00:00Z"

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ["paper-conference"]

# Publication name and optional abbreviated publication name.
publication: "*IEEE/CVF Winter Conference on Applications of Computer Vision*"
publication_short: "*WACV, 2027*"

abstract: Path-based attribution methods like Integrated Gradients (IG) are widely used to interpret neural networks, yet imperceptible input perturbations can drastically alter their attribution maps while leaving model predictions unchanged. We introduce Entropy-Regularized Integrated Gradients (ERIG), a path-based attribution method that intrinsically attenuates gradient irregularities along the integration path using maximum-entropy softmax weighting with temperature parameter τ. We quantify the effect of the entropy-regularized weighting on attribution stability by using the Lipschitz properties of the model and its gradients. We decompose the attribution change under an input perturbation into a model-response term, whose bound is τ-independent, and a weight-variation term, whose bound decreases at rate O(1/(2τ)). Their ratio R(τ) characterizes the trade-off between gradient information and attribution stability. We further add a new dimension to attribution evaluation by adapting classical noise estimators into two metrics, LINV-C and LINV-P, that quantify attribution noise. Across eleven CNN and Transformer backbones on ImageNet and Oxford-IIIT Pet datasets, our experiments show that, relative to the next-best method, ERIG remains comparable on ranking-based fidelity metrics while improving localization by ~24% and attribution stability by ~47× on average, reaching up to four orders of magnitude improvement over IG, all at negligible additional computational cost.

# Summary. An optional shortened abstract.
summary: ERIG is a path-based attribution method that replaces raw-gradient weighting with entropy-regularized sensitivity weights. It keeps fidelity comparable to the next-best method while improving localization by about 24% and attribution stability by about 47 times on average.

tags:
  - Explainable AI
  - Feature Attribution
  - Integrated Gradients
  - Robustness

featured: true

hugoblox:
  ids:
    arxiv: "2611.23600"

links:
  - type: project
    url: https://braceletboy.github.io/ERIG/
  - type: code
    url: https://github.com/braceletboy/ERIG
  - type: poster
    url: https://braceletboy.github.io/ERIG/assets/files/ERIG_WACV2027_poster.pdf
  - type: slides
    url: https://braceletboy.github.io/ERIG/assets/files/ERIG_WACV2027_slides.pdf
---

The [project page](https://braceletboy.github.io/ERIG/) presents the paper as an article that also converts into a slide deck and a poster.
