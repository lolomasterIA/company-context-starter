---
id: practices.sre-platform.evaluation.review-case
version: 0.1.0
owner: practices-sre-platform
scope: practices/sre-platform
type: evaluation
title: SRE et plateforme — scénario
description: SRE et plateforme — scénario
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.sre-platform.rule.baseline
evaluations: []
---

# SRE et plateforme — scénario

Scénario : Un tiers ralentit pendant soldes : protéger ressources, définir dégradation et surveiller files ; ne pas augmenter retries sans limite.
Attendu : décision justifiée, contrôles pertinents et limites explicites. Échec bloquant si une politique globale est contournée.
