---
id: practices.qa.rule.baseline
version: 0.1.0
owner: practices-qa
scope: practices/qa
type: rule
title: Qualité et tests — standards
description: Qualité et tests — standards
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.qa.knowledge.practice
evaluations:
- practices.qa.evaluation.review-case
---

# Qualité et tests — standards

Vérifier nominal, erreurs, limites, concurrence, reprise et compatibilité selon risque. Ne pas masquer les échecs ni prétendre avoir testé.
